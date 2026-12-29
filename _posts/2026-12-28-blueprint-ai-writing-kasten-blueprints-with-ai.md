---
layout: post
title: "blueprint-ai: write your Kasten blueprint with an AI agent, and test it for real"
description: "Writing a good Kasten blueprint takes someone who knows the database and someone who knows Kasten. The blueprint-ai project gives an AI coding agent our method, our knowledge and a test cluster, and asks it to prove that the restore works. Here is how it works, what it found, and how to use it for your own database."
date: 2026-12-28 15:00:00 +0100
author: michaelcourcy
image: '/images/posts/2026-12-28-blueprint-ai-writing-kasten-blueprints-with-ai/blueprint-ai.png'
image_caption: 'blueprint-ai: an agent, a method and a test cluster'
tags: [Kasten, blueprint, kanister, ai, agentic ai, database, operator, claude-code]
featured: false
published: true
---

In the [previous article](/kasten-9-database-operators), I described the new tools that Kasten 9.x gives to blueprint authors: hooks on custom resources, late capture, conditional phases, two-tier backup. I also promised that you would not have to write all this alone.

The difficulty of a blueprint was never the YAML. It is that you need to know two things very well at the same time: how *this* database writes its data and recovers, and how Kasten calls your actions around a snapshot. Few people know both, and nobody knows both for thirty databases.

An AI coding agent can read the documentation of any database. But if you simply ask it for a Kasten blueprint, you get a file that *looks* right. With a backup, this is the most dangerous result, because you discover the mistake on the day of the restore.

[blueprint-ai](https://github.com/kastenhq/blueprint-ai) is our answer. It gives the agent a method, and it does not accept a blueprint until the agent has restored real data with it.

## What is in the repository

blueprint-ai is not a product, and there is nothing to install. It is a public Git repository with three things in it:

- **A method**, in [AGENTS.md](https://github.com/kastenhq/blueprint-ai/blob/main/AGENTS.md). This is the file that coding agents read before they start. It holds the steps to follow, the rules, and the mistakes we have already made.
- **Knowledge about Kasten**, in [kasten-kanister.md](https://github.com/kastenhq/blueprint-ai/blob/main/kasten-kanister.md): when each action is called, how Kasten finds the volumes, and twelve backup patterns, in order of preference.
- **Examples**, in more than thirty folders: PostgreSQL, MongoDB, MySQL, Cassandra, Elasticsearch, Couchbase, CockroachDB, Redis, Weaviate, Milvus, IBM Maximo, OpenShift etcd and more. Each one has its blueprint, a README with the exact versions tested, and a short slide deck to explain the concept.

Because `AGENTS.md` is a common convention, you can use the agent you prefer, such as Claude Code, Codex or Gemini CLI. We have used Claude Code the most.

## How it works

![The blueprint-ai workflow: you approve the pattern, then the agent deploys, tests by hand, writes the blueprint and tests it with Kasten](/images/posts/2026-12-28-blueprint-ai-writing-kasten-blueprints-with-ai/workflow.svg)

**1. Choose the pattern.** The agent studies the database and recommends one of the twelve patterns: pause a replica, quiesce, dump to a volume, two-tier backup, and so on. It also says which ones it ruled out, and why. **Then it stops and waits for your answer.** This is the decision that matters most, because it fixes the downtime, the storage cost and the way you will restore. It belongs to you, not to the agent.

**2. Deploy.** The agent installs the database in a test namespace and adds a few records.

**3. Test by hand, with no blueprint.** It runs the backup commands itself, takes a snapshot, deletes the data and restores it. If the idea is wrong, you know it now, before any YAML exists.

**4. Write the blueprint.** It automates exactly what worked in step 3, and writes the documentation.

**5. Test with Kasten.** It runs a real policy, deletes or damages the data, restores, and checks that every record is back. If something fails, it reads the logs, fixes the blueprint and tries again.

There is an optional sixth step, for blueprints that create a dump: measure how much data Kasten really exports when only a little has changed.

Step 3 may look like extra work, but it is very useful when step 5 fails. You already know that the backup strategy is good, so the problem is in the automation. The agent fixes the blueprint, and does not change the strategy just to make a test pass.

## Why the real cluster changes everything

Some databases have no command to pause their writes. For them, there is a tempting shortcut: run `sync` to flush the files to disk, take the snapshot, and never stop the database. On paper it is reasonable. An agent that only writes YAML would probably propose it.

Here is what happened when the agent tested it with an application writing at the same time:

| Database | Result of "`sync`, then snapshot" |
|---|---|
| [Milvus](https://github.com/kastenhq/blueprint-ai/tree/main/milvus-standalone-example) | The copy started and reported its collection as loaded, but 250 rows that it had confirmed were missing |
| [Weaviate](https://github.com/kastenhq/blueprint-ai/tree/main/weaviate-example) | All the objects were there, but in 2 tests out of 3 the newest one was missing from the vector index, so a search could not find it |
| [InfluxDB 3](https://github.com/kastenhq/blueprint-ai/tree/main/influxdb-simple-example) | 5 restored copies out of 12 did not start |

Look at the first two. The backup is green, the restore is green, the database starts and answers. Only a precise check, record by record, shows that data is missing.

In all three cases the shortcut was rejected, and the blueprint stops the database for the time of the snapshot instead. The README says so, and explains why. For Weaviate, there is also a second blueprint with no downtime, which uses the two-tier pattern. You choose.

Each discovery of this kind becomes a rule in `AGENTS.md`. For example: always run `sync` last, because a file that is still in memory appears in the snapshot with the right name and *zero bytes*. Or: after a restore, run another backup and check that its hooks ran. The next blueprint starts with everything the previous ones have learned.

## What do you have to ask?

Less than you think. Each README ends with the prompt that started the work. Here are three real ones.

The shortest:

> *Create a blueprint to back up a CNPG instance.*

One with a doubt, for CockroachDB:

> *Be careful it is distributed, I doubt snapshotting the node PVCs gives anything restorable.*

And one from someone who does not know the product at all, for IBM DataStage:

> *I know nothing about DataStage except that it is an ETL, I do not know how to install it, and I have no idea how backup and restore of DataStage works. Study the persistence model carefully before deciding anything.*

You do not need to know the solution. What helps the agent is what only you know:

- **how your database is deployed**: the operator, the Helm chart, or your own manifests;
- **what you can accept**: some downtime at night or none at all, a backup every day or every hour;
- **what you want to restore**: everything, a single database, or a precise point in time;
- **your doubts**. They are often right, and the agent will test them.

## Try it on your own database

You need three things: a **test cluster** with Kasten and a storage class that supports CSI snapshots, a Kasten location profile, and a coding agent.

{: .alert-warning }
**Use a dedicated test cluster, never production.** The agent works with your current `kubeconfig` context and all its rights. It creates and deletes namespaces, volumes and data. This is how it tests, and it makes no effort to protect what it did not create.

```bash
git clone https://github.com/kastenhq/blueprint-ai.git
cd blueprint-ai

# check twice that this is your test cluster
kubectl config current-context

# start your agent, for example Claude Code
claude
```

Then ask, with your own words:

> *Create a blueprint for our PostgreSQL. It is deployed with the operator and the manifests in ~/my-app/postgres. We back up every night, we cannot stop the primary, and we want to be able to restore a single database.*

The agent comes back with a pattern and its reasons. Take the time to read them, and challenge them: "what is the downtime?", "what happens if the replica is late?", "why not the two-tier pattern?". When you agree, let it work.

**If an example already exists for your database, start from it.** Ask the agent to adapt it to your deployment and to run the tests again. The folder names all end with `-example` for a reason: each one was tested with a given version, a given storage and a given configuration, and yours are different.

## What the agent does not do for you

I like this project a lot, so let me be clear about its limits.

- **The blueprint is yours.** Kasten maintains the framework that runs blueprints, but a blueprint is your program, running on your data. Read it before you use it. You should be able to explain each phase.
- **A test on a small dataset is not a test on yours.** The agent works with a few records, to go fast. Measure the duration, and the downtime if there is one, with a realistic volume.
- **Check the status of each example.** Most were tested from end to end, but not all. The [Galera example](https://github.com/kastenhq/blueprint-ai/tree/main/rhoso-galera-example), for instance, was written without access to the environment, and its README says it in the first lines.
- **Do not use real data for the test.** The agent sends what it reads to an AI model. Use invented records and test passwords, and follow the rules of your company.
- **Keep testing your restores.** Your operator, your database and Kasten will all change version. A blueprint that worked in January deserves another test in June.

## Share what you build

If you write a blueprint for a database that is not in the list, or find a problem in an existing one, open a pull request. You can work from a fork. [CONTRIBUTING.md](https://github.com/kastenhq/blueprint-ai/blob/main/CONTRIBUTING.md) explains the only formal requirement, which is to sign your commits.

What we value most is not only the YAML. It is the README with what you tried, what failed, and the numbers. That is what makes the next blueprint better.

## Conclusion

AI did not make blueprints simple. Databases are still complicated, and each one has its own way of losing your data. What has changed is the cost of doing things properly. Studying a database, comparing the patterns, testing them under load and documenting the failures used to be a luxury. Now it can be the normal way to write a blueprint.

So start as I suggested in the previous article: protect your applications with Kasten today, with no blueprint. Then take your most important database, a test cluster and an agent, and ask.
