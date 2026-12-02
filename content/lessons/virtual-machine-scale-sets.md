---
slug: virtual-machine-scale-sets
title: "Virtual machine scale sets"
topic: reliability
kind: concept
summary: "Many identical VMs managed as one: Flexible and Uniform modes, zones, rolling upgrades, availability sets, and when the café would need them."
goal: "Explain scale sets and their orchestration modes, zone spreading, upgrade policies and availability sets, and choose between a scale set and App Service."
requires: [virtual-machines, autoscaling, availability-zones]
api: ["az vmss create", "--orchestration-mode", "--upgrade-policy-mode"]
aliases: []
tags: [reliability, vmss, virtual-machines, availability-sets, autoscale]
related: [virtual-machines, autoscaling, availability-zones, load-balancing]
---
## Why you need it

> **Key idea:** a **scale set** treats many VMs as **one** resource: same image, same settings, scaled together.

Lesson 6.2 put the café's API on one VM, and chapter 7 explained why the café then moved to App
Service: one VM is one point of failure, and it can't grow with demand. But some software must run
on VMs, such as a supplier's till integration that needs its own Linux service. If that ever needed
several machines, managing each by hand would be the same mistake many times.

**Azure Virtual Machine Scale Sets** create and manage a group of load-balanced VMs. Microsoft lists
the benefits: many VMs managed easily, high availability by spreading them across availability
zones or fault domains, and automatic scaling as demand changes.

## Flexible and Uniform

> **Key idea:** **Flexible** orchestration is the recommended mode; the choice is **permanent**.

A scale set has an **orchestration mode**, chosen when it's created and never changed afterwards:

| Mode | VMs are |
|---|---|
| Flexible (recommended) | Standard VMs, managed with normal VM commands |
| Uniform | Identical instances of one model |

Microsoft recommends **Flexible** orchestration, and it's the Azure CLI's default. Its VMs are
ordinary Azure VMs: you can tag them, give them roles, back them up and mix sizes, including Spot
and regular VMs. **Uniform** instances are managed through scale-set-specific commands and don't
support some standard VM features, such as Azure Backup.

A Flexible scale set across three zones, sketched with the café's VM settings from lesson 6.2:

```bash
# cafe-vm (Bash)
az vmss create --resource-group rg-cafe-prod --name vmss-cafe-till \
  --orchestration-mode Flexible --image Ubuntu2404 --vm-sku Standard_B2ats_v2 \
  --instance-count 2 --zones 1 2 3 --custom-data cloud-init.yaml \
  --admin-username azureuser --generate-ssh-keys
```

`--instance-count` defaults to 2. Autoscale rules work just as in lesson 22.2, with VM metrics such
as `Percentage CPU`.

## Spreading the risk

> **Key idea:** VMs spread across **zones** or **fault domains** don't all fail together.

- **Across zones.** With `--zones 1 2 3`, instances are spread over three datacenters in the region
  (lesson 3.2). A whole zone can fail and the others keep running.
- **Across fault domains.** Within one datacenter, a **fault domain** is a group of hardware sharing
  a power source and network switch. Flexible scale sets spread instances across fault domains by
  default.

## Rolling upgrades

> **Key idea:** the **upgrade policy** decides how a change to the model reaches **running** VMs.

When you change the scale set's model, such as a new image, the **upgrade policy** decides what
happens to existing instances:

| Policy | Behaviour |
|---|---|
| Manual (CLI default) | Nothing until you upgrade them |
| Automatic | All at once, no order guaranteed |
| Rolling | In batches, keeping some running |

Microsoft calls **Rolling** the safest way to upgrade production. With Flexible orchestration, it
also needs the **Application Health extension**, so the scale set knows when an upgraded instance
is healthy before moving to the next batch.

## Availability sets

> **Key idea:** **availability sets** are the older way to spread VMs: across **fault** and **update** domains in one datacenter.

Before scale sets and zones, VMs were protected with an **availability set**: a logical group whose
VMs Azure places on different hardware. Each availability set has up to **3 fault domains** and
**20 update domains**, fixed when it's created.

- A **fault domain** shares power and a network switch; VMs in different ones don't fail together.
- An **update domain** is a group restarted together during planned maintenance. Microsoft states
  only one update domain is restarted at a time, with 30 minutes to recover before the next.

Availability sets keep VMs physically close, so latency between them is low, and they're useful in
regions without zones. But Microsoft notes they don't offer the resiliency of availability zones,
because a datacenter-wide problem can affect every fault domain. Its recommendation for new
designs is a Flexible scale set.

> **You might think:** "An availability set protects my VMs if a datacenter goes down."
>
> **Actually:** an availability set lives in one datacenter. Surviving a datacenter failure needs
> VMs in different **availability zones**.

## Scale set or App Service?

> **Key idea:** use a scale set when you **need** VMs; otherwise a managed platform does more for you.

| Need | Choice |
|---|---|
| A web app or API in a supported runtime | App Service |
| Your own OS-level software, many copies | Scale set |
| One VM, nothing more | A VM, with backups |

With a scale set, the OS, patches and image are still yours. The café's API stays on App Service; a
scale set would only appear if the till integration needed several VMs.

## Common mistakes

- **Choosing Uniform for a new scale set.** Flexible is recommended, and the mode can't change.
- **Automatic upgrades in production.** All instances may go down at once; use Rolling.
- **Rolling upgrades without a health signal.** Flexible needs the Application Health extension.
- **Treating an availability set as zone protection.** It's one datacenter.
- **A scale set for a plain web app.** App Service manages the OS for you.

## Recap

- A scale set manages a group of load-balanced VMs as one resource, with autoscale.
- Flexible orchestration is recommended and the CLI default; the mode is fixed at creation.
- Spread instances across zones, or across fault domains, so they don't fail together.
- Upgrade policies are Manual (CLI default), Automatic and Rolling; Rolling suits production.
- Availability sets spread VMs across up to 3 fault domains and 20 update domains in one datacenter;
  zones give more resiliency.

**You now know how Azure runs many VMs as one.** Next, lesson 22.4 plans for the day something is
lost anyway.
