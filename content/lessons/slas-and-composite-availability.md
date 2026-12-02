---
slug: slas-and-composite-availability
title: "SLAs and composite availability"
topic: reliability
kind: concept
summary: "What an SLA promises and pays back, what it excludes, a rough composite figure for the café's chain of services, and how zones and a second region raise it."
goal: "Read an SLA's percentage, downtime definition, exclusions and service credits, estimate a composite availability, and explain why it's only an upper limit."
requires: [availability-zones, regions, project-ordering-app]
api: ["SLA", "SLO", "service credits"]
aliases: [azure-slas-and-composite-availability]
tags: [reliability, sla, availability, slo]
related: [availability-zones, autoscaling, backup-and-disaster-recovery, azure-well-architected-framework]
---
## Why you need it

> **Key idea:** an **SLA** is a provider's **financial promise** about uptime, not a guarantee that nothing fails.

The café's owner asks a simple question: "How often will the ordering app be down?" Each Azure
service publishes a number, such as 99.95%. It's tempting to read that as the answer. It isn't,
quite, and this lesson shows why.

A **service-level agreement (SLA)** is a provider's commitment to a level of service, with
compensation if it's not met. Microsoft publishes the SLAs for its online services, per service and
often per tier or configuration.

## What a percentage means

> **Key idea:** a percentage turns into an allowed amount of **downtime per month**.

SLAs usually measure uptime over a billing month. In a 30-day month (43,200 minutes):

| Uptime | Downtime allowed |
|---|---|
| 99.9% | About 43 minutes |
| 99.95% | About 22 minutes |
| 99.99% | About 4 minutes |

But Microsoft's guidance on reading SLAs stresses that the **definitions** matter as much as the
percentage:

- **What counts as downtime.** For example, all requests failing for a full minute. A slow service,
  or one that fails some requests, may not count.
- **Exclusions.** Planned maintenance, your own misconfiguration, exceeded quotas, and preview
  features are commonly excluded.
- **Configuration.** The same service can have a lower SLA for a single instance than for several,
  or for a lower tier than a higher one.

## What you get back

> **Key idea:** a breach earns **service credits**, a share of the fee, and only if you **claim** them.

If availability falls below the SLA, the customer receives **service credits**: a percentage of
that month's fee for the affected service. Microsoft points out that providers don't usually apply
them automatically: you must detect the outage, document it and claim within a deadline. A credit
covers part of a service's fee, not the café's lost orders.

> **You might think:** "A 99.99% SLA means the app will be down for at most four minutes a month."
>
> **Actually:** it means Microsoft pays a credit if the service, as the SLA defines it, is below
> that level. Your app can still fail because of your code, your configuration or another service.

So the café sets its own target, a **service-level objective (SLO)**, from what its customers
need, and designs for it. The SLAs are one input.

## A composite estimate

> **Key idea:** for a chain of services, **multiply** the SLAs: a rough **upper limit**, never more.

The ordering app needs the web app, the database and Key Vault all working. If each is up
independently, the chance that all three are up is the product of their availabilities. With
**example figures** (check the current SLAs for your own tiers):

```text
web app 99.95% × database 99.99% × Key Vault 99.99%
  = 0.9995 × 0.9999 × 0.9999 ≈ 0.9993, about 99.93%
```

99.93% is about 30 minutes of downtime a month: worse than any single service. Every extra
dependency in the chain lowers the total.

Microsoft is careful about this calculation: it gives an approximate **maximum**, but it assumes
services fail independently, which they rarely do, and ignores each SLA's own definitions. It
doesn't replace thinking through how the app fails.

## Raising availability

> **Key idea:** **redundancy** in parallel raises availability; **dependencies** in series lower it.

Two copies in parallel fail only if **both** fail. If the whole chain above runs in two regions,
with instant failover, the example becomes:

```text
1 − (1 − 0.9993)² ≈ 0.9999995
```

That's the theory; in practice, failover takes time, and the regions share some things, such as
your deployment pipeline. Still, the direction is right. The café's options, cheapest first:

- **More than one instance** of the web app, so one failing instance doesn't take the app down.
- **Availability zones** (lesson 3.2): zone-redundant configurations survive a datacenter failing.
- **A second region** for the whole app, with Front Door or Traffic Manager in front (lesson 12.1):
  the most resilient, and the most expensive and complex.

The café's owner settles on zone redundancy for production and a tested backup plan (lesson 22.4)
instead of a second region.

## Common mistakes

- **Reading an SLA as a promise that nothing fails.** It's a promise of credits.
- **Ignoring the downtime definition.** Partial failures may not count.
- **Quoting one service's SLA for the whole app.** Multiply across the chain.
- **Trusting the composite figure.** It's an upper limit that assumes independent failures.
- **Forgetting to claim credits.** They're rarely applied automatically.

## Recap

- An SLA commits to an uptime level, measured over a month, with service credits if it's missed.
- Definitions, exclusions and configuration matter as much as the percentage.
- Set your own SLO from what users need; SLAs are one input.
- Multiplying SLAs gives a rough upper limit for a chain of services; every dependency lowers it.
- Redundancy in parallel (instances, zones, regions) raises availability.

**You now know how to read the café's availability numbers.** Next, lesson 22.2 adds instances when
the lunch rush arrives.
