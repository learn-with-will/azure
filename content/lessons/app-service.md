---
slug: app-service
title: "App Service"
topic: app-service
kind: concept
summary: "App Service runs web apps and APIs for you. The App Service plan is the part you pay for: its tier, size, operating system and number of instances."
goal: "Explain what App Service manages, how apps relate to an App Service plan, what the tiers offer, and how to check supported Node.js versions."
requires: [compute-options, vm-costs]
api: ["az appservice plan create", "az webapp list-runtimes"]
aliases: [app-service-architecture-and-plans]
tags: [app-service, paas, app-service-plan, pricing-tiers, nodejs]
related: [web-apps, deployment-slots, compute-options, autoscaling]
---
## Why you need it

> **Key idea:** App Service runs your code **without** a server for you to look after.

Chapter 6 put the café's API on a virtual machine. It worked, and it came with a to-do list: patch
Ubuntu, keep Node.js current, write a systemd service, open a port, watch the disk. None of that is
the café's actual business.

**Azure App Service** is Microsoft's platform for web apps, mobile back ends and REST APIs, in
Microsoft's words "without worrying about managing the underlying infrastructure". It's a PaaS
service (lesson 1.2): you hand over the code, and Azure runs the machines, the operating system and
the language runtime.

## What App Service runs

> **Key idea:** **code** in a supported language, or a **container** you build.

App Service runs these languages on Windows and Linux: .NET, Java (Java SE, Tomcat and JBoss),
Node.js, Python and PHP. If your app is in a container, it runs that too.

Compared with the VM from chapter 6, here's what moves off the café's list:

| On the VM, you… | On App Service… |
|---|---|
| Patch the operating system | Azure does it |
| Install and update Node.js | You pick a version |
| Write a service to restart the app | The platform restarts it |
| Open port 80 in a security group | HTTPS works out of the box |
| Set up a certificate for HTTPS | Built in for the default address |

What stays with you: your code, its settings, and choosing a plan that's big enough.

## The App Service plan

> **Key idea:** a **plan** is the set of machines; **apps** run on it; you pay for the **plan**.

Every app in App Service runs in an **App Service plan**. Microsoft defines a plan as a set of
compute resources in one region. Each plan sets:

- the **operating system**: Windows or Linux;
- the **region**;
- the **number** of VM instances;
- the **size** of those instances;
- the **pricing tier**.

```flow
plan: App Service plan | asp-cafe, Linux @primary
api: Web app | app-cafe-api @green
admin: Web app | app-cafe-admin @green
plan -> api
plan -> admin
```

All the apps in a plan share its instances. Scale the plan to three instances and every app in it
runs on all three. That makes one plan for several small apps cheaper, and it means a busy app can
slow its neighbours. Microsoft's advice: move an app to its own plan when it's resource-hungry, needs
to scale on its own, or needs a different region.

> **You might think:** "I'll pay per app, so ten small apps cost ten times more."
>
> **Actually:** in the dedicated tiers, you pay for each **VM instance** in the plan, however many
> apps run on it. The Free tier costs nothing, and the Shared tier charges each app for its CPU quota.

## Pricing tiers

> **Key idea:** the **tier** decides the features you get, from Free to Isolated.

Microsoft groups the tiers into three categories:

| Category | Tiers |
|---|---|
| Shared compute | Free, Shared |
| Dedicated compute | Basic, Standard, Premium (v2, v3, v4) |
| Isolated | IsolatedV2 |

- **Free and Shared** run your app on the same VMs as other customers' apps, with a quota of CPU
  minutes, and they can't scale out. Fine for learning; not for the café's real customers.
- **Basic, Standard and Premium** run on VMs dedicated to your plan. Higher tiers add features, such
  as **deployment slots** (Standard and up, lesson 7.3) and autoscale (lesson 22.2).
- **IsolatedV2** runs inside an App Service Environment, on dedicated VMs in a dedicated virtual
  network.

The CLI names a tier and size together as a **SKU**: `F1` is Free, `B1` is Basic Small, `S1` is
Standard Small, `P0V3` is Premium V3 Extra Small. You can change tier at any time with
`az appservice plan update --sku`, as long as the new tier supports the features you use.

Features themselves, such as custom domains, certificates and slots, cost nothing extra. Microsoft
lists the exceptions: buying an App Service domain or certificate, and IP-based TLS connections.

## Linux or Windows

> **Key idea:** pick the OS **for the plan**; for Node.js, Linux is the usual choice.

A plan is either Linux or Windows, and every app in it shares that choice. Both run Node.js, but
they work differently: on Windows, Node.js apps run behind IIS through a module called iisnode; on
Linux, each app runs in a Node.js container that App Service provides. This course uses Linux.

## Supported Node.js versions

> **Key idea:** App Service supports **specific** Node.js versions, and the list changes.

You pick a runtime version when you create the app. To see today's list:

```bash
# Cloud Shell: Node.js versions App Service on Linux supports today
az webapp list-runtimes --os linux --output tsv | grep NODE
```

Each line is a runtime string like `NODE:26`, the form `az webapp create --runtime` takes. Microsoft
also recommends stating the version in `package.json`, which the café's API does with `"engines"`.

When a runtime goes out of support, Microsoft removes it from the portal's create pages. Apps on it
keep running, and the subscription owner gets an email before a runtime is fully removed from the
platform. That's your cue to upgrade.

## Common mistakes

- **Assuming apps are billed separately.** In dedicated tiers you pay for the plan's instances.
- **Running production on Free.** It shares VMs, has a CPU quota and can't scale out.
- **Mixing a busy app with quiet ones in one plan.** They compete for the same instances.
- **Leaving out `--sku`.** The CLI's default tier is a paid Premium one; lesson 7.2 sets `F1`.
- **Ignoring runtime retirement emails.** An outdated runtime can be removed from the platform.

## Recap

- App Service runs web apps and APIs as PaaS; Azure manages machines, OS and runtime.
- Every app runs in an App Service plan; the plan sets OS, region, instance count, size and tier.
- You pay for the plan: per instance in dedicated tiers, nothing on Free.
- Tiers: Free and Shared (shared VMs), Basic to Premium (dedicated), IsolatedV2 (dedicated network).
- `az webapp list-runtimes --os linux` lists supported Node.js versions.

**You now know what App Service is and what you pay for.** Next, lesson 7.2 creates a Free plan and
deploys the café's API to it.
