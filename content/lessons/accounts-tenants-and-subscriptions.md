---
slug: accounts-tenants-and-subscriptions
title: "Accounts, tenants and subscriptions"
topic: azure
kind: concept
summary: "Your sign-in, the Microsoft Entra tenant that holds it, the subscription that Azure bills and secures, and what the free account gives you and when it ends."
goal: "Relate an account, a tenant and a subscription, give two reasons for a second subscription, and say what happens when the free credit runs out."
requires: [microsoft-azure]
aliases: [azure-subscriptions-and-accounts]
tags: [account, tenant, subscription, free-account, spending-limit]
related: [microsoft-azure, azure-portal-and-cloud-shell, resource-hierarchy, budgets-and-cost-alerts]
---
## Why you need it

> **Key idea:** before you can create anything, Azure needs to know **who** you are and **who pays**.

The café's owner opens the Azure website to sign up and meets three words at once: account, tenant,
subscription. They sound like the same thing. They aren't, and mixing them up causes real trouble
later: creating the café's database in the wrong subscription, or wondering why a colleague can sign
in but sees nothing.

This lesson takes them one at a time, then looks at the free account the café will start with.

## Account

> **Key idea:** an account is **you**: the identity you sign in with.

An **account** is a user identity, such as `owner@cornercafe.example`, with a password and a second
sign-in check (lesson 2.3). Azure stores it in Microsoft Entra ID (lesson 2.1), or in a directory
that Entra ID trusts.

To sign up for Azure you can use a Microsoft account or a GitHub account. Each person who works in
Azure should have their own account. Sharing one sign-in makes it impossible to tell who changed
what.

## Tenant

> **Key idea:** a tenant is the **directory** that holds an organization's accounts.

> **Tenant:** a dedicated instance of Microsoft Entra ID that holds one organization's user
> accounts and groups. The portal also calls it a **directory**.

Every new tenant gets an initial domain name such as `cornercafe.onmicrosoft.com`; the café can
add its own domain later. If an organization already uses Microsoft 365, it already has a tenant,
and that tenant can be used for Azure too.

One person can belong to more than one tenant, for example their own café's and a supplier's that
invited them. The portal's account menu has an option to switch directories for exactly this.

## Subscription

> **Key idea:** a subscription is what Azure **bills** and where access rules are set.

> **Subscription:** an agreement that gives access to Azure services. Every resource you create
> belongs to one subscription, and its costs go on that subscription's bill.

Microsoft describes a subscription as "a unit of management, billing, and scale". It is two
boundaries at once:

- **Billing boundary.** Each subscription gets its own billing reports and invoices.
- **Access control boundary.** Access and policies can be set for the whole subscription. Someone
  who has access to one subscription doesn't automatically have access to another.

A subscription is linked to an account in Entra ID, and a tenant can hold many subscriptions. Here
is how the three fit together for the café:

```text
Tenant: cornercafe.onmicrosoft.com
├── Accounts: owner, manager
├── Subscription: cafe-dev   ← experiments, cheap and safe to break
└── Subscription: cafe-prod  ← the real order system
```

## Why a second subscription

> **Key idea:** separate subscriptions keep **experiments** away from the real thing.

You need only one subscription to start. Microsoft lists three reasons to add more:

- **Environments.** One subscription for development and testing, another for production. Since
  access is set per subscription, a developer can have full rights in `cafe-dev` and only read
  access in `cafe-prod`.
- **Teams and projects.** Each project in its own subscription, so its costs are easy to see.
- **Billing.** Costs tracked separately, for example production apart from development.

The café starts with one subscription. Chapter 4 shows where subscriptions sit in the bigger
picture, with management groups above them and resource groups below, and lays out the café's
subscriptions, one per environment.

## The free account

> **Key idea:** the free account gives you a **30-day credit** and some services free for **12 months**.

The café's owner signs up for the **Azure free account**. According to Microsoft's documentation, it
includes:

- **A credit for the first 30 days**, to spend on almost any service. Credit you don't use in those
  30 days is lost.
- **A limited quantity of some services free for 12 months**, such as a set number of hours a month
  of certain small virtual machines. The free quantity is per month and doesn't roll over.
- **Services that are always free**, within their limits.

To sign up you need a phone number, a credit card and a Microsoft or GitHub account. The card is used
to verify your identity. Students can apply for a separate student offer that doesn't need a card.

Only certain sizes and tiers are free. Microsoft recommends creating resources from the portal's
**Free services** page, because elsewhere a free tier isn't always selected by default.

## When the credit runs out

> **Key idea:** a free account **stops** instead of charging you; upgrading removes the stop.

A free account has a **spending limit** turned on, equal to the credit. You can't change its amount.
When the credit is used up, or the 30 days end, Azure disables the subscription and its services:
virtual machines are stopped and deallocated, and data in storage accounts becomes read-only.

To carry on, you **upgrade** to pay-as-you-go pricing. That removes the spending limit and turns the
subscription back on. You keep the free quantities until the end of the 12 months, and pay only for
use beyond them.

> **You might think:** "If I forget about something on the free account, I'll get a big bill."
>
> **Actually:** Microsoft states you won't be charged until you upgrade. The risk comes after
> upgrading: then anything left running is billed. That is why chapter 5 sets up a budget alert
> before the café builds anything real.

## Common mistakes

- **Sharing one account between people.** Give everyone their own sign-in; the access lessons in
  chapter 13 depend on it.
- **Creating resources in the wrong subscription.** Check which subscription is active before you
  create anything; lesson 2.4 shows how.
- **Expecting a Microsoft 365 tenant to include Azure.** The tenant holds accounts; Azure still
  needs a subscription.
- **Leaving resources running after upgrading.** The free quantities are small and per month;
  delete what you don't use.

## Recap

- An account is a person's sign-in; it lives in Microsoft Entra ID.
- A tenant (directory) is one organization's instance of Entra ID, holding its accounts and groups.
- A subscription is a billing and access boundary; every resource belongs to exactly one.
- Extra subscriptions separate environments, teams or billing.
- The free account: a 30-day credit, some services free for 12 months, some always free, and a
  spending limit that disables services instead of charging you until you upgrade.

**You now know how accounts, tenants and subscriptions fit together.** Next, lesson 2.3 signs the
owner in to the Azure portal and opens Cloud Shell.
