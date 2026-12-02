---
slug: autoscaling
title: "Autoscaling"
topic: reliability
kind: task
summary: "Scale up or out; autoscale rules for the café's lunch rush, with scale-in, cool-down and a schedule; automatic scaling as the rule-free option."
goal: "Tell scaling up from out, create an autoscale setting with CPU rules and a lunch profile, and explain cool-down, flapping and automatic scaling."
requires: [app-service, slas-and-composite-availability, azure-cli]
api: ["az monitor autoscale create", "az monitor autoscale rule create", "az appservice plan update"]
aliases: [vertical-vs-horizontal-autoscale-rules, app-service-scaling-up-and-out]
tags: [reliability, autoscale, app-service, scaling, performance]
related: [app-service, virtual-machine-scale-sets, slas-and-composite-availability, alerts]
---
## Why you need it

> **Key idea:** demand changes during the day; **autoscaling** changes capacity to match.

At 11:30 on weekdays, the café's ordering app goes from a trickle to a flood: office workers order
lunch for pickup. By 14:00 it's quiet again. Sized for the rush, the production plan wastes money
all evening; sized for the evening, it struggles at noon.

There are two ways to add capacity, and Azure can do one of them automatically.

## Scale up and scale out

> **Key idea:** **scale up** = a **bigger** machine; **scale out** = **more** machines.

| | Scale up | Scale out |
|---|---|---|
| Also called | Vertical | Horizontal |
| Changes | Instance size | Instance count |
| Limit | Largest size | Plan's maximum |
| Automatic | No | With autoscale |

On App Service, scaling up is changing the plan's tier:

```bash
# Cloud Shell
az appservice plan update --name asp-cafe-prod --resource-group rg-cafe-prod --sku P2v3
```

Scaling out adds instances of the plan, each running the app. Microsoft lists the maximums: Basic up
to 3 instances, Standard up to 10, Premium up to 30. Scaling out also improves availability: two
instances survive one failing, which a single bigger instance doesn't.

## Three ways to scale out

> **Key idea:** **manual**, **autoscale** with rules, or **automatic scaling** based on HTTP traffic.

| Option | Tiers |
|---|---|
| Manual | Basic and up |
| Autoscale (rules, schedules) | Standard and up |
| Automatic scaling | Premium v2 to v4 |

**Autoscale** is Azure Monitor's rule engine: you decide the metrics, thresholds and schedules.
**Automatic scaling** is App Service's own: the platform adds instances as HTTP traffic grows,
keeps **prewarmed** instances ready, and you set only a maximum burst (up to 30 on Premium). The
café uses autoscale here because it wants a schedule for the lunch rush.

## Try it

You need the café's production plan `asp-cafe-prod`, on a Standard or Premium tier, in
`rg-cafe-prod`.

**Step 1. The autoscale setting.** Between 2 and 6 instances, starting at 2:

```bash
# Cloud Shell
RG=rg-cafe-prod
PLAN=$(az appservice plan show --name asp-cafe-prod --resource-group $RG --query id --output tsv)
az monitor autoscale create --resource-group $RG --name autoscale-cafe \
  --resource $PLAN --min-count 2 --max-count 6 --count 2
```

**Step 2. Rules out and in.** `CpuPercentage` is the plan's average CPU across instances:

```bash
# Cloud Shell
az monitor autoscale rule create --resource-group $RG --autoscale-name autoscale-cafe \
  --condition "CpuPercentage > 70 avg 10m" --scale out 1
az monitor autoscale rule create --resource-group $RG --autoscale-name autoscale-cafe \
  --condition "CpuPercentage < 30 avg 10m" --scale in 1
```

**Step 3. A weekday lunch profile.** Start at 4 instances before the rush, keeping the same rules:

```bash
# Cloud Shell
az monitor autoscale profile create --resource-group $RG \
  --autoscale-name autoscale-cafe --name lunch --copy-rules default \
  --recurrence week Mon Tue Wed Thu Fri --start 11:15 --end 14:00 \
  --timezone "W. Europe Standard Time" --min-count 4 --count 4 --max-count 8
```

`az monitor autoscale profile list-timezones` lists valid time zone names.

## Rules that behave

> **Key idea:** **cool-down**, matching scale-in rules and a **gap** between limits keep autoscale steady.

- **Cool-down.** After a scale action, autoscale waits before the next; the CLI's default
  `--cooldown` is 5 minutes. New instances need time to start and take load.
- **Always a scale-in rule.** Microsoft's logic: scale **out** if **any** rule matches, scale
  **in** only if **all** scale-in rules match. Without a scale-in rule, the count never drops.
- **Same metric both ways.** Out on CPU and in on memory can both be true at once. Microsoft calls
  the resulting loop **flapping**; autoscale detects it and may skip or adjust the action.
- **A gap between minimum and maximum.** With minimum 2 and maximum 2, nothing ever happens.
- **A gap between thresholds.** Out above 70%, in below 30%: removing an instance raises the others'
  CPU, which mustn't push them straight back over 70%.

> **You might think:** "Autoscale will also move the app to a bigger tier when it's busy."
>
> **Actually:** Microsoft states that autoscale doesn't support vertical scaling. It only changes
> the number of instances; changing the tier is up to you.

## Common mistakes

- **A plan below Standard.** Autoscale needs Standard or higher; Basic is manual only.
- **Minimum of 1 in production.** One instance means no redundancy; start at 2.
- **No scale-in rule.** Capacity grows after every rush and never shrinks.
- **Thresholds too close.** Scale-in triggers scale-out again: flapping.
- **Scaling on the wrong signal.** If the database is the bottleneck, more web instances won't help.

## Recap

- Scaling up changes the instance size; scaling out changes the number of instances.
- App Service offers manual scaling, autoscale (Standard and up) and automatic scaling (Premium v2
  to v4).
- Autoscale uses rules on metrics such as `CpuPercentage`, schedules, and minimum and maximum counts.
- It scales out if any rule matches and in only if all scale-in rules match; cool-down defaults to
  5 minutes in the CLI.
- Keep a gap between limits and thresholds to avoid flapping.

**You now know how the café's app grows for the lunch rush.** Next, lesson 22.3 does the same for
groups of virtual machines.
