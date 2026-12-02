---
slug: backup-and-disaster-recovery
title: "Backup and disaster recovery"
topic: reliability
kind: concept
summary: "RTO and RPO for the café; backups for data (database, blobs, Azure Backup vaults and policies), Azure Site Recovery for whole machines, and a recovery drill."
goal: "Set RTO and RPO for each part of the café's app, choose backup and recovery services to meet them, and plan a recovery drill that proves they work."
requires: [database-backups, storage-redundancy, slas-and-composite-availability]
api: ["--enable-delete-retention", "Azure Backup", "Azure Site Recovery"]
aliases: [recovery-objectives-rto-and-rpo, azure-backup-and-azure-site-recovery]
tags: [reliability, backup, disaster-recovery, rto, rpo, site-recovery]
related: [database-backups, storage-redundancy, resource-locks, slas-and-composite-availability]
---
## Why you need it

> **Key idea:** redundancy survives **hardware** failing; only **backups** survive **mistakes** and attacks.

Lesson 22.1 made the café's app survive a failing instance or zone. That doesn't help if a
developer runs a `DELETE` without a `WHERE`, ransomware encrypts the photos, or a script deletes the
wrong storage account. Redundancy faithfully copies the damage everywhere.

**Backup** keeps earlier copies of data you can restore. **Disaster recovery (DR)** is the wider
plan for getting the whole app running again after a major outage, such as a region failing.

## RTO and RPO for the café

> **Key idea:** decide how much data you **can lose** (RPO) and how long you **can be down** (RTO), per part.

Lesson 10.4 defined both:

- **Recovery point objective (RPO):** the maximum acceptable data loss, measured in time.
- **Recovery time objective (RTO):** the maximum acceptable downtime.

Microsoft warns that aiming for zero of both is difficult and costly, and that business and
technical people should agree realistic targets together. The café's owner decides:

| Part | RPO | RTO |
|---|---|---|
| Orders database | 15 minutes | 4 hours |
| Menu photos | 1 day | 1 day |
| Web app | Nothing to lose | 4 hours |

The web app holds no data: its code is in Git and its settings are in scripts, so recovery means
redeploying. The orders are what matter.

## Backups for each part

> **Key idea:** each service has its **own** backup; **Azure Backup** manages many of them in one place.

**The database.** Lesson 10.4: PostgreSQL backs itself up automatically, with point-in-time
restore to a new server and an RPO of up to five minutes, within a retention of up to 35 days.
That meets the café's 15 minutes. Geo-redundant backup, chosen at creation, allows restoring in
another region.

**The photos.** Blob **soft delete** keeps deleted or overwritten blobs for a retention period you
choose, from 1 to 365 days, and **versioning** keeps earlier versions of each blob:

```bash
# Cloud Shell
az storage account blob-service-properties update --resource-group rg-cafe-prod \
  --account-name $ST --enable-delete-retention true --delete-retention-days 14 \
  --enable-versioning true
```

**Azure Backup** is Azure's central backup service. It uses a **vault** to store backups and
**backup policies** for the schedule and retention. Microsoft lists many supported workloads,
including VMs, disks, Azure Files, blobs, and PostgreSQL flexible servers for long-term retention
beyond the built-in 35 days. Its vaults offer protections of their own:

- **Soft delete**: deleted backup data is kept for a period, against accidents and attackers.
- **Immutable backups**: recovery points can't be changed or deleted early.
- **Isolation**: backup data is stored apart from the production resources.

> **You might think:** "Zone-redundant or geo-redundant storage is a backup."
>
> **Actually:** replication copies **every** change, including deletions and encryption by
> ransomware, soon after it happens. A backup is a separate copy from **before** the damage.

## Azure Site Recovery

> **Key idea:** **Site Recovery** keeps whole **machines** running in another place, with **failover**.

**Azure Site Recovery** replicates VMs, from one Azure region to another or from on-premises to
Azure. If the primary site fails, you **fail over** to the copies, and later **fail back**.
Microsoft's own summary of the split: Azure Backup is for data protection, backup and restore;
for disaster recovery and failover, use Site Recovery.

The café runs no VMs in production, so it doesn't need Site Recovery. A business with a till
server on a VM would use it to meet an RTO of minutes rather than hours.

## A recovery drill

> **Key idea:** a backup you've **never restored** is a hope, not a plan.

Microsoft advises testing backups and restore processes to check they work and to learn how long
they take, because RTO must include that time. Site Recovery supports **drills** that don't affect
ongoing replication. The café's drill, twice a year:

1. **Restore the database** to a new server at a point in time, as in lesson 10.4, and time it.
2. **Point a test copy** of the web app at the restored server and check the orders are there.
3. **Restore a deleted photo** from soft delete.
4. **Write down** how long each step took, compare with the RTO, and fix what was slow.
5. **Delete** the restored copies.

```flow
d: Disaster | deleted orders @amber
r: Restore | point in time, new server @primary
c: Check | test app, timed @blue
o: Back online | within RTO @green
d -> r
r -> c
c -> o
```

## Common mistakes

- **Treating replication as backup.** It copies deletions too.
- **One RPO and RTO for everything.** Set them per part, by what each loses.
- **Never testing a restore.** The first restore shouldn't be during a real disaster.
- **Forgetting the restore time.** RTO must include it.
- **Backups in the same place as the damage.** Use vaults, soft delete and another region.

## Recap

- RPO is the acceptable data loss; RTO is the acceptable downtime; set them per part with the
  business.
- PostgreSQL's built-in backups give point-in-time restore; blob soft delete and versioning protect
  photos.
- Azure Backup stores backups in vaults with policies, soft delete and immutability.
- Azure Site Recovery replicates VMs for failover to another region; Backup is for restoring data.
- Test restores with regular drills and time them against the RTO.

**You now know how the café recovers from losing data.** Next, chapter 23 reviews the whole
architecture.
