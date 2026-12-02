---
slug: resource-hierarchy
title: "The resource hierarchy"
topic: resources
kind: concept
summary: "The four levels Azure organizes everything into: management groups, subscriptions, resource groups and resources, and how settings flow down them."
goal: "Name the four management levels in order, explain how access and policies flow down them, and lay out the café's subscriptions and resource groups."
requires: [accounts-tenants-and-subscriptions, regions]
aliases: [azure-resource-hierarchy]
tags: [hierarchy, management-groups, subscriptions, resource-groups, scope]
related: [resource-groups, azure-resource-manager, azure-rbac, azure-policy]
---
## Why you need it

> **Key idea:** where you put a resource decides **who** can touch it, **which rules** apply and **whose bill** it's on.

So far the café has a tenant and a subscription (lesson 2.2). Soon it will have virtual machines,
databases, storage accounts and web apps, then a production copy of all of them. Without some
order, nobody can tell which database belongs to the live shop and which to last week's experiment.

Azure gives everything a fixed place in a four-level hierarchy. You choose how to use the levels,
but the levels themselves, and the way settings pass between them, are the same for everyone.

## The four levels

> **Key idea:** **management groups** hold subscriptions, which hold **resource groups**, which hold **resources**.

From the top down:

1. **Management groups** collect subscriptions so you can manage them together.
2. **Subscriptions** are the billing and access boundaries from lesson 2.2.
3. **Resource groups** collect the resources that belong to one solution.
4. **Resources** are the things you actually create: a virtual machine, a storage account, a
   database.

> **Resource:** anything you create, provision or deploy in Azure, such as a virtual machine, a
> virtual network or a database.

Each level has exactly **one parent**: a resource is in one resource group, a resource group in one
subscription, a subscription in one management group. Azure calls these levels **scopes**, because
a setting applied at one level covers everything below it.

## Resources and resource groups

> **Key idea:** a resource group is a **folder** for resources that live and die together.

> **Resource group:** a container for related resources that you want to manage as one unit.

Every resource must belong to exactly one resource group. Resource groups can't be nested, and they
can't be renamed after creation, so their names matter (lesson 4.4).

Anything you do to a group affects everything in it. Give someone access to the group and they get
access to all its resources. Delete the group and every resource in it is deleted. That's why
Microsoft recommends grouping by **lifecycle**: resources you create, update and delete together.
Lesson 4.2 creates the café's first group.

## Subscriptions

> **Key idea:** a subscription is where **costs** add up and where most teams set **access**.

Resource groups live in a subscription. Its costs are the total of everything in its groups, and
its access rules reach every group inside. Most small organizations get by with a subscription per
environment and no further structure.

## Management groups

> **Key idea:** management groups apply rules to **many subscriptions** at once.

When an organization has many subscriptions, setting the same access and rules on each one is
tedious and easy to get wrong. A **management group** holds subscriptions, and other management
groups, so a rule applied to the group reaches every subscription below it.

Facts from Microsoft's documentation:

- Every directory (tenant) has one top-level **root management group**. Everything else sits under
  it.
- A management group tree can be up to **six levels** deep, not counting the root and the
  subscriptions.
- A directory can have up to **10,000** management groups.

Microsoft's example: a management group called Production with a policy that allows virtual
machines only in one region. Every subscription placed under it gets that rule, and the owner of a
subscription can't override it.

## Settings flow down

> **Key idea:** a setting applied at one level is **inherited** by everything below it.

Three kinds of setting pass down the hierarchy:

- **Access.** A role given on a subscription applies to every resource group and resource in it
  (chapter 13).
- **Policies.** A rule such as "only in West Europe" set on a management group applies to all its
  subscriptions (chapter 21).
- **Locks.** A delete lock on a resource group protects every resource in it (chapter 21).

Inheritance only goes **down**, never sideways. A policy on one resource group doesn't affect the
group next to it.

> **You might think:** "Tags work the same way: tag the resource group and its resources get the
> tag."
>
> **Actually:** tags are the exception. Microsoft's documentation states that resources don't
> inherit the tags of their resource group or subscription. Lesson 4.4 shows how to tag each
> resource, and chapter 21 how a policy can copy tags down for you.

## The café's layout

> **Key idea:** **one subscription per environment**, one resource group per **lifecycle**.

Here is where the café is heading by the end of the course:

```text
Tenant root management group
├── Subscription: cafe-dev
│   ├── Resource group: rg-cafe-dev     (the API, its database, its storage)
│   └── Resource group: rg-menu-page    (lesson 5.3, deleted afterwards)
└── Subscription: cafe-prod
    └── Resource group: rg-cafe-prod    (the live app and its data)
```

Why this shape:

- **Two subscriptions** keep experiments away from the live shop and give each its own bill and
  access. A developer can have full rights in `cafe-dev` and read-only rights in `cafe-prod`.
- **Resource groups by lifecycle.** The menu-page project is created and deleted in one sitting, so
  it gets its own group instead of sharing one with the API, which stays.
- **No extra management groups.** With two subscriptions the root group is enough. A larger
  company would add groups, for example one for production subscriptions and one for the rest.

## Common mistakes

- **Putting everything in one resource group.** You can't delete the experiment without deleting the
  shop.
- **Putting each resource in its own group.** You lose the point of grouping: one place for access,
  cost and cleanup.
- **Expecting tags to be inherited.** They aren't; tag each resource.
- **Creating management groups too early.** Two subscriptions don't need them.

## Recap

- Four levels: management groups, subscriptions, resource groups, resources; each item has one
  parent.
- A resource belongs to exactly one resource group; groups can't be nested or renamed.
- Access, policies and locks are inherited downward; tags are not.
- Management groups apply rules to many subscriptions; every tenant has one root management group.
- The café uses one subscription per environment and groups resources by lifecycle.

**You now know how Azure organizes everything.** Next, lesson 4.2 creates the café's first resource
group.
