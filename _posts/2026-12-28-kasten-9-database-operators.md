---
layout: post
title: "Kasten 9 and database operators: a new way to write blueprints"
description: "Databases on Kubernetes are now run by operators, and Kasten 9.x has evolved to follow them. BlueprintBindings, hooks bound to custom resources, restorePrehook, late capture, conditional phases and two-tier backup: what each one does, why it matters, and a working example for each."
date: 2026-12-28 09:00:00 +0100
author: michaelcourcy
image: '/images/posts/2026-12-28-kasten-9-database-operators/kasten-database-operators.png'
image_caption: 'Kasten 9 and database operators'
tags: [Kasten, blueprint, kanister, operator, database, postgresql, cnpg, db2, mysql, rustfs, pitr]
featured: false
published: true
---

A few years ago, a database on Kubernetes was usually a StatefulSet and a Helm chart. Today it is usually a custom resource. You create a `Cluster`, a `Db2uCluster` or an `Elasticsearch` object, and an operator creates the pods, the volumes, the replicas and the certificates for you.

This changes what a backup tool has to understand. The object that matters is the custom resource (CR), not the StatefulSet below it, which may not even exist. And the operator is always watching: if you delete a pod or a volume during a restore, it may well put it back.

Following the operators is one of the core evolutions of Kasten 9.x. Several releases added a piece, and together they change how we write blueprints:

| Feature | What it gives you | Available from |
|---|---|---|
| BlueprintBinding | One blueprint for every database of the same kind | Long before 9.x, reliable on custom resources since 9.0.0 |
| `backupPrehook` / `backupPosthook` on custom resources | Actions right before and right after the snapshots of the volumes a CR owns | 8.5.1, extended in 9.0.0 |
| `restorePosthook` | Actions after the restore | 9.0.0 |
| `restorePrehook` | A clean-up before an in-place restore | 9.0.10 |
| Late capture | A dump on a temporary volume, with no change to the workload | 9.0.11 |
| Conditional phases (`if`) | Phases that run only when they should | 9.0.13 |

This article goes through them one by one, then describes a practice we now recommend for operators that send their backups to S3: the two-tier backup. All the examples come from the public [blueprint-ai](https://github.com/kastenhq/blueprint-ai) repository.

If blueprints are new to you: a blueprint is a Kubernetes object that lists the actions Kasten must run around a backup or a restore, such as "run this command in that pod".

## BlueprintBinding: one blueprint for every database

BlueprintBinding has been in Kasten for a long time, but many of the people I meet do not know about it. They add the `kanister.kasten.io/blueprint` annotation to each database, by hand. It works until someone creates a new database and forgets the annotation. The backup is still green, but the blueprint did not run.

A BlueprintBinding reverses the logic. You describe which resources the blueprint is for, and Kasten applies it to all of them, in every namespace, in every backup. This includes the databases that will be created next month.

```yaml
apiVersion: config.kio.kasten.io/v1alpha1
kind: BlueprintBinding
metadata:
  name: cnpg-blueprint-binding
  namespace: kasten-io
spec:
  blueprintRef:
    name: cnpg-blueprint
    namespace: kasten-io
  resources:
    matchAll:
      - type:
          operator: In
          values:
            - group: postgresql.cnpg.io
              resource: clusters
      - annotations:
          key: kanister.kasten.io/blueprint
          operator: DoesNotExist
```

This one says: *every CloudNativePG `Cluster` uses `cnpg-blueprint`, unless it already has its own annotation*. The second condition matters because a binding has priority over the annotation. Without it, nobody can choose a different blueprint for one specific database.

The binding points to the custom resource, not to a pod or a StatefulSet. For this, use Kasten 9.0.0 or later: before that, Kasten looked only at annotations when it searched for the owner of a volume, and could miss the binding. The next section shows why the custom resource is the right level.

## backupPrehook and backupPosthook: acting around the snapshot

Kasten recognizes a few action names in a blueprint and calls each one at a precise moment. For a backup, the two important ones are:

- **`backupPrehook`** runs *before* Kasten snapshots the volumes of the resource.
- **`backupPosthook`** runs *after* those snapshots, even if one of them failed.

But which volumes belong to a custom resource? A CR does not mount any volume. Kasten finds out by following the owner references that Kubernetes keeps on each object. It starts from the mounted volumes and goes up from the pod to its owner, then to the owner of the owner, until it reaches the top.

For IBM Db2 managed by the DB2u operator, the chain is long: `Db2uCluster` → `Formation` → `StatefulSet` → pod → PVCs. For CloudNativePG there is no StatefulSet at all, because the operator manages its pods directly: `Cluster` → pods → PVCs. Kasten does not need to know either operator in advance. It follows the chain in both cases.

This gives a simple guarantee: **when your blueprint is bound to the top CR, `backupPrehook` finishes before the first volume at the end of the chain is snapshotted, and `backupPosthook` starts after the last one.**

![Order of the hooks and the snapshots along the ownership chain, for DB2u and CloudNativePG](/images/posts/2026-12-28-kasten-9-database-operators/ownership-chain-hooks.svg)

### DB2u: create a dump before the snapshot

In the [DB2u blueprint](https://github.com/kastenhq/blueprint-ai/tree/main/maximo-example/manage/db2u), which we wrote for IBM Maximo, a DB2 instance has five volumes: data, active logs, metadata, temporary space and backup. Their snapshots are not all taken at exactly the same instant, and DB2 keeps writing in the meantime. You cannot count on these snapshots alone to give you a consistent database.

So the `backupPrehook` prepares something that is consistent. In the DB2 pod, it:

1. runs an online backup (`db2 backup db BLUDB online ... include logs`) to the backup volume, while the database keeps working;
2. copies the encryption key next to it, because an encrypted backup without its key is useless on another cluster;
3. runs `sync`, so that the files are really on the disk and not only in memory.

The order is essential. If the snapshot came first, the restore point would hold yesterday's dump, or half of today's.

Then the `backupPosthook` checks that the backup image and the key are both on the volume. A missing file shows up on the day of the backup, not on the day of the restore.

### CloudNativePG: stop the synchronization before the snapshot

The [CloudNativePG blueprint](https://github.com/kastenhq/blueprint-ai/tree/main/cnpg-example) does not create a dump. It uses the fact that PostgreSQL has replicas. A replica receives the changes of the primary (the WAL) and replays them.

- The `backupPrehook` pauses this replay on one replica with `pg_wal_replay_pause()`. The database on this replica stays at a fixed point.
- Kasten snapshots the volume of this replica. The policy excludes the volume of the primary.
- The `backupPosthook` resumes the replay with `pg_wal_replay_resume()`, and the replica catches up.

The primary never stops serving the application. Here the `backupPosthook` is not just a check. If it did not run, the replica would stay behind, further and further. This is why it is important that Kasten calls it even when a snapshot fails.

### Which one should you choose?

The hooks are the same, but the strategies are different:

| | Dump before the snapshot (DB2u) | Pause a replica (CloudNativePG) |
|---|---|---|
| What you restore | A backup made by the database's own tool | The volume of a replica |
| Duration of the prehook | Grows with the database | A few seconds, whatever the size |
| Extra storage | Space for the dump | None |
| Load on the primary | The dump runs on it | None |
| Restore | Replay the backup into a running database | The operator promotes the restored replica |
| Requires | A volume for the dump | A replica, and an operator that can promote it |

If your database has replicas and the operator can promote one from its volume, pausing a replica is hard to beat. If not, or if you want a backup that you can load into another instance, choose the dump.

## restorePrehook: make room before the restore

Restoring into an empty namespace is easy. Restoring into a namespace where the database is still running is not, and this is the most common case: someone deleted a table, and you want to go back.

To restore a volume, Kasten first has to remove the current one. With an operator, this gets stuck:

- Kubernetes does not remove a PVC while a pod is using it.
- If you delete the pod, the operator creates it again.
- Only deleting the CR makes the operator remove the pods and release the volumes.

Before Kasten 9.0.10, this was a manual step in the documentation of the blueprint: "delete the `Cluster`, wait, then start the restore". This is not a step you want to remember during an incident.

`restorePrehook` runs before Kasten changes anything in the namespace. The CloudNativePG blueprint uses it to delete the `Cluster` and to wait until its pods and PVCs are gone. Here is a shortened version:

{% raw %}
```yaml
restorePrehook:
  phases:
    - func: KubeTask
      name: deleteClusterAndWait
      args:
        namespace: kasten-io
        image: ghcr.io/kastenhq/blueprint-ai/kasten-tools:9.0.11
        command:
          - bash
          - -c
          - |
            NAMESPACE="{{ .Object.metadata.namespace }}"
            CLUSTER="{{ .Object.metadata.name }}"
            kubectl delete clusters.postgresql.cnpg.io "$CLUSTER" \
              -n "$NAMESPACE" --ignore-not-found --wait=false
            # then loop until the CR, its pods and its PVCs are gone,
            # and exit 1 after 10 minutes
```
{% endraw %}

In our test, the CR, the pods and the volumes were gone after 11 seconds. Kasten then restored the replica volume and the CR, the operator promoted the replica, and the whole restore took 97 seconds with no manual step.

Three things to know when you write one:

- **It runs only if the resource exists in the target namespace.** After the loss of a namespace, or for a restore into a new one, there is nothing to clean up and Kasten skips it.
- **It must be safe to run twice**, because Kasten retries it when it fails. This is the reason for `--ignore-not-found`.
- **What it deletes is really deleted.** If the restore fails afterwards, Kasten does not put the CR back. And do not run a data-only restore with a hook that deletes the CR: that restore does not bring the CR back.

## restorePosthook: finish the job

When Kasten has restored the volumes and the objects, the database is not always ready to use. `restorePosthook` is the place for the last steps. There are three typical uses:

- **Wait and validate.** The [CloudNativePG blueprint](https://github.com/kastenhq/blueprint-ai/tree/main/cnpg-example) waits until the `Cluster` reports `Ready`. The restore is successful when the database works, not when the volumes are copied. You can go further and run a query.
- **Replay a dump.** If the backup is a dump, this is where you load it. The MySQL example in the next section does exactly this.
- **Undo a state saved with the backup.** If the database was paused or isolated during the backup, that state can be part of what you restore. The [EDB blueprint](https://github.com/kastenhq/blueprint-ai/tree/main/edb-example), for example, removes the annotation that isolates a replica if the restored `Cluster` still has it.

One detail to remember: Kasten always runs the blueprint that is on the cluster now, so if you fix your `restorePosthook` today, last week's restore points use the fix. But Kasten looks at the copy saved in the restore point to decide *whether* there is a `restorePosthook` to run. If you add this action to a blueprint that did not have it, only the restore points taken after that will run it. `restorePrehook` does not have this limit.

## Late capture: a dump without touching the workload

The DB2u example has one advantage: the operator already provides a backup volume. Most databases do not have one. Where do you write the dump?

You could create a temporary volume in the `backupPrehook`, but there was a catch. Kasten lists the volumes to snapshot *before* it calls `backupPrehook`, so it did not see the new one. The usual answers were to change the workload to mount an extra volume, or to keep a small deployment running only to hold it.

With late capture, the hook tells Kasten: "I have just created this volume, please add it to the backup". The [MySQL example](https://github.com/kastenhq/blueprint-ai/tree/main/mysql-logical-late-capture-example) works like this:

1. `backupPrehook` creates a temporary PVC and runs `mysqldump` into it from a temporary pod.
2. `backupPrehook` declares the PVC in an output artifact whose name starts with `lateCapture`.
3. Kasten snapshots the PVC. The policy excludes the MySQL data volume, so the dump *is* the backup.
4. `backupPosthook` deletes the PVC. This is mandatory: if the PVC is still there, Kasten fails the backup.
5. On restore, Kasten brings the PVC back, and `restorePosthook` replays the dump and deletes the PVC again.

The declaration itself is short:

{% raw %}
```yaml
backupPrehook:
  outputArtifacts:
    lateCapture:
      keyValue:
        apiVersion: "{{ .Phases.createStagingPVC.Output.apiVersion }}"
        group: "{{ .Phases.createStagingPVC.Output.group }}"
        resource: "{{ .Phases.createStagingPVC.Output.resource }}"
        name: "{{ .Phases.createStagingPVC.Output.name }}"
        namespace: "{{ .Phases.createStagingPVC.Output.namespace }}"
  phases:
    - func: KubeOps          # creates the temporary PVC
      name: createStagingPVC
      # ...
    - func: PrepareData      # mounts it and runs mysqldump
      name: dumpDatabase
      # ...
```
{% endraw %}

MySQL is not modified, nothing stays on the cluster between two backups, and Kasten still moves the data, so you keep encryption, immutability and your choice of backup target. This example is bound to a StatefulSet, but late capture also works with a custom resource, as long as it owns pods.

{: .alert-warning }
**Check your version first.** Late capture needs Kasten 9.0.11 or later. An older version ignores the declaration without an error: the backup is green, and there is no dump in it.

The trade-off is the size. The volume is new each time, so each local snapshot is a full copy of the dump. For a very large database, pausing a replica is a better choice.

## Conditional phases: the end of the giant script

A blueprint is a list of phases, and Kasten comes with ready-made functions for them: `KubeExec` to run a command in a pod, `KubeOps` to create or delete an object, `WaitV2` to wait for a condition, and more.

In practice, many blueprints that we review have a single phase: one big `KubeExec` or `KubeTask` with a long shell script. The authors had no choice. As soon as a step depended on a condition ("only if there is a replica", "only if the database is not stopped"), the `if` had to be in the shell, and everything after it had to be in the shell too. The ready-made functions became impossible to use, and authors rewrote waiting loops and `kubectl` calls by hand.

Since Kasten 9.0.13, a phase can have an [`if` field](https://docs.kasten.io/latest/kanister/reference/blueprint-schema#conditional-phase-execution). When it gives `false`, Kasten skips the phase and records the reason.

Take the CloudNativePG `backupPrehook`. A cluster with a single instance has no replica to pause. Today the test is inside the script. With `if`, the same logic could become two small phases (this is a sketch to show the idea, not yet the version in the repository):

{% raw %}
```yaml
backupPrehook:
  phases:
    - func: KubeTask
      name: findReplica
      args:
        namespace: kasten-io
        image: ghcr.io/kastenhq/blueprint-ai/kasten-tools:<your-kasten-version>
        command:
          - bash
          - -c
          - |
            set -euo pipefail
            SELECTOR="cnpg.io/cluster={{ .Object.metadata.name }},cnpg.io/instanceRole=replica"
            PODS=$(kubectl get pods -n "{{ .Object.metadata.namespace }}" \
              -l "$SELECTOR" -o jsonpath='{.items[*].metadata.name}')
            REPLICA="${PODS%% *}"
            kando output found "$([ -n "$REPLICA" ] && echo true || echo false)"
            kando output replica "${REPLICA:-none}"

    - func: KubeExec
      name: pauseWalReplay
      if: '{{ eq .Phases.findReplica.Output.found "true" }}'
      args:
        namespace: "{{ .Object.metadata.namespace }}"
        pod: "{{ .Phases.findReplica.Output.replica }}"
        container: postgres
        command: ["psql", "-U", "postgres", "-c", "SELECT pg_wal_replay_pause();"]
```
{% endraw %}

Each phase does one thing, and the result of the backup tells you which phases ran and which were skipped. Two rules to remember: the condition must give exactly `true` or `false`, and Kasten evaluates it only when the action runs. A mistake in the condition does not appear when you create the blueprint, so test both paths.

## Two-tier backup: let the operator back up, let Kasten protect

Most database operators can send their own backups to S3. These tools are good: they know the database, and many of them can restore to a precise point in time. So why not give them a bucket and stop there?

Because backing up a database and protecting a backup are two different jobs. When each operator writes directly to your external storage:

- **Credentials are everywhere.** Each application namespace holds the keys of the external bucket. An attacker who takes the namespace can reach the backups as well.
- **Immutability is not a given.** It depends on each operator, and few of them are designed around it.
- **You can only use S3**, or the few object stores the operator supports. NFS or a Veeam Backup & Replication (VBR) repository are not possible.
- **Each instance needs special attention.** Two databases with the same name and the same bucket path, in two namespaces, write to the same place.

The two-tier practice separates the two jobs:

- **Tier 1:** you deploy a small S3 server, [RustFS](https://github.com/rustfs/rustfs), in the same namespace as the database. The operator sends its backups there, and only there.
- **Tier 2:** Kasten backs up the volume of RustFS, and nothing else from the database. The BlueprintBinding points to the RustFS deployment, not to the database CR.

![Two-tier backup: the operator writes to RustFS in the namespace, Kasten snapshots and exports the RustFS volume](/images/posts/2026-12-28-kasten-9-database-operators/two-tier-backup.svg)

Now Kasten does what it does for all your applications: encryption, [immutability](/kasten-immutability-protection-period), and export to S3, Azure Blob, NFS, VBR or Veeam Vault. The application team never sees the credentials of the external storage. And since everything is inside the namespace, the same manifests work in the next namespace with no risk of collision.

### How it works with CloudNativePG

In the [CNPG Barman Cloud example](https://github.com/kastenhq/blueprint-ai/tree/main/cnpg-barman-cloud-example), CloudNativePG uses its Barman Cloud plugin to send base backups and WAL files to RustFS. (Some names in the example still contain `minio`, because it used MinIO before.) When Kasten runs a backup, the `backupPrehook`:

1. asks CloudNativePG for a new base backup, and waits until it is complete;
2. closes the current WAL file so that it is archived too. Without it, the base backup could not be restored;
3. runs `sync` in the RustFS pod.

Kasten then snapshots the RustFS volume. The blueprint also has a `delete` action: when the restore point expires, it deletes the `Backup` object that was created in step 1. Without it, these objects would pile up in the namespace.

### The bonus: point-in-time restore

With a classic snapshot, you can go back to the moment of the backup: 10:00 today, or 10:00 yesterday, but nothing in between.

Here, the operator sends the WAL files to RustFS *all the time*, not only during the backup. Each Kasten restore point therefore holds the base backups **and** the changes between them. If someone drops a table at 15:42, you restore the RustFS volume, then ask CloudNativePG to recover to 15:41:

```yaml
bootstrap:
  recovery:
    source: pg-cluster
    recoveryTarget:
      targetTime: "2026-12-27 15:41:00"
```

For this you need a restore point taken after 15:42, and a retention in the operator that is long enough. Our rule is at least twice the time between two Kasten backups. In this example the recovery is a documented manual procedure, because a person has to choose the target time.

There are trade-offs. You run one more deployment, with enough storage for the base backups. And if you lose the whole cluster, you can go back to any moment up to your last *exported* restore point, not to the last second. The WAL files that arrived after it were only in the namespace.

## One check to add to your routine

Everything in this article relies on the chain of owner references. We have seen some operators that do not put these references back after a restore. The chain is then broken, Kasten no longer reaches the CR, and the next backups are green *without running the hooks*.

So after a restore, run a backup and check that the hooks ran:

```bash
kubectl logs -n kasten-io -l component=kanister --tail=2000
```

You should see the output of your `backupPrehook`. If it is not there, add the missing owner reference in the `restorePosthook`, as the [MariaDB](https://github.com/kastenhq/blueprint-ai/tree/main/mariadb-community-operator-standalone-example) and [Percona MongoDB](https://github.com/kastenhq/blueprint-ai/tree/main/psmdb-percona-operator-example) examples do.

## Conclusion: do not wait for the perfect blueprint

This is a lot of features, and I do not want them to scare you. Two things to keep in mind.

**Start protecting your applications today, even with no blueprint.** Without one, Kasten already captures your volumes and all your Kubernetes objects. The backup is not "transaction perfect": it looks like a database after a power cut. Databases are built to recover from that, and most of the time they do, although nobody can guarantee it, especially when the data is spread over several volumes. It is still far better than no backup while you wait for the ideal one. And you lose nothing by starting: when the blueprint is ready, you add it with a BlueprintBinding and your policies stay the same.

**You do not have to write all this alone.** The [blueprint-ai](https://github.com/kastenhq/blueprint-ai) project uses AI coding agents to write blueprints and to test them on a real cluster, with a backup, a data loss and a restore. All the examples in this article come from it. They are starting points: adapt them to your environment, and test the restore before you rely on them.

How this project works, and how you can use it for your own database, is the subject of the next article.
