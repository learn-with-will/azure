---
slug: cloud-adoption-framework
title: "The Cloud Adoption Framework"
topic: architecture
kind: concept
summary: "Guidance for the whole organization: the Azure foundation from strategy to management, adoption scenarios, landing zones, and the café's guardrails."
goal: "Describe the Cloud Adoption Framework's foundation and scenarios, explain platform and workload landing zones, and plan a growing Azure estate."
requires: [azure-well-architected-framework, azure-policy, resource-hierarchy]
api: ["Azure landing zone", "management groups", "Azure Policy"]
aliases: [cloud-adoption-framework-guidance]
tags: [architecture, cloud-adoption-framework, landing-zones, governance]
related: [azure-well-architected-framework, resource-hierarchy, azure-policy, names-and-tags]
---
## Why you need it

> **Key idea:** the Well-Architected Framework is about **one workload**; the Cloud Adoption Framework is about the **organization**.

The café started with one subscription and one app. Now it's opening a second shop, a franchise
partner wants its own ordering app, and the owner's nephew is experimenting with AI for the menu.
Who decides which regions are allowed, how things are named, who pays, and how a new team gets a
safe place to build?

Microsoft's **Cloud Adoption Framework (CAF)** is a decision-making framework that helps business
and technology leaders make better and faster decisions for Azure. Microsoft points teams looking at
**centralized controls across many workloads** to it, rather than to the Well-Architected
Framework.

## The foundation

> **Key idea:** six areas every organization needs, each answering one **key decision**.

| Area | Key decision |
|---|---|
| Strategy | How to navigate Azure adoption? |
| Planning | How to prepare for it? |
| Architecture (Ready) | How to design a landing zone? |
| Governance | How to govern usage of Azure? |
| Security | How to secure the estate? |
| Management | How to manage and grow? |

For the café, **strategy** is why it moved at all (lesson 1.1: the server that died at lunch);
**planning** is the order it moved things in; the rest are what this lesson and chapters 13, 20 and
21 cover.

> **You might think:** "The CAF is Strategy, Plan, Ready, Adopt, Govern and Manage."
>
> **Actually:** that's how older material, including many AZ-900 courses, lists it. Microsoft's
> current overview has the six foundation areas above, plus **adoption scenarios** built on top.

## Adoption scenarios

> **Key idea:** **scenarios** build on the foundation for a specific goal.

Microsoft's current list of scenarios includes **migration**, **modernization**, **cloud-native**,
**AI** and **agents**, **sovereignty**, a **unified data platform** and **Azure VMware Solution**.
The café's path through this course was a small migration (the API on a VM in chapter 6) followed by
modernization (App Service, managed databases, Functions). The menu AI experiment would follow the
AI scenario.

## Landing zones

> **Key idea:** a **landing zone** is a prepared environment where workloads **land** with the guardrails already in place.

Microsoft defines an **Azure landing zone** as a proven and flexible architecture for governing,
securing and scaling a multi-subscription Azure environment. It has two parts:

- **The platform landing zone:** the centralized foundation with governance, security and shared
  resources for every workload, such as the hub network, identity and central logging.
- **Workload landing zones:** the environments where workload teams deploy and operate their
  resources, inside the platform's guardrails.

Microsoft provides **accelerators**, infrastructure as code that deploys a landing zone following
its recommended practices, and says they're the fastest path for most organizations. You can also
build your own.

## How the café's pieces fit

> **Key idea:** management groups, policies, names and tags are the **guardrails** a landing zone is made of.

```flow
root: Tenant root group @neutral
mg: Management group | Corner Café @primary
plat: Platform | hub network, logs @blue
dev: cafe-dev subscription @green
prod: cafe-prod subscription @green
root -> mg
mg -> plat
mg -> dev
mg -> prod
```

- **Management groups** (lesson 4.1) hold the subscriptions, so a rule set once applies to all.
- **Azure Policy** (lesson 21.1) assigned at the management group enforces allowed regions and
  required tags for every subscription below it.
- **RBAC** (lesson 13.3) at the same level gives the platform team access everywhere and each
  workload team access to its own subscription.
- **Naming and tags** (lesson 4.4) follow one convention, so cost reports (lesson 5.2) and
  searches work across the estate.
- The **hub network** (lesson 12.2) and the **Log Analytics workspace** (lesson 17.2) are shared
  platform resources.

A franchise partner's app would get its own subscription under the same management group, and
start life with the café's policies, roles and network already in place.

## Common mistakes

- **Building a full enterprise landing zone for one app.** Start small; add guardrails as you grow.
- **One subscription for everything.** Separate environments and teams by subscription.
- **Assigning policies subscription by subscription.** Assign them at a management group.
- **Using an old CAF diagram.** Check Microsoft's current overview; it changed.

## Recap

- The Cloud Adoption Framework guides an organization's whole use of Azure.
- Its foundation: strategy, planning, architecture (Ready), governance, security, management;
  adoption scenarios such as migration, modernization and AI build on it.
- An Azure landing zone is a platform landing zone plus workload landing zones.
- Management groups, policies, RBAC, names and tags are the guardrails that make it work.

**You now know how a growing business organizes Azure.** Next, lessons 23.3 and 23.4 build the
café's whole production app.
