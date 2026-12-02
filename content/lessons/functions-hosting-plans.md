---
slug: functions-hosting-plans
title: "Functions hosting plans"
topic: azure-functions
kind: concept
summary: "Flex Consumption, Premium, Dedicated and Container Apps hosting for Functions, the Linux Consumption retirement, and cold starts with always-ready instances."
goal: "Compare the Azure Functions hosting options, explain cold starts and how always-ready instances reduce them, and know what the Consumption retirement means."
requires: [function-apps, app-service]
api: ["--flexconsumption-location", "--always-ready-instances", "--instance-memory"]
aliases: [functions-hosting-plans-and-cold-starts]
tags: [azure-functions, flex-consumption, premium-plan, cold-start, serverless]
related: [function-apps, azure-functions, app-service, azure-container-apps]
---
## Why you need it

> **Key idea:** the **plan** decides how a function app scales, what it costs, and how fast it wakes.

Lesson 8.2 created the café's function app with one option, `--flexconsumption-location`, and
didn't explain it. That option chose a **hosting plan**. The plan decides whether the app can scale
to zero, how far it can scale out, whether it can reach a private network, and how you're billed.
It also decides how long the first request waits after a quiet spell.

## The options

> **Key idea:** **Flex Consumption** is Microsoft's recommended serverless plan; the others trade cost for control.

Microsoft lists these ways to host function apps:

| Plan | In one line |
|---|---|
| Flex Consumption | Serverless, fast scale-out, Linux |
| Premium | Prewarmed instances, no cold starts |
| Dedicated | An App Service plan you already pay for |
| Container Apps | Functions in containers |
| Consumption (legacy) | The original serverless plan |

- **Flex Consumption** scales out to as many as 1,000 instances, scales to zero, supports virtual
  networks, and lets you pick the **instance memory**: 512, 2,048 (Microsoft's suggested default)
  or 4,096 MB. It runs on **Linux only**. Each function, or group of HTTP, blob or Durable functions,
  scales on its own (**per-function scaling**).
- **Premium** keeps instances warm all the time. Microsoft says every Premium plan always has at
  least one active, billed instance, and you pay for cores and memory rather than executions.
- **Dedicated** runs functions on an **App Service plan** (lesson 7.1) at normal App Service rates.
  Microsoft suggests it when you have App Service VMs with spare capacity, or need a custom image.
  Turn on **Always On**, or the runtime goes idle after a few minutes. Free and Shared plans don't
  run functions.
- **Container Apps** hosts function apps as containers alongside other container apps (chapter 15).

## The legacy Consumption plan

> **Key idea:** on **Linux**, the Consumption plan is **retiring on 30 September 2028**.

The original **Consumption** plan is now marked legacy. On Linux it's being retired: it gets no new
features or language versions, and it stops on **30 September 2028**. Microsoft's Node.js reference
notes that **Node.js 22 is the last version** on Linux Consumption; Node.js 24 needs Flex
Consumption. Apps running on Windows in a Consumption plan aren't affected for now.

That's why lesson 8.2 used Flex Consumption, and why older tutorials that create a Consumption app
with `--consumption-plan-location` are worth updating. Microsoft publishes a migration guide from
Consumption to Flex Consumption.

## Cold starts

> **Key idea:** when an app has **scaled to zero**, the next event waits for a **new instance** to start.

On a serverless plan, an app that's had nothing to do can have **zero instances**. You pay nothing
for compute then. When the next event arrives, Azure must create an instance and start your app on
it. Microsoft calls the delay on that first call a **cold start**; how long it is depends on the
app.

```sequence
@steps
actor c: Customer | asks for the menu @neutral
actor f: Function app | scaled to zero @amber
c -> f: GET /api/menu at 07:58
note f: Cold start | start an instance, load the app @red
= The first request waits while Azure prepares an instance.
f --> c: menu
c -> f: GET /api/menu at 07:59
= The instance is warm now, so this answer comes back quickly.
f --> c: menu
```

For the nightly report, a cold start doesn't matter: nobody is waiting at 22:00. For the menu
function, the first customer of the morning might notice.

## Always-ready instances

> **Key idea:** **always-ready** instances stay running, so the first request doesn't wait; you pay for them.

Flex Consumption lets you keep a number of **always-ready instances** for a function or group. The
platform sends executions to them first and adds **on-demand** instances beyond them as load grows.

```bash
# cafe-report (Bash): keep one instance ready for the HTTP functions
az functionapp scale config always-ready set --name $FUNCAPP --resource-group $RG \
  --settings http=1
```

Billing follows the two modes. **On-demand** instances are billed only while they execute
functions. **Always-ready** instances are billed for their memory all the time, as a baseline, plus
their executions. One always-ready instance makes the café's menu fast every morning, at a fixed
cost; zero keeps the cost at nothing when idle. Premium's always-ready and prewarmed instances solve
the same problem, at the cost of at least one instance always billed.

## Time limits

> **Key idea:** HTTP functions must answer within **230 seconds**, whatever the plan.

Each plan has a default execution timeout, which `functionTimeout` in `host.json` can change. The
legacy Consumption plan allows 5 minutes by default and 10 at most; Flex Consumption, Premium and
Dedicated default to 30 minutes with no enforced maximum. Separately, Microsoft notes that an
HTTP-triggered function has at most **230 seconds** to respond, because of the load balancer's idle
timeout. Long work belongs on a queue (lesson 8.1), not in the HTTP request.

## Common mistakes

- **Creating new apps on Linux Consumption.** It's retiring and stuck on Node.js 22; use Flex.
- **Expecting Windows on Flex Consumption.** It's Linux only.
- **Turning on always-ready "just in case".** It's billed all the time; use it where a cold start
  hurts.
- **Making a customer wait for long work in an HTTP function.** The 230-second limit applies.

## Recap

- Hosting options: Flex Consumption (recommended serverless), Premium, Dedicated, Container Apps,
  and the legacy Consumption plan.
- Linux Consumption retires on 30 September 2028 and stops at Node.js 22.
- Scaling to zero saves money but causes cold starts on the next event.
- Always-ready instances on Flex (or Premium's warm instances) remove cold starts for a fixed cost.
- HTTP functions must respond within 230 seconds.

**You've finished chapter 8.** The café now has an API on App Service and functions for its
background jobs. Next, chapter 9 looks at where the café's files live: Azure Storage.
