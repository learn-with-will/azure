---
slug: azure-pricing
title: "Azure pricing"
topic: costs
kind: concept
summary: "What decides an Azure bill: resource type and size, time running, region, data leaving Azure and discounts, and how to estimate with the Pricing calculator."
goal: "List the factors that affect Azure costs, explain why outbound data and leftover resources cost money, and estimate costs with the Pricing calculator."
requires: [resource-groups, names-and-tags]
aliases: [cloud-cost-estimation-and-pricing-calculator]
tags: [pricing, costs, pricing-calculator, bandwidth, reservations]
related: [budgets-and-cost-alerts, cloud-computing, reservations-and-savings-plans, regions]
---
## Why you need it

> **Key idea:** the cloud has no price tag, only a **meter**; you need to know what makes it run faster.

Lesson 1.1 promised that the café pays only for what it uses. That's true, and it's also the trap:
nobody sends a quote first. A virtual machine left running, a bigger tier picked by accident, or a
disk that outlived its machine all show up weeks later on the bill.

This lesson names the things that decide what Azure costs, then shows how to estimate a design
before you build it. It gives no prices: they change, they differ by region and currency, and the
Pricing calculator always has the current ones.

## What decides the bill

> **Key idea:** **what** you create, **how big**, **where**, for **how long**, and how much data **leaves**.

Microsoft lists these factors:

- **Resource type and settings.** Each service has its own meters. A storage account is priced by
  the data stored, how quickly you need it, how many copies are kept and the operations you run; a
  virtual machine by its size, operating system licence, disks and network.
- **Consumption.** You pay for what you use during a billing period. Use more, pay more.
- **Region.** The same resource can cost a different amount in another region, because power,
  labour, taxes and fees differ (lesson 3.1).
- **Network traffic.** Data moving out of Azure is charged; some data coming in is free.
- **Subscription type.** Some offers include free allowances, like the free account (lesson 2.2).
- **Azure Marketplace.** Third-party products can add the vendor's own charges on top.
- **Maintenance.** Resources you forget about keep costing money.

## How meters count

> **Key idea:** most services charge **per hour running** or **per amount stored or moved**.

Pricing pages describe every meter in units. The common shapes:

| Shape | Typical examples |
|---|---|
| Time running | Virtual machines, App Service plans, database servers |
| Amount stored | Disks, blob data, backups |
| Operations | Storage reads and writes, function runs |
| Data moved | Data leaving Azure |

Two consequences for the café. A virtual machine or an App Service plan costs money for every hour
it **exists in a running state**, busy or idle. And a storage account costs very little to keep
small, but charges grow with every gigabyte and every million operations.

## Data leaving Azure

> **Key idea:** data **into** Azure is often free; data **out** of Azure is charged.

Microsoft's AZ-900 training explains bandwidth this way:

- Some **inbound** transfers, data going into Azure datacenters, are free.
- **Outbound** transfers, data leaving Azure, are charged, priced by **billing zone**: a group of
  regions used only for data-transfer pricing. It's not the same thing as an availability zone.
- Moving data within one geography, such as within Europe, costs less than moving it between
  continents.

For the café, uploads of menu photos cost little to send in, but every visitor who downloads a large
photo adds outbound traffic. Keeping images small helps.

## Leftovers

> **Key idea:** deleting a VM doesn't delete **everything it came with**.

Microsoft's example: when you create a virtual machine, Azure also creates other resources such as
disks and network parts. Delete the VM on its own and some of them can stay behind, still costing
money. Two habits avoid this:

- Put everything for one purpose in **one resource group**, and delete the group (lesson 4.2).
- **Tag** everything (lesson 4.4), so cost reports show who owns what.

> **You might think:** "A stopped virtual machine costs nothing."
>
> **Actually:** it depends on how it's stopped, and its disks are charged either way. Lesson 6.4
> shows the difference between stopping a VM from inside and **deallocating** it in Azure.

## Paying less for steady use

> **Key idea:** **commit** for one or three years, or accept **interruptions**, and the price drops.

Pay-as-you-go is the most flexible way to pay, and the most expensive for things that run all the
time. Azure has three main discounts, covered in chapter 21:

- **Reservations**: commit to a specific resource, such as a VM size in a region, for one or three
  years.
- **Azure savings plan for compute**: commit to a steady amount of spend per hour on compute for one
  or three years, across services.
- **Spot virtual machines**: use spare capacity cheaply, but Azure can remove them when it needs the
  capacity back. Good for batch jobs that can restart; bad for the café's till.

## The Pricing calculator

> **Key idea:** the **Pricing calculator** estimates a design **before** you build it.

Microsoft's Pricing calculator is a website where you add services, choose their region, tier and
size, and see a monthly estimate. Nothing is created and nothing is charged; it's for planning
only. Microsoft's own example is a new web app: an App Service plan, a managed database and some
storage, compared across regions, tiers and redundancy options.

For the café's Track 2 design, the estimate would include:

1. An **App Service plan** for the API (chapter 7).
2. An **Azure Database for PostgreSQL** flexible server for orders (chapter 10).
3. A **storage account** for the menu page and photos (chapter 9).
4. **Outbound data** for visitors, as a guess at the monthly amount.

Change one thing at a time, such as the region or the database tier, to see which choices matter
most. Then use the estimate as the starting point for a budget (lesson 5.2).

Microsoft's AZ-900 training notes that the **Total Cost of Ownership (TCO) calculator**, which
compared on-premises costs with Azure, has been retired. If an older article sends you there, use
the Pricing calculator.

## Common mistakes

- **Estimating only the main resource.** Include disks, backups, IP addresses and outbound data.
- **Leaving development resources running overnight and at weekends.** Time running is the biggest
  meter for most of them.
- **Picking a tier by default.** Some commands default to paid or premium tiers; lesson 7.2 shows one.
- **Copying a price from an old article.** Prices change; check the calculator or the pricing page.

## Recap

- Costs depend on resource type and settings, consumption, region, network traffic, subscription
  type, Marketplace products and forgotten resources.
- Meters count time running, amount stored, operations and data moved.
- Inbound data is often free; outbound data is charged by billing zone.
- Reservations, savings plans and Spot VMs lower the price of steady or interruptible work.
- The Pricing calculator estimates a design without creating anything; the TCO calculator is
  retired.

**You now know what drives the café's bill.** Next, lesson 5.2 sets up a budget that warns the owner
before the bill surprises them.
