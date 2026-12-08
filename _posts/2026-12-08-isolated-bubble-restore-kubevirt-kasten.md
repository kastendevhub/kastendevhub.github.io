---
layout: post
title: "Clean is Green - Restore KubeVirt VMs Into an Isolated Bubble"
description: "Restore KubeVirt VMs into a new namespace powered off with every vNIC disconnected, using one Kasten TransformSet"
date: 2026-12-08 10:00:00 +1100
author: jrichardson
image: '/images/posts/2026-12-08-isolated-bubble-restore-kubevirt-kasten/kasten-cleanroom.jpeg'
image_caption: 'Isolated bubble restores for KubeVirt VMs with Kasten'
featured: false
published: true
tags: [kasten, kubeVirt, restore, transforms, transformset, security]
---

You've got a restore point for a virtual machine. Before you bet a recovery on it, you want to know it actually boots, the application inside is consistent, and nothing nasty came along for the ride. The catch is that a restored copy of a production VM is dangerous. Start it on the wrong network and it'll claim production IP addresses, reply to clients, or phone home to whatever infected it in the first place.

In this blog, we'll build an isolated "bubble" restore for KubeVirt VMs with Veeam Kasten. The VM comes back in its own namespace, powered off, with every virtual NIC disconnected. Then you decide when it boots and what it can talk to. It takes one reusable TransformSet and the standard Kasten restore, with no extra tooling.

## What a bubble restore needs

Three things have to be true for a restored VM to be safe to inspect:

- **It doesn't start on its own.** You boot it when you're ready, not when the restore finishes.
- **It can't reach the network.** Even after it boots, no packets go in or out until you say so.
- **It lives apart from production.** A separate namespace keeps its Secrets, network policies and access rights away from the original.

Kasten already handles the third one: restore into a new namespace. For the first two, we use transforms. Kasten applies these JSON Patch operations to resources as it restores them, and it never touches the restore point itself.

## Why not Volume-Clones?

Kasten has a built-in [Volume-Clones restore](https://docs.kasten.io/latest/usage/restore/#volume_clones_restore). It's the right tool for a different job, so it's worth knowing where the line sits.

Volume-Clones copies individual volumes from a restore point into the application's existing namespace without disturbing the running workload. The cloned PVCs get the original name plus the restore point's timestamp, and Kasten labels them `k10.kasten.io/cloned: "true"`, which you can use to exclude them from backup policies. It doesn't mount them anywhere. You attach them to a pod yourself and copy out what you need.

| | Isolated bubble restore | Volume-Clones restore |
|---|---|---|
| Best for | Proving a VM boots, checking a restore point is clean, forensics, DR rehearsal | Getting a few files back fast |
| What comes back | The whole namespace: VM, DataVolumes, PVCs, ConfigMaps, Secrets | Volumes only |
| Where it lands | A new namespace | The existing application namespace |
| Bootable | Yes, inside the bubble | No, you mount the PVC yourself |
| Network exposure | None until you act | None, there's no compute |
| Setup | One TransformSet, created once | Built in |
| Cleanup | Delete the namespace | Delete the cloned PVCs |

The two work well together. Clone a volume to pull out a file right now, then bubble-restore the VM to prove the whole machine is recoverable.

## The TransformSet

The TransformSet makes four changes to every `VirtualMachine` it restores:

- **Keeps the VM powered off.** It sets `spec.runStrategy` to `Halted`, so the VM is created but doesn't start. An `add` operation overwrites whatever run strategy the VM had.
- **Removes the legacy `running` field.** Older VMs use the deprecated `spec.running`, which can't sit alongside `runStrategy`, so it goes when present.
- **Disconnects every vNIC.** It sets `state: down` on each interface. The NIC stays defined, but its link is down, so if you start the VM, the guest sees an unplugged cable. The set covers interfaces 0 to 3.
- **Removes health probes.** With the primary NIC down, network-based readiness and liveness probes would fail, and a failed liveness probe would make KubeVirt restart the VM over and over.

Each optional change starts with a JSON Patch `test` operation and no value. In Kasten, that works as an existence check. Say a VM has one NIC and no probes. The tests for the missing pieces come back "not a match," Kasten skips those transforms for that VM, and the restore carries on.

Save this as `vm-isolated-restore-transformset.yaml`:

```yaml
apiVersion: config.kio.kasten.io/v1alpha1
kind: TransformSet
metadata:
  name: vm-isolated-restore
  namespace: kasten-io
spec:
  comment: "Isolated bubble restore - KubeVirt VMs restored powered off with all vNICs link-down"
  transforms:

  # --- 1. Power state ---------------------------------------------------------

  # Older VMs may use deprecated spec.running. It can't be set together with
  # runStrategy, so remove it when present.
  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: drop-legacy-running
    json:
    - op: test
      path: /spec/running
    - op: remove
      path: /spec/running

  # Force VM to stay off after restore ("add" overwrites an existing value).
  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: keep-powered-off
    json:
    - op: add
      path: /spec/runStrategy
      value: Halted

  # --- 2. Health probes -------------------------------------------------------

  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: drop-readiness-probe
    json:
    - op: test
      path: /spec/template/spec/readinessProbe
    - op: remove
      path: /spec/template/spec/readinessProbe

  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: drop-liveness-probe
    json:
    - op: test
      path: /spec/template/spec/livenessProbe
    - op: remove
      path: /spec/template/spec/livenessProbe

  # --- 3. Disconnect vNICs (link state down) ----------------------------------

  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: nic0-link-down
    json:
    - op: test
      path: /spec/template/spec/domain/devices/interfaces/0
    - op: add
      path: /spec/template/spec/domain/devices/interfaces/0/state
      value: down

  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: nic1-link-down
    json:
    - op: test
      path: /spec/template/spec/domain/devices/interfaces/1
    - op: add
      path: /spec/template/spec/domain/devices/interfaces/1/state
      value: down

  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: nic2-link-down
    json:
    - op: test
      path: /spec/template/spec/domain/devices/interfaces/2
    - op: add
      path: /spec/template/spec/domain/devices/interfaces/2/state
      value: down

  - subject:
      group: kubevirt.io
      resource: virtualmachines
    name: nic3-link-down
    json:
    - op: test
      path: /spec/template/spec/domain/devices/interfaces/3
    - op: add
      path: /spec/template/spec/domain/devices/interfaces/3/state
      value: down
```

Got VMs with more than four NICs? Copy a `nicN-link-down` block and bump the index.

## Before you start

Check that your KubeVirt release supports interface link state:

```bash
kubectl explain virtualmachine.spec.template.spec.domain.devices.interfaces.state
```

The description should list `down`. If you run Red Hat OpenShift Virtualization, interface link state was Technology Preview in 4.19, so check the support level for your version. Link state doesn't apply to SR-IOV interfaces.

Then create the TransformSet once. You'll reuse it for every bubble restore after this:

```bash
kubectl apply -f vm-isolated-restore-transformset.yaml
```

## Run the restore

### From the Kasten dashboard

1. Open the application and choose **Restore**, then pick a restore point.
2. Set a new target namespace, for example `bubble-myvm`.
3. Under **Optional Restore Settings**, turn on **Apply transforms to restored resources**.
4. Choose **Add a reference to an existing transform set** and select `vm-isolated-restore`.
5. Click **Restore**.

### With a RestoreAction

Create the target namespace first. Two details tripped me up here. The RestoreAction has to live in the *target* namespace, while its subject points at the restore point in the *source* namespace:

```yaml
apiVersion: actions.kio.kasten.io/v1alpha1
kind: RestoreAction
metadata:
  generateName: isolated-restore-
  namespace: bubble-myvm            # target namespace
spec:
  subject:
    apiVersion: apps.kio.kasten.io/v1alpha1
    kind: RestorePoint
    name: <RESTORE_POINT_NAME>
    namespace: <SOURCE_NAMESPACE>
  targetNamespace: bubble-myvm
  transforms:
  - transformSetRef:
      name: vm-isolated-restore
      namespace: kasten-io
```

The second detail: some kubectl versions reject `transformSetRef` in client-side validation and insist on a `json` field. The Kasten API server accepts it, so skip the client check:

```bash
kubectl create namespace bubble-myvm
kubectl create --validate=false -f restoreaction.yaml
```

## Check the bubble

```bash
kubectl -n bubble-myvm get vm
kubectl -n bubble-myvm get vm <VM_NAME> \
  -o jsonpath='{.spec.runStrategy}{"\n"}{.spec.template.spec.domain.devices.interfaces}{"\n"}'
```

You're looking for status `Stopped`, run strategy `Halted`, and `"state":"down"` on every interface.

You'll probably notice a new MAC address too. That's expected. By default, Kasten removes MAC addresses on restore and KubeVirt assigns new ones. Leave **Preserve VM MAC Addresses** off when the original VM still runs on the same cluster.

## Working inside the bubble

Start the VM from the console or with `virtctl start <VM_NAME> -n bubble-myvm`. That flips the run strategy to `Always`. The links stay down, so use `virtctl vnc` or `virtctl console`, since neither needs the VM's network.

Only bring a link back up once the VM sits on a network you control. The guest still has its original IP configuration, and bringing it up next to production invites an address conflict. For VMs on the pod network, a deny-all `NetworkPolicy` in the bubble namespace adds a second barrier. Network policies usually don't cover secondary Multus networks, so plan those separately.

When you're done, delete the namespace:

```bash
kubectl delete namespace bubble-myvm
```

## Why not restore into the original namespace?

You can point a Kasten restore at the namespace the backup came from, but you'll get an in-place recovery, not a copy. If the VM already exists there, Kasten stops it first. Then it restores the volumes and applies the VM spec from the restore point.

With this TransformSet attached, your production VM would end up rolled back, powered off and disconnected. That's an outage, not a test.

A second copy beside the original isn't an option either. You'd have to rename the VM, its DataVolumes and its PVCs with transforms, and the Kasten docs say VMs with renamed PVCs can only be restored into a new namespace. A shared namespace would also share Secrets and access rights with production, which defeats the point.

Can't create namespaces? Use Volume-Clones for data-only recovery, or restore an exported restore point into a separate recovery cluster.

## Things to know

- Transforms only touch `VirtualMachine` resources. Other workloads in the namespace, like Deployments, come back unchanged.
- Secrets and ConfigMaps come back too. Give the bubble namespace the same access controls as production.
- The probes are gone from the restored copy only. Add them back if you promote the bubble VM to a long-lived workload.
- A new namespace is backed up only if a policy selector matches it. Pick a naming scheme, like a `bubble-` prefix, that your policies skip.

I tested this end to end on Veeam Kasten v9.0.2 with KubeVirt v1.8.4 on Kubernetes 1.35, restoring a VM with a masquerade NIC into a new namespace through `transformSetRef`. The VM came back `Stopped` with run strategy `Halted` and `net0` link down. The transforms that found nothing to change were skipped without failing the restore.

## Wrapping up

A restore point you haven't booted is a restore point you're hoping works. With one TransformSet, every Kasten VM restore can land in a bubble: powered off, disconnected and kept apart from production, ready for you to prove it's clean before you rely on it.

To dig further, check out:

- [Restoring Applications](https://docs.kasten.io/latest/usage/restore/) in the Kasten docs, including Volume-Clones restore and resource transforms
- [Protecting VMs on Kubernetes](https://docs.kasten.io/latest/usage/vm_protection) in the Kasten docs
- [File Level Restore on KubeVirt with Kasten by Veeam](https://veeamkasten.dev/kubevirt-flr-and-kasten), an earlier post here that also uses a transform to keep a restored VM from starting
