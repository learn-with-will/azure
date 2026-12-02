---
slug: partition-keys
title: "Partition keys"
topic: azure-cosmos-db
kind: concept
summary: "How Cosmos DB spreads data: logical and physical partitions, hot partitions, and choosing the loyalty data's key from /customerId, /shopId and the date."
goal: "Explain logical and physical partitions and their limits, recognize a hot partition, and choose a partition key from cardinality and query patterns."
requires: [azure-cosmos-db]
api: ["--partition-key-path", "logical partition", "hierarchical partition keys"]
aliases: [cosmos-db-partition-key-selection]
tags: [databases, cosmos-db, partitioning, scaling, design]
related: [azure-cosmos-db, consistency-and-global-distribution, databases-on-azure, autoscaling]
---
## Why you need it

> **Key idea:** the partition key decides **where** each item lives, and it **can't be changed** later.

Lesson 16.1 created the `stamps` container with `/customerId` as its partition key, without saying
why. That choice matters more than any other in Cosmos DB: it decides how data and requests spread
across the machines underneath, which decides whether the container scales smoothly or stalls.
Microsoft is blunt: once you select a partition key, you can't change it in place; changing it means
moving the data to a new container.

## Logical and physical partitions

> **Key idea:** items with the **same key value** form a **logical partition**; Cosmos DB places logical partitions on **physical** ones.

- A **logical partition** is all the items with the same partition key value, such as every stamp
  for customer `c-1042`. There's no limit to how many there are; each can hold up to **20 GB**.
- A **physical partition** is the storage and compute underneath. Each serves up to **10,000 RU/s**
  and stores up to **50 GB**. Cosmos DB hashes each key value to place logical partitions on physical
  ones, and splits physical partitions as data and throughput grow. You don't manage them.

```flow
k: Partition key value | "c-1042" @neutral
h: Hash @primary
p1: Physical partition 1 @blue
p2: Physical partition 2 @blue
k -> h
h -> p1: some key values
h -> p2: others
```

Because one logical partition always lives on one physical partition, it shares that partition's
**10,000 RU/s** limit too. And transactions, through stored procedures or triggers, only work within
one logical partition.

## Hot partitions

> **Key idea:** throughput is **divided evenly** among physical partitions; a key that **concentrates** traffic wastes the rest.

Provisioned throughput is split equally among physical partitions. If most requests go to a few key
values, their partitions run out of RU/s and return 429s while the others sit idle. Microsoft calls
these **hot** partitions. The fix is a key that spreads **both** storage and requests.

## Choosing the café's key

> **Key idea:** look for **many distinct values**, **even** use, and a match with the **queries** you run most.

Microsoft's guidance: the key should be a value that doesn't change, have **high cardinality** (many
possible values), spread RU consumption and storage evenly, and match common query filters.

| Key | Verdict |
|---|---|
| `/shopId` | Only three values: hot |
| `/stampedAt` date | Today's writes in one place: hot |
| `/customerId` | Thousands of values, matches reads |

- **`/shopId`** has three values, so at most three logical partitions; the busiest shop's partition
  gets hot, and each can never exceed 20 GB.
- **The date** spreads data over time, but every write today goes to today's partition.
- **`/customerId`** has a value per customer, spreads writes across all of them, and the main query,
  "this customer's stamps", reads **one** partition.

> **You might think:** "A random ID spreads perfectly, so it's the safest key."
>
> **Actually:** it spreads writes well, but queries that don't filter on it must check **every**
> partition. Microsoft warns that high cardinality isn't enough without query alignment.

A query without the partition key is a **cross-partition** query: Microsoft notes an overhead of
about 2 to 3 RU for each extra physical partition checked. With few partitions that's small; as
the container grows, it adds up.

## When one key isn't enough

> **Key idea:** **hierarchical partition keys** combine up to **three** properties.

If a single value could exceed 20 GB, such as one huge business customer, **hierarchical partition
keys** let a container use up to three levels, for example `/shopId` then `/customerId`. Queries
that give the first level can still target a subset of partitions. The café's customers are far
from 20 GB each, so `/customerId` alone is enough.

## Common mistakes

- **Low-cardinality keys**, such as status, type or shop. They make few, hot partitions.
- **A date or timestamp key** for data written now. Today's partition gets all the writes.
- **A key no query uses.** Every read becomes cross-partition.
- **A property that changes.** Partition key values can't be updated in place.
- **Thinking you can fix it later.** Changing the key means a new container and a data move.

## Recap

- Items with the same key value form a logical partition (up to 20 GB, 10,000 RU/s).
- Physical partitions (up to 50 GB, 10,000 RU/s) are managed by Cosmos DB through hashing.
- Uneven keys make hot partitions; throughput is split evenly, so the rest goes unused.
- Choose a key with many values, even use, and alignment with common queries.
- The café uses `/customerId`; hierarchical keys handle values that would outgrow 20 GB.

**You now know how to choose a partition key that scales.** Next, lesson 16.3 spreads the loyalty
data across regions and chooses how consistent it must be.
