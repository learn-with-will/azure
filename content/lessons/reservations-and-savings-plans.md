---
slug: reservations-and-savings-plans
title: "Reservations and savings plans"
topic: governance-and-cost
kind: concept
summary: "Commit for one or three years to pay less: reservations for one resource, savings plans for an hourly spend; which café services qualify."
goal: "Compare reservations and savings plans, decide which of the café's production resources qualify for a commitment, and avoid paying for capacity nobody uses."
requires: [azure-pricing, vm-costs, budgets-and-cost-alerts]
api: ["Azure Reservations", "Azure savings plans", "Azure Advisor"]
aliases: [azure-reservations-and-savings-plans]
tags: [costs, reservations, savings-plans, commitment]
related: [azure-pricing, vm-costs, budgets-and-cost-alerts, autoscaling]
---
## Why you need it

> **Key idea:** if something runs **all the time**, promising to keep using it buys a **lower price**.

Lesson 5.1 introduced pay-as-you-go: you pay for what you use, and can stop any time. That
flexibility has a price. The café's production web app and database now run 24 hours a day, every
day, and will for years. Paying the flexible rate for something that never stops is paying for
flexibility the café doesn't use.

Azure offers two ways to **commit** for one or three years in exchange for a discount: **Azure
Reservations** and **Azure savings plans**. Both are billing offers only; Microsoft states they
don't change how your resources run.

## Reservations

> **Key idea:** a **reservation** commits to a **specific** resource: a size, a region, a product.

With a **reservation**, you commit to a particular configuration for one or three years, such as
a VM size in one region, or a PostgreSQL server's compute. The discount then applies automatically
to running resources that match. Microsoft states reservations can reduce costs by up to 72% from
pay-as-you-go prices, depending on the product and term.

- **Payment** is up front or monthly; Microsoft states the total is the same either way.
- **Covers compute only** for most products: a VM reservation doesn't cover Windows licences,
  storage or networking.
- **Changes** are possible: you can exchange a reservation for another of the same type, or
  return one, within limits.

Products with reservations include VMs, App Service Premium v3 and Isolated v2 plans, Azure SQL
Database, **Azure Database for PostgreSQL**, Cosmos DB throughput, Blob storage capacity and Azure
Backup storage.

## Savings plans

> **Key idea:** a **savings plan** commits to an **hourly spend**, used across services and regions.

With a **savings plan**, you commit to a fixed amount of spend per hour for one or three years.
Each hour, the discount applies to eligible usage, starting with the usage that gets the biggest
discount, until the commitment is used up; anything beyond is billed at the normal rate. An hour's
unused commitment expires; it doesn't roll over.

There are two types:

| Savings plan | Covers, for example |
|---|---|
| For compute | VMs, App Service, Container Apps |
| For databases | Azure SQL, PostgreSQL, Cosmos DB |

Savings plans trade some of the discount for flexibility: change a VM's size or region, or move
from VMs to App Service, and the plan still applies.

## Which to choose

> **Key idea:** **stable** and unchanging: a reservation. **Changing** or spread out: a savings plan.

Microsoft's guidance:

| Workload | Choose |
|---|---|
| Steady, same size and region | Reservation |
| Changing sizes, regions or services | Savings plan |

When fully used, a reservation saves more. A savings plan suits usage that moves around.

Microsoft also suggests an order: **right-size first** (remove unused and oversized resources,
because discounts reduce rates, not waste), then fix existing commitments, then buy reservations
for the stable part, and finally a savings plan for a flexible baseline.

> **You might think:** "Commit to everything the café runs; it's all cheaper."
>
> **Actually:** a commitment is paid whether you use it or not. A reservation for a server you
> shrink next month, or a savings plan larger than your steady usage, costs more than it saves.

## For the café

> **Key idea:** commit only for what will **certainly** run, **unchanged**, for the whole term.

| Resource | Commitment? |
|---|---|
| Production PostgreSQL | Reservation, once its size is settled |
| Production web app | Savings plan, or reservation |
| Development resources | No: they stop at night |
| Nightly report function | No: Flex Consumption, tiny usage |
| Experiments | No |

The database qualifies for either a reservation or a database savings plan; the café's server
size is stable, so a reservation saves more. The web app runs on a Premium v3 plan, which has
reservations too, but the café expects to change its plan size as it grows, so a compute savings
plan, which follows the usage, is the safer commitment.

Before buying, the café checks the recommendations in **Azure Advisor** and on the purchase pages,
which are based on its actual usage. Commitments are bought under **Reservations** or **Savings
plans** in the portal, and need the right billing role.

## Common mistakes

- **Committing before right-sizing.** A discount on an oversized server is still waste.
- **Reserving development resources.** They don't run all the time.
- **Expecting a reservation to cover licences or storage.** Most cover compute only.
- **A savings plan bigger than steady usage.** Unused hours expire.
- **Committing to a service you're about to replace.** Plan migrations first.

## Recap

- Reservations and savings plans trade a one- or three-year commitment for a lower price; they
  don't change how resources run.
- A reservation targets a specific product, size and region; it saves most for stable workloads.
- A savings plan commits to an hourly spend across eligible compute or database services.
- Right-size first, then commit only for what runs all the time.
- For the café: a reservation for the production database, a compute savings plan for the web
  app, nothing for development.

**You now know how to lower the café's bill for what never stops.** Next, chapter 22 makes sure
it keeps running.
