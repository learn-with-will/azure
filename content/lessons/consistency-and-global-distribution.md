---
slug: consistency-and-global-distribution
title: "Consistency and global distribution"
topic: azure-cosmos-db
kind: concept
summary: "Add regions to the loyalty data, choose among Cosmos DB's five consistency levels (Session is the most used), and handle multi-region writes and conflicts."
goal: "Add regions to a Cosmos DB account, compare the five consistency levels and their trade-offs, and explain multi-region writes and conflict resolution."
requires: [azure-cosmos-db, partition-keys, regions]
api: ["az cosmosdb update --locations", "--default-consistency-level", "--enable-multiple-write-locations"]
aliases: [cosmos-db-five-consistency-levels, cosmos-db-global-distribution-and-multi-write]
tags: [databases, cosmos-db, consistency, replication, multi-region]
related: [azure-cosmos-db, partition-keys, regions, backup-and-disaster-recovery]
---
## Why you need it

> **Key idea:** copies in **several regions** make data closer and safer, but copies can briefly **disagree**.

The café opens a shop in Dublin, and its loyalty app is popular with tourists who collect stamps in
both cities. The data lives in West Europe. Cosmos DB can keep copies in more regions, so reads are
close to every customer and a regional outage doesn't stop the app. But replication between
regions takes time: a stamp written in one region reaches the others a moment later. How much that
moment matters is the **consistency** choice.

## Adding regions

> **Key idea:** add or remove regions **at any time**; the app keeps running.

Microsoft states you can add or remove an account's regions at any time without pausing or
redeploying the application. Each region gets a **failover priority**; 0 is the write region:

```bash
# Cloud Shell
az cosmosdb update --name <account> --resource-group rg-cafe-dev \
  --locations regionName=westeurope failoverPriority=0 \
  --locations regionName=northeurope failoverPriority=1
```

Throughput is provisioned in **every** region, so each added region multiplies the RU/s you pay for.
Microsoft states 99.999% read and write availability for multi-region databases. With
`--enable-automatic-failover true`, Cosmos DB moves the write region if the current one has an
outage. Serverless accounts (lesson 16.1) can't add regions.

## Five consistency levels

> **Key idea:** from **Strong** to **Eventual**, each step trades **freshness** for **latency**, **availability** and **cost**.

Most distributed databases offer only strong or eventual consistency. Cosmos DB offers five, from
strongest to weakest:

| Level | A read sees |
|---|---|
| Strong | The latest committed write |
| Bounded staleness | At most K versions or T time behind |
| Session | Your own writes, in your session |
| Consistent prefix | Writes in order, maybe not the latest |
| Eventual | Some version; it converges |

- **Strong** commits a write only when all regions have it, so writes are slower. Microsoft blocks
  it by default for accounts whose regions are more than 8,000 km apart.
- **Bounded staleness** limits how far behind reads can be, by versions (K) or time (T).
- **Session** guarantees **read-your-writes** within a client session: the customer who just earned
  a stamp sees it. Microsoft calls it the most widely used level, with write latency and throughput comparable to eventual consistency.
- **Consistent prefix** never shows writes out of order.
- **Eventual** gives no ordering guarantee, only that copies converge.

Strong and bounded staleness also read from two replicas, so Microsoft notes their reads cost
**twice** the RUs of the weaker levels.

> **You might think:** "Strong consistency is always the safe choice."
>
> **Actually:** it costs latency on every write, double RUs on reads, and can't be used with
> multi-region writes. Most apps need **Session**: each user sees their own changes at once.

For the café, a customer must see their own new stamp; another shop seeing it a moment later is
harmless. **Session** fits.

## Consistency and lost data

> **Key idea:** in a region-wide outage, consistency also decides **how much recent data** might be lost.

Microsoft's table of recovery point objectives (lesson 22.4) for accounts with more than one region:

| Level, one write region | RPO |
|---|---|
| Strong | 0 |
| Bounded staleness | K versions or T time |
| Session, prefix, eventual | Under 15 minutes |

A single-region account has an RPO of under 240 minutes at any level.

## Multi-region writes and conflicts

> **Key idea:** writing in **every** region is fastest, but two regions can change the **same item** at once.

With `--enable-multiple-write-locations true`, every region accepts writes. That lowers write
latency for distant customers, but two regions may update the same item at the same moment: a
**conflict**. Cosmos DB resolves conflicts with a policy on each container:

- **Last Write Wins** (the default) keeps the version with the highest timestamp, `_ts`, or, in the
  NoSQL API, another numeric property you choose.
- **Custom** runs your own merge stored procedure; it's NoSQL-only and set when the container is
  created. Unresolved conflicts go to a **conflicts feed** for the app to handle.

Multi-region write accounts can't use Strong consistency. The café's stamps are new items rather
than updates to shared ones, so conflicts are rare; a single write region is simpler until a second
continent justifies more.

## Common mistakes

- **Choosing Strong by reflex.** Session gives users their own writes at a fraction of the cost.
- **Forgetting the bill multiplies.** RU/s are provisioned in every region.
- **Expecting serverless to go multi-region.** It's single-region only.
- **Multi-region writes without a conflict plan.** Know what Last Write Wins will discard.
- **Assuming one region is enough for every outage.** Its RPO is up to 240 minutes.

## Recap

- Regions can be added or removed at any time; failover priority 0 is the write region.
- Five levels: Strong, Bounded staleness, Session (the most widely used), Consistent prefix, Eventual.
- Stronger levels cost latency and, for Strong and bounded staleness, double read RUs.
- Multi-region writes lower latency but bring conflicts: Last Write Wins by default, or a custom merge.
- Strong can't combine with multi-region writes; the café uses Session and one write region.

**You now know how Cosmos DB balances freshness, speed and safety across regions.** Next, chapter 17
watches the café's services with Azure Monitor.
