---
slug: vm-sizes-and-disks
title: "VM sizes and disks"
topic: virtual-machines
kind: concept
summary: "How to read a VM size name like Standard_D2s_v5, which family suits which job, how resizing works, and the five managed disk types and three disk roles."
goal: "Decode a VM size name, match the B, D, E and F families to workloads, resize a VM safely, and choose a disk type and role."
requires: [virtual-machines]
api: ["az vm resize", "az vm disk attach"]
aliases: [vm-sizing-and-series-selection, vm-managed-disks-and-storage-types]
tags: [virtual-machines, vm-sizes, managed-disks, resize, ssd]
related: [virtual-machines, vm-costs, storage-redundancy, availability-zones]
---
## Why you need it

> **Key idea:** a VM's **size** sets its CPU and memory; its **disks** set where data lives and how fast.

In lesson 6.2 you typed `--size Standard_B2ats_v2` and accepted a disk you never chose. Both decisions
affect speed and cost every hour the VM runs. Azure has hundreds of sizes, and their names look like
codes because they are codes. Once you can read one, the list becomes manageable.

## Reading a size name

> **Key idea:** a size name is **family**, **vCPUs**, **feature letters** and **version**, in that order.

Microsoft's naming convention, simplified to the parts you'll meet most:

```text
# The parts of Standard_D2s_v5
Standard   prefix you'll see on size names
D          family: general purpose
2          number of vCPUs (virtual processors)
s          feature: works with Premium SSD disks
v5         version of the series
```

The full pattern has optional parts too: a sub-family letter, a constrained-vCPU number, an
accelerator type, and memory capacity for the largest M-series sizes. Common **feature letters**,
written in lower case:

| Letter | Meaning |
|---|---|
| a | AMD processor |
| p | Arm processor |
| d | includes a local temporary disk |
| s | works with Premium SSD |
| l | less memory per vCPU |
| t | tiny memory per vCPU |
| m | more memory per vCPU |

Now the café's size, `Standard_B2ats_v2`: family B, 2 vCPUs, `t` for tiny memory (the smallest
memory per vCPU in its series), `a` for AMD, `s` for Premium SSD, version 2. With no `a` or `p` in a
name, the processor is Intel x86-64. And when a series has only one version, the version is often
left out: `Standard_B1s` is the first B-series.

## Families and what they're for

> **Key idea:** pick the family by the **ratio** of CPU to memory your app needs.

Microsoft groups sizes by type. The families you'll meet first:

| Family | Best for |
|---|---|
| B (burstable) | Mostly idle apps with peaks |
| D (general purpose) | Balanced web and app servers |
| F (compute optimized) | CPU-heavy work, batch jobs |
| E (memory optimized) | Databases, in-memory caches |

General purpose sizes have a balanced CPU-to-memory ratio and suit testing and development, small to
medium databases and low to medium traffic web servers. Compute optimized sizes have a **high**
CPU-to-memory ratio; memory optimized sizes have a high **memory**-to-CPU ratio. Other types cover
storage-heavy work (**L** family, large local disks), GPUs (**N** families) and very large memory
(**M** family).

**B-series** sizes are the only ones that use **CPU credits**: they save credits while quiet and
spend them to run faster for a while. Lesson 6.4 explains the catch. For the café's small API, a B
size is a sensible start.

> **You might think:** "Older tutorials use `Standard_B1s`, so it must still be the cheap default."
>
> **Actually:** Microsoft lists the first B-series as End of Life, retiring on 15 November 2028. Since
> July 2026, new subscriptions can't deploy it at all. Use a current series such as Basv2 or Bsv2.

## Changing size

> **Key idea:** resizing works, but it **restarts** the VM.

You can move a VM to a bigger or smaller size after creating it, whether it's running or
deallocated. Microsoft's guide warns that resizing a running VM always restarts it, so treat it as
a disruptive change and plan a quiet moment.

```bash
# cafe-vm (Bash): which sizes can this VM move to right now?
az vm list-vm-resize-options --resource-group rg-cafe-dev --name vm-cafe-dev --output table
az vm resize --resource-group rg-cafe-dev --name vm-cafe-dev --size Standard_B2als_v2
```

The first command lists sizes available on the hardware cluster the VM runs on. If the size you want
isn't there, deallocate the VM first (lesson 6.4); Azure can then start it on other hardware.
Deallocating releases dynamic IP addresses, but the OS and data disks aren't affected.

## Disk types

> **Key idea:** **managed disks** come in five types, from Ultra Disk down to Standard HDD.

A **managed disk** is a virtual disk that Azure looks after for you: you pick a type and a size, and
Azure handles placement and keeps **three copies**. Microsoft's comparison, by typical use:

| Disk type | Typical use |
|---|---|
| Ultra Disk | Top-tier databases, SAP HANA |
| Premium SSD v2 | Latency-sensitive production |
| Premium SSD | Production, low latency |
| Standard SSD | Web servers, dev and test |
| Standard HDD | Backups, rarely used data |

Two limits to remember: Ultra Disk and Premium SSD v2 **can't be OS disks**, only data disks. And
from 8 September 2028, Standard HDD can no longer be used for OS disks.

> **You might think:** "A disk in Azure is a file on one server; if that server fails, it's gone."
>
> **Actually:** a managed disk keeps three replicas. Locally redundant (LRS) disks are designed for
> at least eleven nines of durability per year; zone-redundant (ZRS) disks copy across availability
> zones (lesson 3.2).

## Disk roles

> **Key idea:** **OS disk** for the system, **data disks** for your data, **temporary disk** for scratch only.

Microsoft describes three roles:

- **OS disk.** Holds the operating system; every VM has one. `az vm create` made it in lesson 6.2.
- **Data disk.** A managed disk you attach for applications and data. The VM's size limits how many
  you can attach.
- **Temporary disk.** Most sizes have one, and it **isn't** a managed disk. On Linux it's usually
  at `/dev/disk/azure/resource`; on Windows it's drive D. Its data can be lost during maintenance,
  a redeploy, or when the VM is stopped. A normal restart keeps it.

To see the café VM's OS disk type, and to add a new 32 GiB Standard SSD data disk:

```bash
# cafe-vm (Bash)
az vm show --resource-group rg-cafe-dev --name vm-cafe-dev \
  --query storageProfile.osDisk.managedDisk.storageAccountType --output tsv
az vm disk attach --resource-group rg-cafe-dev --vm-name vm-cafe-dev \
  --name disk-cafe-data --new --size-gb 32 --sku StandardSSD_LRS
```

A new data disk is empty and unformatted; Linux needs it partitioned and mounted before use. The
café doesn't need one yet: its orders move to a managed database in chapter 10. When you create a VM,
`--storage-sku` sets the OS disk type and `--data-disk-sizes-gb` adds empty data disks.

## Common mistakes

- **Keeping data on the temporary disk.** It can vanish when the VM stops. Use a data disk.
- **Resizing in the middle of the day.** The VM restarts; schedule it.
- **Choosing by vCPUs alone.** Memory, disk support (`s`) and processor type matter too.
- **Paying for a big disk "just in case".** Disks are charged by size and type whether the VM runs
  or not. Start small; managed disks can be made bigger later.

## Recap

- Size names read family, vCPUs, feature letters, version: `Standard_D2s_v5` is general purpose,
  2 vCPUs, Premium SSD capable, version 5.
- B is burstable, D general purpose, F compute optimized, E memory optimized.
- Resizing restarts a running VM; deallocate first if the size isn't on the current hardware.
- Five managed disk types; Ultra Disk and Premium SSD v2 are data-only.
- OS disk, data disks and a temporary disk whose data can be lost.

**You now know what a VM's size and disks mean.** Next, lesson 6.4 shows what a VM costs while it
runs, while it's stopped, and how to stop paying.
