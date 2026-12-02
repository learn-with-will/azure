---
slug: azure-cosmos-db
title: "Azure Cosmos DB"
topic: azure-cosmos-db
kind: concept
summary: "The café's loyalty card history in Cosmos DB: accounts, databases, containers and items; the APIs; request units; provisioned, autoscale or serverless."
goal: "Describe Cosmos DB's resource model and APIs, explain request units, and choose between provisioned, autoscale and serverless throughput for a workload."
requires: [databases-on-azure]
api: ["az cosmosdb create", "az cosmosdb sql container create", "RU/s"]
aliases: [cosmos-db-architecture-and-multi-model-apis, request-units-and-capacity-planning]
tags: [databases, cosmos-db, nosql, request-units, throughput]
related: [partition-keys, consistency-and-global-distribution, databases-on-azure, azure-database-for-postgresql]
---
## Why you need it

> **Key idea:** some data is a **stream of small documents** read by one key; a NoSQL database fits it better than tables.

The café starts a loyalty card: every coffee earns a stamp, ten stamps a free drink. Each stamp is a
small record: who, which shop, when, what. There will be many of them, written all day from three
shops, and nearly every read asks one question: "what's this customer's history?" No joins, no
reports across everything. Lesson 10.1 pointed to **Azure Cosmos DB**, Azure's NoSQL database, for
data like this. Orders stay in PostgreSQL (lesson 10.2).

## Accounts, databases, containers and items

> **Key idea:** an **account** holds **databases**; a database holds **containers**; containers hold JSON **items**.

| Level | The café's example |
|---|---|
| Account | `cosmos-cafe` |
| Database | `loyalty` |
| Container | `stamps` |
| Item | One stamp, as JSON |

A **container** here is Cosmos DB's collection of items, not a Docker container. Containers are
schema-agnostic: items can have different shapes. One stamp:

```json
{
  "id": "6f1c2a9e",
  "customerId": "c-1042",
  "shopId": "high-street",
  "drink": "latte",
  "stampedAt": "2026-12-02T08:14:00Z"
}
```

Every container needs a **partition key**, such as `/customerId`, chosen when it's created; lesson
16.2 is about choosing it.

## The APIs

> **Key idea:** pick the API by **what the app already speaks**; for new apps, **NoSQL** is the native one.

Cosmos DB offers several APIs over the same engine:

- **NoSQL**, the native API, with SQL-like queries over JSON items. New apps such as the café's use
  this one.
- **MongoDB (RU)**, **Apache Cassandra**, **Apache Gremlin** (graphs) and **Table**, for apps written
  for those databases.

Two related products have their own names now: **Azure DocumentDB** was previously named vCore-based
Azure Cosmos DB for MongoDB, and Microsoft says **Azure Cosmos DB for PostgreSQL** is on a retirement
path and no longer recommended for new projects.

## Request units

> **Key idea:** every operation costs **request units (RUs)**; throughput is measured in **RU per second**.

A **request unit** abstracts the CPU, I/O and memory an operation needs. Microsoft's reference point:
reading one item of about 1 KB by its ID and partition key costs **1 RU**. Writes and queries cost
more; queries that must search many partitions cost more still. The cost of an operation is
deterministic and returned in the response, so you can measure it.

If requests need more RU/s than are available, Cosmos DB rate-limits them with status **429**. The
SDKs retry automatically, typically up to nine times, but sustained 429s mean the throughput is too
low or unevenly used.

## Three ways to pay for throughput

> **Key idea:** **provisioned** for steady load, **autoscale** for varying load, **serverless** for light or bursty use.

| Mode | Suits |
|---|---|
| Provisioned | Steady, predictable traffic |
| Autoscale | Busy hours, quiet nights |
| Serverless | Light, intermittent traffic |

- **Provisioned throughput:** you set RU/s, in steps of 100, on a container or a database; you're
  billed per hour for what you set, used or not.
- **Autoscale:** you set a maximum, `Tmax`; Cosmos DB scales between 10% of it and the maximum,
  billing per hour for the highest RU/s reached. The smallest maximum is 1,000 RU/s.
- **Serverless:** no throughput to set; you're billed for RUs consumed. A serverless account runs in
  **one region** only.

**Free tier:** one account per subscription can opt in at creation and get the first 1,000 RU/s and
25 GB free.

> **You might think:** "Serverless is always cheapest, since I only pay for what I use."
>
> **Actually:** Microsoft's own comparison shows heavy, steady use costing more on serverless than
> on provisioned throughput. Serverless suits a low average with occasional peaks.

The café's loyalty traffic follows opening hours: busy mornings, nothing at night. **Autoscale**
fits, or serverless while the scheme is small.

## What creating one looks like

> **Key idea:** account, database and container, each with one command.

```bash
# Cloud Shell
az cosmosdb create --name cosmos-cafe-$RANDOM --resource-group rg-cafe-dev \
  --locations regionName=westeurope failoverPriority=0 \
  --default-consistency-level Session
az cosmosdb sql database create --account-name <account> \
  --resource-group rg-cafe-dev --name loyalty
az cosmosdb sql container create --account-name <account> \
  --resource-group rg-cafe-dev --database-name loyalty --name stamps \
  --partition-key-path /customerId --max-throughput 1000
```

`--max-throughput` makes the container autoscale, up to 1,000 RU/s. Data access from the API then
uses `@azure/cosmos` with a managed identity, as lesson 13.4 did for Blob Storage.

## Common mistakes

- **Moving relational data to Cosmos DB for fashion.** Orders with joins and reports stay relational.
- **Confusing a Cosmos DB container with a Docker container.** Here it's a collection of items.
- **Provisioning far more RU/s than needed.** Provisioned throughput is billed whether used or not.
- **Serverless for a multi-region plan.** Serverless accounts stay in one region.
- **Ignoring the RU charge of queries.** Measure it; it's in every response.

## Recap

- An account holds databases, databases hold containers, containers hold JSON items.
- NoSQL is the native API; MongoDB (RU), Cassandra, Gremlin and Table serve existing apps.
- A 1 KB point read costs 1 RU; throughput is RU/s.
- Provisioned suits steady load, autoscale varying load (10% to 100% of a maximum), serverless light
  load in one region.
- One free-tier account per subscription gets 1,000 RU/s and 25 GB free.

**You now know how Cosmos DB stores and charges for the café's loyalty data.** Next, lesson 16.2
chooses the partition key that decides how it scales.
