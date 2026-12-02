---
slug: availability-zones
title: "Availability zones"
topic: global-infrastructure
kind: concept
summary: "Separate groups of datacenters in a region: zonal, zone-redundant and nonzonal resources, what happens when a zone fails, and what zones can't protect."
goal: "Explain what an availability zone is, tell zonal from zone-redundant resources, and describe what happens to each when one zone fails."
requires: [regions]
aliases: [availability-zones-and-datacenter-resilience]
tags: [availability-zones, zone-redundant, zonal, resilience]
related: [regions, storage-redundancy, slas-and-composite-availability, virtual-machine-scale-sets]
---
## Why you need it

> **Key idea:** a region can lose a **building**; zones let the café keep serving anyway.

The café chose West Europe in lesson 3.1. But a region is not one indestructible place. It is a set
of datacenters, and any one of them can lose power, cooling or its network. If all the café's
servers sit in the building that fails, the café is offline until it comes back.

Availability zones are Azure's answer inside a region. They come up again whenever you create a
virtual machine, a database or a storage account, usually as a single choice that's easy to skip.
This lesson explains what that choice means.

## Availability zones

> **Key idea:** a zone is a **separate** group of datacenters with its own power, cooling and network.

> **Availability zone:** a group of one or more datacenters within a region, with independent power,
> cooling and networking, so that a failure in one zone doesn't take down the others.

What Microsoft's documentation says about them:

- A region with zones has **at least three**. A few have more.
- Zones are typically **several kilometres apart**, usually within 100 km of each other: far enough
  that a storm or a local power cut is unlikely to hit two, close enough to be fast.
- They are joined by a high-performance network. Microsoft aims for a round trip between zones of
  under about **2 milliseconds**.
- **Not every region has zones.** West Europe, North Europe and Sweden Central do; some regions
  don't. Microsoft's list of Azure regions shows which.

Zones also help with smaller failures, such as one rack of servers. And Microsoft aims to roll out
updates to one zone at a time, so an app spread across zones keeps running during an update.

## Three ways a resource can use zones

> **Key idea:** a resource is either **pinned** to one zone, **spread** across zones, or **neither**.

| Kind | What it means |
|---|---|
| Zonal | Placed in one zone that **you** pick, such as zone 1 |
| Zone-redundant | **Azure** spreads it across several zones |
| Nonzonal | Azure puts it in any zone; you don't choose |

- **Zonal** resources, such as a virtual machine in zone 2, are isolated from failures in other
  zones but go down with their own zone. To survive a zone failure you deploy several, in different
  zones, and set up the traffic routing and copying between them yourself.
- **Zone-redundant** resources are spread by the service. Zone-redundant storage, for example, keeps
  copies of the data in several zones. If a zone fails, Microsoft fails over to the others for you.
- **Nonzonal** (or regional) resources are what you get when you don't use zones, or the region has
  none. Azure might place them in any zone, and if that zone fails, they can go down.

Zone support differs between services and even between tiers of the same service. Don't assume a
cheap tier supports zones; each service's reliability guide says which do.

## When a zone fails

> **Key idea:** with a zone-redundant app, a zone failure is a **blip**, not an outage.

Here's what happens to a café order app that runs zone-redundant, with copies in zones 1 and 2 (and
3, not shown), when zone 1 loses power. Step through it:

```sequence
@steps
actor you: Customer | orders on a phone @neutral
actor z1: Zone 1 | a copy of the app @blue
actor z2: Zone 2 | a copy of the app @green
you -> z1: GET /menu
= Azure spreads requests across the zones the app runs in.
you -> z2: POST /orders
= The next request may land in another zone. Both copies share the same data.
note z1: Power cut | zone 1 is down @red
= Zone 1's datacenters go dark. Zones 2 and 3 have their own power, so they keep running.
you -> z2: POST /orders
= Azure now sends requests only to the healthy zones. The customer notices nothing.
note z1: Power is back | zone 1 rejoins @green
= When the zone recovers, requests are spread across all zones again.
```

The same failure with a **single zonal** virtual machine in zone 1: the app is down until zone 1
comes back. With a **nonzonal** one: it depends on which zone Azure happened to use, which you can't
know in advance.

## Zone numbers

> **Key idea:** "zone 1" in your subscription may be a **different building** from someone else's zone 1.

Each datacenter belongs to a **physical** zone. Your subscription sees **logical** zone numbers (1,
2, 3), and Azure maps them to physical zones separately for each subscription when it's created. So
your zone 1 and another subscription's zone 1 might not be the same place.

Usually this doesn't matter. It matters when you place resources from two subscriptions in "the same
zone" for speed, or spread them across "different zones" for safety. `az account list-locations` can
show your subscription's mapping.

> **You might think:** "Spreading across zones costs extra for all the traffic between them."
>
> **Actually:** Microsoft's availability zone documentation states that Azure doesn't charge for
> data transfer between availability zones in the same region. What can cost more is running extra
> copies, or choosing a tier that supports zones.

## What zones don't protect against

> **Key idea:** zones survive a **zone** failure, not the loss of a **whole region**.

A disaster that takes out the whole region takes out every zone in it. For that, you need copies in
a second region, and a plan to switch to them (chapter 22).

Microsoft's guidance in short:

- Production workloads should use multiple zones, if their region has zones.
- Mission-critical workloads should consider both multiple zones and multiple regions.

For the café that means: experiments in `cafe-dev` don't need zones. For production, lesson 9.2
weighs zone-redundant storage and lesson 22.1 shows how much zones raise the app's availability.

## Common mistakes

- **Choosing a region without zones by accident.** Check the region list before you create the
  café's production resources.
- **Thinking one zonal VM is "highly available".** It is in one zone; it fails with that zone.
- **Assuming every tier supports zones.** Some cheaper tiers don't; check the service's guide.
- **Treating zones as disaster recovery.** They don't help if the whole region is down.

## Recap

- Availability zones are separate groups of datacenters in a region, with their own power, cooling
  and network; zone-enabled regions have at least three.
- Zonal resources sit in one zone you choose; zone-redundant ones are spread by Azure; nonzonal ones
  land in any zone.
- A zone-redundant app keeps serving when a zone fails; a single zonal one doesn't.
- Logical zone numbers differ between subscriptions.
- Data transfer between zones in a region is free; zones don't protect against a region outage.

**You now know how Azure keeps a region running when a building fails.** Next, chapter 4 shows how
everything you create is organized: management groups, subscriptions, resource groups and resources.
