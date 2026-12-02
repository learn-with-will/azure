---
slug: database-backups
title: "Database backups"
topic: relational-databases
kind: concept
summary: "Managed databases back themselves up. How long backups are kept, restoring to a point in time as a new server, geo-restore, and long-term retention."
goal: "Describe automatic backups and retention for PostgreSQL and Azure SQL, restore a database to a point in time, and explain geo-restore, RPO and RTO."
requires: [azure-database-for-postgresql, azure-sql-database, storage-redundancy]
api: ["az postgres flexible-server restore", "az sql db restore", "--restore-time"]
aliases: [azure-sql-automated-backups-and-recovery]
tags: [databases, backups, point-in-time-restore, geo-restore, disaster-recovery]
related: [azure-database-for-postgresql, azure-sql-database, storage-redundancy, backup-and-disaster-recovery]
---
## Why you need it

> **Key idea:** backups are only worth something if you know how to **get data back**.

At 10:05 on a busy morning, someone at the café runs a cleanup script against the wrong database
and deletes every order from the last month. Lesson 9.2 warned that redundancy doesn't help here:
the delete reached every copy. What helps is a **backup** from 10:04.

Managed databases take backups for you. This lesson shows what they keep, for how long, and how a
restore works, for both PostgreSQL and Azure SQL Database.

## Automatic backups

> **Key idea:** backups start **when the server is created**, with nothing to set up.

Both services combine full copies of the data with **transaction log** backups, the record of every
change:

| Service | How it backs up |
|---|---|
| PostgreSQL flexible server | Daily snapshots, plus transaction logs |
| Azure SQL Database | Weekly full, 12–24 h differential, ~10 min logs |

- **PostgreSQL flexible server** takes a full snapshot right after the server is created, then a
  daily differential snapshot, and backs up the transaction log as it's written. Microsoft states
  the recovery point objective can be up to five minutes.
- **Azure SQL Database** takes full backups every week, differential backups every 12 or 24 hours,
  and transaction log backups about every 10 minutes.

**Retention** decides how far back you can go. Both keep **7 days** by default. PostgreSQL allows 7
to 35 days; Azure SQL 1 to 35 (Basic databases up to 7). For longer, both offer **long-term
retention**, up to 10 years, for compliance.

## Point-in-time restore

> **Key idea:** you restore to **any moment** in the retention period, into a **new** server or database.

**Point-in-time restore (PITR)** rebuilds the data as it was at a moment you choose: the last full
backup, then the logs replayed up to that moment.

Neither service overwrites the original:

- PostgreSQL restores the **whole server** to a **new server** in the same region.
- Azure SQL restores to a **new database** on the same logical server. Microsoft says plainly: you
  can't overwrite an existing database during restore.

For the café's bad morning, restore to 10:04:

```bash
# Cloud Shell: PostgreSQL, a new server as of 10:04 UTC
az postgres flexible-server restore --resource-group rg-cafe-dev \
  --name psql-cafe-restored --source-server $PG \
  --restore-time "2026-12-02T10:04:00Z"
```

The Azure SQL equivalent, for comparison:

```bash
# Cloud Shell: Azure SQL, a new database as of 10:04 UTC
az sql db restore --resource-group rg-cafe-dev --server sql-cafe-dev \
  --name cafe --dest-name cafe-restored --time "2026-12-02T10:04:00"
```

The restore times are **UTC**. Then you either copy the lost rows back into the original, or point
the app at the restored copy. With PostgreSQL, Microsoft reminds you to change the server name in
the connection settings and reapply any server parameters.

> **You might think:** "I can restore just the `orders` table."
>
> **Actually:** PostgreSQL's restore covers the **whole server**. Microsoft's advice is to restore
> to a new server and then copy or drop what you don't need.

## When a whole region fails

> **Key idea:** **geo-restore** rebuilds the database in **another region** from geo-redundant backups.

If the primary region is unavailable, **geo-restore** creates the server or database in another
region from backups copied there:

- Azure SQL stores backups in **geo-redundant** storage by default, so geo-restore is available
  unless you chose zone or local backup storage.
- PostgreSQL needs **geo-redundant backup** chosen **when you create the server**; it can't be
  turned on later. Backups are copied to the paired region asynchronously, so expect up to an hour
  of lost data, and wait at least an hour after creating a server before relying on it.

## RPO and RTO

> **Key idea:** **RPO** is how much data you can lose; **RTO** is how long you can be down.

- The **recovery point objective (RPO)**, from lesson 9.2, is how much recent data a restore might
  miss: up to five minutes for PostgreSQL's point-in-time restore, up to an hour for its geo-restore.
- The **recovery time objective (RTO)** is how long recovery takes. Microsoft puts a PostgreSQL
  restore at a few minutes to a few hours, depending on size and how many logs must be replayed.

The café decides it can lose five minutes of orders and be down for an hour. Point-in-time restore
meets that for mistakes. Chapter 22 returns to disaster recovery for the whole system.

## Practising a restore

> **Key idea:** a backup you've **never restored** is a hope, not a plan.

Restore the café's dev server to a new one once, check the orders are there, then delete the copy.
Note also that a **stopped** PostgreSQL server keeps its existing backups but takes no new ones
until it starts again.

## Common mistakes

- **Treating redundancy as a backup.** Deletes reach every copy; restore from a backup instead.
- **Expecting a restore to overwrite.** Both services restore into a new server or database.
- **Deciding on geo-backup later.** For PostgreSQL, it's chosen at creation.
- **Local times in `--restore-time`.** Restore times are UTC.
- **Never testing.** Practise a restore before the day you need one.

## Recap

- Both services back up automatically: full or snapshot backups plus transaction logs.
- Retention is 7 days by default, up to 35; long-term retention keeps backups up to 10 years.
- Point-in-time restore creates a new server (PostgreSQL) or database (Azure SQL) as of a moment you
  choose.
- Geo-restore recovers in another region from geo-redundant backups.
- RPO is the data you can lose; RTO is the time to recover.

**You now know how the café gets its orders back.** Next, chapter 11 builds a private network for the
café's services.
