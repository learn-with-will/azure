---
slug: regions
title: "Regions"
topic: global-infrastructure
kind: concept
summary: "Datacenters, regions and geographies; why services differ by region; region pairs and regions without one; sovereign clouds; and how to choose a region."
goal: "Explain region and geography, say what a region pair does and doesn't give you, name the sovereign clouds, and choose a region for the café."
requires: [microsoft-azure, azure-cli]
aliases: [azure-regions-and-geographies, region-pairs-and-sovereignty, selecting-azure-regions]
tags: [region, geography, region-pair, sovereign-cloud, data-residency]
related: [availability-zones, resource-groups, azure-pricing, backup-and-disaster-recovery]
---
## Why you need it

> **Key idea:** almost everything you create in Azure lives in **one region** that you choose.

When the café creates its first resource in chapter 4, Azure asks a question before anything else:
**where?** The answer is a region, such as West Europe or East US. It decides how far the café's
data travels to reach customers, which laws that data falls under, which services are on offer and
even the price.

Moving a resource to another region later usually means creating it again there. So it pays to
understand regions before the café creates anything.

## Datacenters and regions

> **Key idea:** a region is a set of **datacenters** close together, joined by a fast network.

Azure starts with **datacenters**: buildings of servers with their own power, cooling and network
(lesson 1.1). You never pick a datacenter. You pick a region.

> **Region:** a set of Azure datacenters in one area, connected by a high-capacity, low-latency
> network. Azure has over 70 of them.

Inside a region, Azure decides which machines run your resources. Many regions also split their
datacenters into availability zones, which lesson 3.2 covers.

Each region has two names: a display name for people and a short name for commands.

| In the portal | In the CLI and templates |
|---|---|
| West Europe | `westeurope` |
| East US 2 | `eastus2` |
| Sweden Central | `swedencentral` |

To list the regions your subscription can use, with both names:

```bash
# Cloud Shell (Bash)
az account list-locations --query "[].{name:name, display:displayName}" --output table
```

## Geographies and data residency

> **Key idea:** a geography is a **data residency** boundary that holds one or more regions.

> **Geography:** an area such as the United States or Europe that contains one or more regions and
> acts as a fixed boundary for where data is stored.

If a law or a customer contract says the café's data must stay in Europe, the café picks a region in
the Europe geography. Every region belongs to exactly one geography.

A few services aren't tied to a region at all. Microsoft calls them **nonregional** services and runs
them across two or more regions. Microsoft Entra ID (lesson 2.1) is one: you don't choose a region
for it, although you can choose the geographic area where its data is kept.

## Not every service is everywhere

> **Key idea:** check that a region **offers** what you need before you choose it.

Regions don't all offer the same things. Some services, some virtual machine sizes and some storage
types are only available in certain regions. Microsoft keeps a "Products available by region" page
for checking.

Regions also differ in price. The same virtual machine can cost more in one region than in another.
Lesson 5.1 shows how to compare.

## Region pairs

> **Key idea:** a region pair is a **partner region** some services use for copies; it doesn't protect you by itself.

> **Region pair:** two regions, usually in the same geography, that Microsoft has associated. You
> can't choose your own pairs.

West Europe and North Europe are a pair, as are East US and West US. What a pair gives you, according
to Microsoft's reliability documentation:

- **Recovery order.** If a whole geography goes down, one region in every pair is restored first.
- **Updates one at a time.** Microsoft staggers planned updates across a pair.
- **Data stays in the geography.** Almost every pair is within one geography.

A small number of services use the pair directly. For example, geo-redundant storage can copy data
to the paired region (lesson 9.2).

Some pairs only work in one direction. Brazil South's pair is South Central US, outside Brazil, but
South Central US isn't paired back with Brazil South. And **many newer regions have no pair at all**,
such as Italy North, Poland Central and Spain Central. They rely on availability zones instead.

> **You might think:** "If I put the café in a paired region, Azure will fail over to the pair
> automatically."
>
> **Actually:** Microsoft states that deploying to a paired region "doesn't automatically make them
> more resilient", and you shouldn't rely on Microsoft-managed failover as your recovery plan. You
> design your own recovery, paired or not (chapter 22).

## Sovereign clouds

> **Key idea:** sovereign clouds are **separate** instances of Azure for strict legal needs.

Besides the regions anyone can use, Microsoft runs instances of Azure that are isolated from the
main one:

- **Azure Government**: physically isolated datacenters in the US only, for US government agencies
  and their partners, who must prove they are eligible.
- **Microsoft Azure operated by 21Vianet**: Azure in China, physically separated and run by
  21Vianet, not by Microsoft directly.

They work much like normal Azure, but often with fewer services and features. A café never needs one.

## Choosing a region

> **Key idea:** choose by **rules** first, then **closeness**, then **features**, then price.

Microsoft lists the main factors. In the order the café works through them:

1. **Data residency.** Which geography must the data stay in? That rules regions out.
2. **Latency.** Choose a region close to the customers, so pages load fast.
3. **Availability zones.** Prefer a region that has them (lesson 3.2).
4. **Services.** Check that everything the café needs is offered there.
5. **Price.** Compare the remaining candidates (lesson 5.1).

The café's customers are in western Europe and it wants zones. West Europe fits all five, so this
course uses `westeurope` in its examples. Use the region closest to you; every command works with
any region.

## Common mistakes

- **Choosing a region far from your users.** Every request travels there and back.
- **Assuming a service is available everywhere.** Check before you build, not after.
- **Treating a region pair as automatic disaster recovery.** It isn't; you plan recovery yourself.
- **Spreading one app across random regions.** Keep the parts that talk to each other in the same
  region, unless you're designing for multiple regions on purpose.

## Recap

- A region is a set of datacenters in one area with a fast network; Azure has over 70.
- A geography, such as Europe, holds regions and is a data residency boundary.
- Services, VM sizes and prices differ by region.
- Region pairs give recovery order, staggered updates and same-geography copies for some services;
  many newer regions have no pair, and a pair is not automatic failover.
- Azure Government and Azure operated by 21Vianet are separate sovereign clouds.
- Choose by data residency, latency, zones, services, then price.

**You now know what a region is and how to pick one.** Next, lesson 3.2 looks inside a region at
availability zones.
