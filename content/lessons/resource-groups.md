---
slug: resource-groups
title: "Resource groups"
topic: resources
kind: task
summary: "Create the café's first resource group with the Azure CLI, list and inspect it, understand its location, and delete a group along with everything in it."
goal: "Create, list, show and delete resource groups with az group, choose a group's location, and decide which resources share a group."
requires: [resource-hierarchy, azure-cli]
api: ["az group create", "az group list", "az group delete"]
aliases: [resource-groups-lifecycle]
tags: [resource-groups, azure-cli, lifecycle, cleanup]
related: [resource-hierarchy, names-and-tags, resource-locks, project-menu-page]
---
## Why you need it

> **Key idea:** you can't create a single resource until there is a **resource group** to put it in.

Lesson 4.1 showed where resource groups sit: inside a subscription, holding resources. Almost every
`az ... create` command in this course has a `--resource-group` parameter, and it must name a group
that already exists. So the café's first real step in Azure is creating one.

The second thing a resource group gives you matters just as much: a clean way out. Delete the group
and everything in it goes, so an experiment never leaves a forgotten database running on the bill.

## What goes together

> **Key idea:** put resources in one group when they're **created, changed and deleted together**.

Microsoft's guidance is that all resources in a group should share the same **lifecycle**. A few
consequences:

- The café's API, its database and its storage form one app, so they share `rg-cafe-dev`.
- A one-afternoon experiment gets its own group, deleted at the end.
- Something that lives longer than the app, such as shared monitoring, goes in a separate group.

Resources in different groups can still talk to each other. A web app in one group can use a
database in another. Groups are about management, not about networking.

## The group's location

> **Key idea:** a group has its **own location**, where Azure keeps information **about** its resources.

`az group create` requires a `--location`. That surprises people, because the resources inside can be
in other regions. The group's location is where Azure stores the group's **metadata**: the record of
what resources exist and how they're set up. Requests to create, change or delete those resources are
routed through that location.

Microsoft's advice:

- Put the group in the **same region** as its resources. If that region has an outage, managing the
  resources may be affected anyway, so keeping them together reduces surprises.
- If rules require it, the location also decides where that metadata is stored.

The café's group goes in `westeurope`, like its resources (lesson 3.1).

## Try it

You need the Azure CLI signed in, in Cloud Shell or locally (lesson 2.4). Resource groups on their
own run nothing, so these steps don't add anything to the bill.

**Step 1. Check the subscription.** Make sure you're in the café's development subscription:

```bash
# Cloud Shell (Bash)
az account show --query name --output tsv
```

**Step 2. Create the café's group.**

```bash
# Cloud Shell (Bash)
az group create --name rg-cafe-dev --location westeurope
```

The CLI prints the new group as JSON. Look for `"provisioningState": "Succeeded"`, the group's `id`,
and its `location`.

**Step 3. List and inspect.**

```bash
# Cloud Shell (Bash)
az group list --output table
az group show --name rg-cafe-dev --query id --output tsv
az group exists --name rg-cafe-dev
```

The `id` has the form `/subscriptions/<subscription ID>/resourceGroups/rg-cafe-dev`. Every resource
in Azure has an ID like this; lesson 4.3 reads one in full. `az group exists` answers `true` or
`false`, which is handy in scripts.

**Step 4. Practise deleting.** Create a throwaway group and delete it:

```bash
# Cloud Shell (Bash)
az group create --name rg-cafe-scratch --location westeurope
az group delete --name rg-cafe-scratch --yes --no-wait
```

`--yes` skips the "Are you sure?" question; `--no-wait` returns at once while Azure deletes in the
background. Run `az group exists --name rg-cafe-scratch` a little later: it answers `false`.

Keep `rg-cafe-dev`. The next chapters put resources in it.

## Deleting a group

> **Key idea:** deleting a group deletes **everything** in it, and there's no undo.

When you delete a group, Azure Resource Manager works out an order (child resources first, then
resources that manage others, then the rest) and deletes each resource. That's convenient for
cleanup and dangerous for anything you want to keep.

Two things can stop a delete:

- A **lock** on the group or a resource in it (chapter 21 sets one on production on purpose).
- **Backup data** that must be removed first.

> **You might think:** "Deleting a resource group is like deleting an empty folder; Azure will warn
> me if something important is inside."
>
> **Actually:** the CLI asks one generic "Are you sure?" (which `--yes` skips) and then deletes every
> resource in the group. Microsoft's documentation states that deleting a resource group deletes all
> of its resources. Only a lock stops it.

## Moving resources

> **Key idea:** a resource can **move** to another group, but the group itself can't be **renamed**.

If a resource ends up in the wrong group, many resource types can be moved to another group or
subscription with `az resource move`, keeping their settings. Not every type supports moving, so
check before you rely on it. A resource group itself can never be renamed: create a new one and move
the resources.

## Common mistakes

- **Forgetting the active subscription.** The group lands in whatever subscription is active. Check
  with `az account show` first.
- **Putting long-lived and short-lived resources in one group.** You can't clean up one without the
  other.
- **Using `--yes` on the wrong name.** Read the group name twice before deleting.
- **Choosing a far-away location for the group.** Keep it in the same region as its resources.

## Recap

- Every resource needs a resource group; group resources that share a lifecycle.
- `az group create --name ... --location ...` creates one; `list`, `show` and `exists` inspect them.
- The group's location stores its metadata and routes management requests; keep it with its
  resources.
- `az group delete` removes the group and everything in it; only locks (and backup data) stop it.
- Resources can be moved between groups; groups can't be renamed.

**You now know how to create and clean up a resource group.** Next, lesson 4.3 follows a command from
your terminal to the resource it creates, through Azure Resource Manager.
