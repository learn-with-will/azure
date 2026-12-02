---
slug: access-tiers-and-lifecycle
title: "Access tiers and lifecycle"
topic: storage
kind: task
summary: "Hot, cool, cold and archive: cheaper storage for rarely read data, minimum days, rehydration, smart tier, and a lifecycle rule that ages the café's receipts."
goal: "Choose an access tier by how often data is read, set a blob's tier, and write a lifecycle policy that moves receipts to cool, then archive, then deletes them."
requires: [blob-storage, storage-redundancy]
api: ["az storage blob set-tier", "management-policy create", "daysAfterModificationGreaterThan"]
aliases: [blob-storage-containers-and-tiers, blob-lifecycle-management-rules]
tags: [storage, access-tiers, archive, lifecycle-management, costs]
related: [blob-storage, storage-redundancy, azure-pricing, backup-and-disaster-recovery]
---
## Why you need it

> **Key idea:** data you **rarely read** shouldn't pay the price of data you read **all day**.

The café keeps every receipt for years, because the tax office may ask. Almost nobody reads a
receipt after the first month. Menu photos are the opposite: read on every page view. Storing both
the same way wastes money on the receipts.

Blob Storage solves this with **access tiers**: the less often you read data, the cheaper it is to
store and the dearer it is to read. A **lifecycle policy** then moves data between tiers as it ages,
so nobody has to remember.

## The tiers

> **Key idea:** **storage** gets cheaper and **reading** gets dearer as you go from hot to archive.

| Tier | Keep data at least |
|---|---|
| Hot | No minimum |
| Cool | 30 days |
| Cold | 90 days |
| Archive | 180 days |

- **Hot** is for data in active use: the highest storage cost, the lowest access cost.
- **Cool** and **cold** are **online** tiers for data read rarely but needed straight away. Reads are
  as fast as hot; storage costs less and access costs more.
- **Archive** is **offline**: the cheapest storage, but a blob there **can't be read** until it's
  moved back to an online tier.

The minimums matter. Delete, overwrite or move a blob out of a tier early, and Microsoft charges an
**early deletion** fee for the remaining days. Microsoft's example: a blob deleted 45 days after it
went to archive is charged for the other 135 days.

Tiers apply to **block blobs** only. A new general-purpose v2 account's **default access tier** is
hot, and blobs without their own tier follow the account's default. That's why lesson 9.3 showed
`"tier": "Hot"`.

## Archive and rehydration

> **Key idea:** getting data **out of archive** takes **hours**, so archive only what can wait.

To read an archived blob, you **rehydrate** it: set its tier back to hot, cool or cold. Microsoft
gives two priorities for blobs under 10 GB:

- **Standard**, the default: may take up to 15 hours.
- **High**: may finish in under an hour, and costs more.

If the tax office asks for a receipt from three years ago, the café requests it in the morning and
has it by the next day. That's acceptable for receipts, and it's why menu photos never go to
archive. Remember also from lesson 9.2: ZRS, GZRS and RA-GZRS accounts don't support archive.

## Smart tier

> **Key idea:** **smart tier** moves blobs between hot, cool and cold **for you**, based on access.

Microsoft's **smart tier** is an account default tier that watches access. New data starts hot.
After 30 days without access a blob moves to cool; after 60 more days, to cold. Reading it moves it
straight back to hot. It never uses archive, works only on block blobs, and requires a
**zone-redundant** account (ZRS, GZRS or RA-GZRS) of type general-purpose v2.

That suits the café's production photos account from lesson 9.2, which is ZRS: popular photos stay
hot, a discontinued cake's photo drifts to cold. The receipts need archive, so they use a lifecycle
policy instead.

## Try it

You need the photos account from lesson 9.3 (`RG`, `ST`) and your data role on it.

**Step 1. Change one blob's tier by hand.**

```bash
# cafe-photos (Bash)
az storage blob set-tier --account-name $ST --container-name photos \
  --name scone.jpg --tier Cool --auth-mode login
az storage blob show --account-name $ST --container-name photos --name scone.jpg \
  --auth-mode login --query properties.blobTier
```

**Step 2. Add receipts.** A container for them, and a sample file:

```bash
# cafe-photos (Bash)
az storage container create --account-name $ST --name receipts --auth-mode login
echo "2026-12-01 table 4: 2 x latte 7.00" > r-0001.txt
az storage blob upload --account-name $ST --container-name receipts \
  --name 2026/12/r-0001.txt --file r-0001.txt --auth-mode login
```

The `/` in the blob name works like a folder: `2026/12/` groups receipts by month.

**Step 3. Write the lifecycle policy.** A policy is a JSON document of rules. This rule matches
block blobs whose names start with `receipts/` (the container name comes first), and acts on their
**last modified** time:

```json
{
  "rules": [
    {
      "name": "age-receipts",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": [ "blockBlob" ],
          "prefixMatch": [ "receipts/" ]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": { "daysAfterModificationGreaterThan": 30 },
            "tierToArchive": { "daysAfterModificationGreaterThan": 90 },
            "delete": { "daysAfterModificationGreaterThan": 2555 }
          }
        }
      }
    }
  ]
}
```

Save it as `policy.json`. Cool after 30 days, archive after 90, deleted after 2,555 days, about
seven years. Each stage keeps the blob past the previous tier's minimum: cool for 60 days (at least
30), archive for years (at least 180).

**Step 4. Apply it.**

```bash
# cafe-photos (Bash)
az storage account management-policy create --account-name $ST \
  --resource-group $RG --policy @policy.json
```

Microsoft notes that a new or changed policy can take **up to 24 hours** before its first run, so
nothing moves straight away. `az storage account management-policy show` displays it.

## How lifecycle rules run

> **Key idea:** rules run **in the background**, and when actions overlap the **cheapest** wins.

A policy can hold up to 100 rules. Each rule has **filters** (blob types, name prefixes, blob index
tags), **conditions** (days since creation, modification or last access) and **actions** (tier to
cool, cold or archive, or delete). When more than one action applies to a blob, lifecycle
management applies the least expensive one: delete beats archive, archive beats cool. Rules don't
touch system containers such as `$web`.

## Common mistakes

- **Archiving data you might need quickly.** Rehydration can take up to 15 hours.
- **Moving blobs before the minimum days.** Early deletion fees apply to cool, cold and archive.
- **Forgetting the container in `prefixMatch`.** The prefix must start with the container name.
- **Expecting archive in a zone-redundant account.** ZRS, GZRS and RA-GZRS don't support it.
- **Expecting a new policy to act at once.** Allow up to 24 hours.

## Recap

- Hot, cool, cold and archive trade storage price against access price; minimums are 0, 30, 90 and
  180 days.
- Archive is offline; rehydration takes up to 15 hours (standard) or about an hour (high).
- Smart tier moves blobs between hot, cool and cold automatically, on zone-redundant accounts.
- `az storage blob set-tier` changes one blob; a lifecycle policy changes many as they age.
- Lifecycle rules combine filters, conditions and actions; the cheapest matching action wins.

**You now know how to keep storage costs down as data ages.** Next, lesson 9.5 decides who may read
the café's blobs, and how.
