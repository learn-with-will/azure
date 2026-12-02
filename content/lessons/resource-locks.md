---
slug: resource-locks
title: "Resource locks"
topic: governance-and-cost
kind: task
summary: "Stop the café's production resources being deleted by accident: CanNotDelete and ReadOnly locks, inheritance, and what ReadOnly breaks."
goal: "Add and remove CanNotDelete and ReadOnly locks with the CLI, explain lock inheritance and who can manage locks, and predict what a ReadOnly lock blocks."
requires: [azure-rbac, resource-groups, azure-policy]
api: ["az lock create", "az lock list", "az lock delete"]
aliases: [resource-locks-preventing-accidental-deletion]
tags: [governance, locks, production, resource-groups]
related: [azure-policy, azure-rbac, resource-groups, backup-and-disaster-recovery]
---
## Why you need it

> **Key idea:** a **lock** stops a delete or a change even when the person **has permission** to make it.

Lesson 4.2 showed how one command deletes a resource group and everything in it. That's handy for
experiments and frightening for production. A developer with the wrong subscription selected could
delete `rg-cafe-prod`, database and all, and RBAC wouldn't stop them if they had Owner there.

A **resource lock** protects a subscription, resource group or resource from accidental deletion
or change. Microsoft notes that a lock overrides any user permissions.

## Two kinds of lock

> **Key idea:** **CanNotDelete** allows changes but not deletion; **ReadOnly** allows **neither**.

| Lock | Allows | Blocks |
|---|---|---|
| CanNotDelete | Read, change | Delete |
| ReadOnly | Read | Change, delete |

The portal calls them **Delete** and **Read-only**. Microsoft compares a ReadOnly lock to
restricting everyone to the permissions of the Reader role.

**Inheritance.** A lock on a resource group applies to every resource in it, including ones added
later, and the most restrictive lock in the chain wins. If any resource in a group has a delete
lock, deleting the group fails as a whole; Azure doesn't delete part of it.

**Who can manage locks.** Creating or removing a lock needs `Microsoft.Authorization/locks/*`,
which **Owner** and **User Access Administrator** have. Contributor doesn't, so a developer with
Contributor can't remove a lock to get round it.

## Try it

You need Owner on `rg-cafe-prod`.

**Step 1. Lock the production group against deletion.**

```bash
# Cloud Shell
az lock create --name lock-cafe-prod --lock-type CanNotDelete \
  --resource-group rg-cafe-prod --notes "Production: remove only with the owner's approval"
```

**Step 2. Check it works.** Try to delete the group:

```bash
# Cloud Shell
az group delete --name rg-cafe-prod --yes
```

The request is refused, and the group and everything in it stay.

**Step 3. List and remove locks.**

```bash
# Cloud Shell
az lock list --resource-group rg-cafe-prod --output table
az lock delete --name lock-cafe-prod --resource-group rg-cafe-prod
```

Remove a lock only for the planned change, then put it back. The café keeps CanNotDelete on
production all the time.

## What ReadOnly breaks

> **Key idea:** ReadOnly blocks **POST** requests too, and many ordinary actions are POSTs.

ReadOnly sounds like the safer choice, but Microsoft lists everyday operations it blocks, because
they're POST requests to Azure Resource Manager:

- **Listing a storage account's keys.** Apps that fetch keys through Resource Manager stop working.
- **Scaling an App Service plan** up or out, when the group is locked.
- **Starting or restarting a VM** in the group.
- **Moving resources** in or out of the group.
- **Assigning roles** scoped to a locked storage account.

> **You might think:** "A lock on the storage account protects the photos in it."
>
> **Actually:** locks apply only to the **control plane**, requests to `management.azure.com`.
> Deleting a blob is a data-plane request to the account itself, so a lock doesn't stop it. Use
> soft delete and backups for the data (lesson 22.4).

That's why the café uses CanNotDelete, not ReadOnly, on production: it guards against the big
mistake without breaking deployments and scaling.

**Locks in templates.** A lock is a resource of type `Microsoft.Authorization/locks`, so the Bicep
files in chapter 18 can create it with the rest of the infrastructure.

## Common mistakes

- **Using ReadOnly on an active group.** Scaling, restarts and key listing stop working.
- **Expecting a lock to protect data.** Blob, table and database contents aren't covered.
- **Leaving a lock off after maintenance.** Put it back as soon as the change is done.
- **Assuming Contributor can remove a lock.** It needs Owner or User Access Administrator.
- **A delete lock in a group managed by a service.** Microsoft warns it can break clean-up, as for
  Azure Backup's restore points.

## Recap

- CanNotDelete prevents deletion; ReadOnly prevents changes and deletion.
- Locks are inherited from parent scopes, and the most restrictive applies.
- Only Owner, User Access Administrator or a role with `Microsoft.Authorization/locks/*` can manage
  locks.
- Locks protect the control plane, not the data inside a resource.
- ReadOnly blocks POST operations such as listing storage keys, scaling and restarting VMs.

**You now know how to protect the café's production resources from accidents.** Next, lesson 21.3
lowers the bill for what runs all the time.
