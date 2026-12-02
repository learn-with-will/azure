---
slug: storage-redundancy
title: "Storage redundancy"
topic: storage
kind: concept
summary: "LRS, ZRS, GRS and GZRS, plus read access to the secondary: how many copies Azure keeps, where, what each survives, and what the café chooses."
goal: "Explain LRS, ZRS, GRS, GZRS and their read-access variants, say what failure each survives, and choose redundancy for a workload."
requires: [storage-accounts, availability-zones, regions]
api: ["--sku Standard_LRS", "--sku Standard_GRS"]
aliases: [storage-replication-lrs-zrs-grs]
tags: [storage, redundancy, lrs, zrs, grs, gzrs]
related: [storage-accounts, availability-zones, regions, backup-and-disaster-recovery]
---
## Why you need it

> **Key idea:** Azure always keeps **several copies**; you choose **where** they are.

In lesson 5.3 you passed `--sku Standard_LRS` to save money, and the lesson said the default copies
everything to a second region. That choice is **redundancy**. Microsoft states that Azure Storage
always stores multiple copies of your data, to survive anything from a failed drive to a natural
disaster. What you choose is how far apart those copies are, and that decides both the price and
what the data survives.

## In the primary region: LRS and ZRS

> **Key idea:** **LRS** keeps three copies in **one datacenter**; **ZRS** spreads them across **availability zones**.

Every option starts with how data is copied in the region you picked, the **primary region**:

- **Locally redundant storage (LRS)** keeps the copies in a single datacenter. It's the cheapest
  option and protects against drive, server and rack failures. Microsoft is plain about the limit:
  a fire or flood in that datacenter could lose every copy.
- **Zone-redundant storage (ZRS)** copies data **synchronously** to three or more availability zones
  (lesson 3.2). A write succeeds only when it's stored in the zones. If one zone goes down, you can
  still read and write. Microsoft recommends ZRS for applications that need high availability.

## In a second region: GRS and GZRS

> **Key idea:** **geo** options add a copy in the **paired region**, sent **asynchronously**.

The geo options add a copy hundreds of miles away, in the region paired with yours (lesson 3.1).
You don't choose the secondary region; it follows from the primary.

- **Geo-redundant storage (GRS)** uses LRS in the primary region, then copies to the secondary.
- **Geo-zone-redundant storage (GZRS)** uses ZRS in the primary region, then copies to the secondary.

In the secondary region, data is always kept with LRS. The copy to it is **asynchronous**: Azure
confirms your write before it reaches the secondary. If the primary region were lost for good, the
latest writes might be missing. Microsoft calls that gap the **recovery point objective (RPO)**.

```flow
p: Primary region | LRS or ZRS @primary
s: Secondary region | LRS, the paired region @blue
p -> s: asynchronous copy
```

To support GZRS, a region needs both availability zones and a paired region.

## Read access to the secondary

> **Key idea:** with **RA-**, you can **read** the secondary copy at any time; without it, only after a failover.

With GRS or GZRS, the secondary copy isn't readable or writable until there's a **failover**, which
makes the secondary region the new primary. The read-access variants, **RA-GRS** and **RA-GZRS**,
let your app read from the secondary all the time, for example while the primary region has an
outage. Writes still go to the primary.

## What each option survives

> **Key idea:** pick the option by the **biggest failure** the data must survive.

| Option | Still have your data after… |
|---|---|
| LRS | A failed drive, server or rack |
| ZRS | A whole zone going down |
| GRS / RA-GRS | Losing the primary region |
| GZRS / RA-GZRS | A zone, and the region too |

Microsoft's durability figures over a year: at least eleven nines for LRS, twelve for ZRS, and
sixteen for GRS and GZRS.

> **You might think:** "With GZRS, my data can never be lost."
>
> **Actually:** Microsoft points out that every copy reflects the current state: a deletion or
> overwrite reaches all copies. Redundancy protects against **hardware and site failures**, not
> against your own mistakes. That's what soft delete, versioning and backups are for (lesson 22.4).

## The café's choices

> **Key idea:** redundancy is **per account**, so data with different needs goes in **different accounts**.

Microsoft notes that every service in a storage account shares its redundancy setting. So the café
splits its data by what it can afford to lose:

| Data | Choice |
|---|---|
| Dev and test data | LRS: easy to recreate |
| Menu photos in production | ZRS: must stay online |
| Receipts kept for the tax office | GRS: must survive a region |

Why GRS and not GZRS for receipts? Old receipts move to the **archive** tier (lesson 9.4), and
Microsoft doesn't support the archive tier in ZRS, GZRS or RA-GZRS accounts. GRS still survives the
loss of the region.

The CLI's `--sku` sets the option when you create an account, as performance tier and redundancy:

```bash
# Cloud Shell: production receipts account
az storage account create --name stcafereceipts --resource-group rg-cafe-prod \
  --location westeurope --sku Standard_GRS --kind StorageV2
```

Other values include `Standard_LRS`, `Standard_ZRS`, `Standard_GZRS`, `Standard_RAGRS` and
`Standard_RAGZRS`. Leave `--sku` out and you get `Standard_RAGRS`, which is why lesson 5.3 set it.
Microsoft documents how to change an account's redundancy later, but choosing well at the start is
simpler.

## Common mistakes

- **Treating redundancy as a backup.** Deletes and overwrites are copied too.
- **Accepting the default for test data.** `Standard_RAGRS` costs more than LRS and isn't needed.
- **Putting everything in one account.** Data with different needs ends up with the most expensive
  option, or the weakest.
- **Assuming the secondary is readable.** Only the RA- options allow reads without a failover.
- **Ignoring RPO.** Geo-replication is asynchronous; the last writes can be lost in a regional
  disaster.

## Recap

- LRS: three copies in one datacenter. ZRS: copies across three or more zones, written synchronously.
- GRS and GZRS add an asynchronous copy in the paired region; RA- variants make it readable.
- Choose by the biggest failure the data must survive: rack, zone or region.
- Redundancy isn't a backup: deletes are replicated.
- Redundancy is set per account with `--sku`; the CLI default is `Standard_RAGRS`.

**You now know how Azure keeps your data safe from failures.** Next, lesson 9.3 stores the café's
menu photos as blobs.
