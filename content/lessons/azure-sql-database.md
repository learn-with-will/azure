---
slug: azure-sql-database
title: "Azure SQL Database"
topic: relational-databases
kind: concept
summary: "Azure's managed SQL Server database: logical servers, DTU and vCore models, service tiers, serverless that pauses when idle, and the free offer."
goal: "Explain the logical server, compare the DTU and vCore purchasing models and their tiers, and say when serverless or Azure SQL Database suits the café."
requires: [databases-on-azure, azure-database-for-postgresql]
api: ["az sql db create", "--compute-model Serverless", "--auto-pause-delay"]
aliases: [azure-sql-dtu-vs-vcore-purchasing-models, azure-sql-serverless-and-auto-pause]
tags: [databases, azure-sql, dtu, vcore, serverless]
related: [databases-on-azure, azure-database-for-postgresql, database-backups, functions-hosting-plans]
---
## Why you need it

> **Key idea:** **Azure SQL Database** is the other strong choice for the café, and the **AZ-900** favourite.

Lesson 10.2 gave the café PostgreSQL. Many teams would pick **Azure SQL Database** instead:
anyone who knows SQL Server, or works in .NET, feels at home there. It also has its own vocabulary,
DTUs, vCores, serverless, that appears in pricing pages and exams. This lesson explains it, so you
can make the choice yourself.

## Logical servers and databases

> **Key idea:** a **logical server** is an administrative container, **not** a machine you manage.

You create Azure SQL databases inside a **server**. Microsoft calls it a **logical server**: a
central administrative point for a collection of databases, holding their logins, firewall rules
and settings. It isn't a SQL Server instance you'd know from your own machines, and there's no VM
behind it to look after. The portal calls it **SQL server**, which doesn't help the confusion.

Its address is `<server>.database.windows.net`, and its firewall works like the PostgreSQL one in
lesson 10.2: nothing gets in until you add rules.

## Two ways to buy: DTU and vCore

> **Key idea:** **DTU** buys a bundle; **vCore** lets you choose compute and storage separately.

Microsoft offers two **purchasing models**:

- **DTU-based.** A **database transaction unit** is a blended measure of CPU, memory, reads and
  writes. You pick a ready-made bundle of compute and included storage, in the **Basic**,
  **Standard** or **Premium** tier. It's simple, and Microsoft describes it as suiting most customers
  with typical workloads.
- **vCore-based**, which Microsoft recommends. You choose the number of **vCores** (logical CPUs),
  the hardware and the storage independently, and you can see what you pay for. It's also where
  **serverless** lives, and it supports **Azure Hybrid Benefit** for reusing SQL Server licences.

You can convert a database between the models later without taking the app offline.

## vCore service tiers

> **Key idea:** **General Purpose** for most apps, **Business Critical** for low latency, **Hyperscale** for scale.

| Tier | Built for |
|---|---|
| General Purpose | Most workloads, budget-minded |
| Business Critical | Low latency, fast failover |
| Hyperscale | Large or fast-growing databases |

- **General Purpose** separates compute from storage; the database files sit in Azure Storage.
- **Business Critical** keeps data on local SSDs and adds three extra replicas for high
  availability, plus a read-only replica you can use for reports. Microsoft puts its cost at about
  2.7 times General Purpose.
- **Hyperscale** scales compute and storage independently, and Microsoft now presents it as a good
  option for any workload, not only large ones.

## Serverless: pay while it works

> **Key idea:** **serverless** scales compute automatically and **pauses** when idle; then you pay only for storage.

In the vCore model, General Purpose and Hyperscale let you choose between **provisioned** compute, a fixed size
that's always on, and **serverless**. A serverless database:

- scales between a **minimum** and **maximum** number of vCores you set, billed per second;
- **pauses** after an **auto-pause delay** with no activity: 60 minutes by default, at least 15;
- costs only **storage** while paused;
- **resumes** on the next login, generally in under a minute.

> **You might think:** "Serverless is always cheaper."
>
> **Actually:** Microsoft recommends serverless for **intermittent, unpredictable** use. A database
> busy all day suits provisioned compute better, and an app must **retry** connections while a
> paused database resumes.

That makes serverless a good fit for development databases and for apps quiet most of the day, like
the café's back-office reports. Adapted from the CLI's own example:

```bash
# Cloud Shell
az sql db create --resource-group rg-cafe-dev --server sql-cafe-dev --name cafe \
  --edition GeneralPurpose --family Gen5 --capacity 2 \
  --compute-model Serverless --auto-pause-delay 60
```

## The free offer

> **Key idea:** a **free** serverless database is available for learning and small projects.

Microsoft's free tier gives each database a monthly allowance of 100,000 vCore seconds, 32 GB of
data and 32 GB of backup storage, for the lifetime of the subscription, with up to 10 such databases
per subscription. Add `--use-free-limit true --free-limit-exhaustion-behavior AutoPause` to the
command above: when the month's allowance runs out, the database pauses until next month instead of
billing you. Without `--use-free-limit`, you create a billable serverless database.

## Elastic pools in brief

> **Key idea:** an **elastic pool** lets many databases **share** one set of resources.

If a company runs many databases whose busy times differ, for example one per customer, it can put
them in an **elastic pool** on one server. They share a set amount of resources at a set price,
instead of each being sized for its own peak.

## Which would the café choose?

> **Key idea:** both engines would serve the café; pick the one your **team knows**.

The café chose PostgreSQL because its developers know it and can run it on their laptops. A café
whose IT partner works in SQL Server and .NET should choose Azure SQL Database, probably serverless
in development and General Purpose in production. The ideas in this chapter, firewalls, sizes,
backups, apply to both.

## Common mistakes

- **Treating the logical server as a VM.** There's nothing to patch; it holds settings and databases.
- **Choosing serverless for a busy database.** Provisioned compute suits steady load.
- **No retry logic with serverless.** The first connection after a pause can fail while it resumes.
- **Forgetting `--use-free-limit`.** Without it, a serverless database is billed.

## Recap

- A logical server is an administrative container for Azure SQL databases, at
  `<server>.database.windows.net`.
- DTU buys bundles (Basic, Standard, Premium); vCore, the recommended model, sizes compute and
  storage separately.
- vCore tiers: General Purpose, Business Critical, Hyperscale.
- Serverless scales automatically and pauses when idle, so you pay only for storage.
- The free offer gives monthly allowances and can pause instead of billing.

**You now know how Azure SQL Database is sized and sold.** Next, lesson 10.4 makes sure the café can
get its data back.
