---
slug: vm-costs
title: "VM costs"
topic: virtual-machines
kind: concept
summary: "What a VM costs in each power state, why stopping isn't deallocating, auto-shutdown for nights, Spot VMs and eviction, and B-series CPU credits."
goal: "Tell stopped from deallocated, schedule auto-shutdown, decide when Spot VMs fit, and explain how B-series CPU credits limit performance."
requires: [virtual-machines, vm-sizes-and-disks, azure-pricing]
api: ["az vm deallocate", "az vm auto-shutdown", "az vm start"]
aliases: [vm-lifecycle-and-cost-deallocation, spot-vms-and-burstable-instances]
tags: [virtual-machines, costs, deallocate, auto-shutdown, spot, b-series]
related: [azure-pricing, budgets-and-cost-alerts, reservations-and-savings-plans, vm-sizes-and-disks]
---
## Why you need it

> **Key idea:** a VM's biggest meter is **time allocated**, and "off" doesn't always stop it.

Lesson 5.1 said a VM costs money for every hour it runs, and warned that a stopped VM might still
cost money. This lesson settles that question for the café's VM from lesson 6.2, then shows three
ways to pay less: switching it off at night, using spare capacity, and picking a burstable size.

## Power states and billing

> **Key idea:** **Stopped** still holds the hardware and is billed; **Deallocated** releases it.

Microsoft's "States and billing status" page lists each power state and whether compute is billed:

| Power state | Compute billed? |
|---|---|
| Starting | Yes |
| Running | Yes |
| Stopping | Yes |
| Stopped | Yes |
| Deallocating | No |
| Deallocated | No |

**Stopped**, also called Stopped (Allocated), means the operating system is off but the VM still
holds its place on a host. You get there by shutting down from inside the VM or with `az vm stop`.
**Deallocated** means the VM has released the hardware. The page adds a footnote that matters:
**disks and networking keep charging** in every state, because they still exist.

```flow
run: Running | compute billed @green
stop: Stopped | still billed @red
deal: Deallocated | compute not billed @amber
run -> stop: az vm stop
run -> deal: az vm deallocate
```

The CLI's own help says the same: `az vm stop` powers off the VM, which "will continue to be
billed", and suggests `az vm deallocate` instead.

```bash
# cafe-vm (Bash): end of the day
az vm deallocate --resource-group rg-cafe-dev --name vm-cafe-dev
az vm get-instance-view --resource-group rg-cafe-dev --name vm-cafe-dev \
  --query "instanceView.statuses[?starts_with(code, 'PowerState/')].displayStatus" --output tsv
az vm start --resource-group rg-cafe-dev --name vm-cafe-dev
```

The second command reads the power state. Microsoft's example of a power-state entry has the code
`PowerState/running` with the display text `VM running`; after deallocating, you'll see the
deallocated state instead.

> **You might think:** "I ran `sudo shutdown` on the VM, so it's off and free."
>
> **Actually:** shutting down from inside leaves the VM **Stopped (Allocated)**, which is billed.
> Only deallocating from Azure stops the compute charge.

Deallocating has one side effect: dynamic IP addresses are released, so a VM may come back with a
different one. Disks and their data aren't affected.

## Auto-shutdown

> **Key idea:** **auto-shutdown** turns a dev VM off at the same time **every day**.

Nobody remembers to deallocate every evening. **Auto-shutdown** sets a daily time to shut the VM
down, optionally with an email or webhook warning first. Microsoft presents it as a way to cut costs
in off hours.

```bash
# cafe-vm (Bash): shut down at 19:00 UTC every day
az vm auto-shutdown --resource-group rg-cafe-dev --name vm-cafe-dev --time 1900
```

The CLI's help gives the format: `hhmm` in **UTC**, so convert from the café's local time. The
portal's Auto-shutdown page lets you choose a time zone instead. There's no matching start time:
start the VM with `az vm start` when you need it. `--off` removes the schedule.

## Spot VMs

> **Key idea:** **Spot** VMs use spare capacity cheaply, and Azure can **evict** them at any time.

A **Spot VM** runs on capacity Azure isn't using, at a variable and usually much lower price.
Microsoft's terms are blunt:

- Azure **evicts** a Spot VM whenever it needs the capacity back, or when the price rises above a
  maximum you set. You get up to 30 seconds' notice, best effort, through Scheduled Events.
- Spot VMs have **no SLA** and no high-availability guarantee.
- The **eviction policy** is **Deallocate** (the default) or **Delete**. Deallocated Spot VMs keep
  their disks, which are still charged; Delete removes the VM and its disks.
- A maximum price of `-1` means the VM won't be evicted for price reasons, only for capacity.
- B-series sizes **can't** run as Spot.
- Not every subscription type can use Spot. Microsoft's list of supported offers includes
  pay-as-you-go and Enterprise Agreement; the free account isn't on it.

```bash
# batch job VM (Bash): Spot, deleted on eviction
az vm create --resource-group rg-cafe-dev --name vm-cafe-batch \
  --image Ubuntu2404 --size Standard_D2as_v5 --generate-ssh-keys \
  --priority Spot --eviction-policy Delete --max-price -1
```

Spot suits work that can stop and start again: batch jobs, test environments, large computations. It
doesn't suit the café's till, which must answer every customer. `--max-price` is marked as preview
in the CLI.

## B-series credits

> **Key idea:** B-series VMs **save credits** while quiet and **spend** them to burst; then they slow down.

Lesson 6.3 put the café on a **B-series** size. Microsoft calls these the only sizes that use CPU
credits:

- Each size has a **base CPU performance** it can always use.
- Running **below** the base earns credits, up to a **maximum** the VM can bank. A new VM starts
  with some **initial credits**.
- Running **above** the base spends credits.
- With **no credits left**, the VM is held at its base performance until it earns more.

That fits the café's API: quiet most of the day, busy at breakfast. A VM that's busy all day will
run out of credits and feel slow; that's the sign to move to a D-series size (lesson 6.3). Azure
Monitor shows the metrics **CPU Credits Remaining** and **CPU Credits Consumed**:

```bash
# cafe-vm (Bash): credits over the last hour
id=$(az vm show --resource-group rg-cafe-dev --name vm-cafe-dev --query id --output tsv)
az monitor metrics list --resource "$id" --metrics "CPU Credits Remaining" --output table
```

Chapter 17 covers metrics properly.

## Paying less for steady use

> **Key idea:** a VM that runs **all year** is cheaper with a **commitment**.

Auto-shutdown suits development; production runs around the clock. For that, **reservations** and
the **savings plan for compute** trade a one- or three-year commitment for a lower price. Lesson
21.3 compares them. And the free account covers a limited number of hours a month of a few small
B-series sizes, which is enough for this chapter's VM.

## Common mistakes

- **Shutting down from inside the VM.** It stays allocated and billed. Deallocate.
- **Forgetting the disks.** A deallocated VM still pays for its disks and public IP.
- **Using Spot for anything that must stay up.** Eviction can come at any time.
- **Reading auto-shutdown times as local time.** The CLI uses UTC.
- **Blaming the app when a B-series VM slows.** Check CPU Credits Remaining first.

## Recap

- Stopped (Allocated) is billed; Deallocated isn't billed for compute; disks and networking always are.
- `az vm deallocate` stops compute charges; `az vm start` brings the VM back.
- Auto-shutdown runs daily at a UTC time from the CLI; it doesn't restart the VM.
- Spot VMs are cheap and evictable, with no SLA; eviction deallocates or deletes.
- B-series sizes burst on credits and drop to base performance when credits run out.

**You've finished chapter 6.** The café's API runs on a VM, and you know what that VM costs. Next,
chapter 7 moves the API to App Service, where Azure looks after the server.
