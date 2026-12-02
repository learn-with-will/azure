---
slug: azure-rbac
title: "Azure RBAC"
topic: identity-and-access
kind: task
summary: "Decide what each person may do: role definitions, assignments and scope; Reader for the manager, Contributor for developers; least privilege."
goal: "Explain role definitions, principals and scope, assign built-in roles with the CLI, apply least privilege, and tell Azure roles from Entra roles."
requires: [microsoft-entra-id, sign-in-security, resource-hierarchy]
api: ["az role assignment create", "az role assignment list", "az role definition list"]
aliases: [azure-role-based-access-control-rbac]
tags: [identity, rbac, roles, least-privilege, governance]
related: [microsoft-entra-id, managed-identities, access-denied, resource-hierarchy]
---
## Why you need it

> **Key idea:** **authorization** in Azure means **role-based access control**: roles, given to people, at a scope.

Lesson 13.1 put the café's people into groups. Now each group needs the right permissions. The
manager should see what's running and what it costs, but not change it. The developers should
build and change things in development, but not touch production or decide who else gets access.

**Azure role-based access control (Azure RBAC)** is how Azure authorizes every management action. It
answers one question: may this person do this action on this resource?

## Three parts of a role assignment

> **Key idea:** a **role assignment** joins **who** (security principal), **what** (role definition) and **where** (scope).

Microsoft defines a role assignment as three elements:

- A **security principal**: a user, a group, a service principal or a managed identity.
- A **role definition**: a list of allowed actions, such as read, write and delete.
- A **scope**: the resources the access applies to.

You grant access by creating a role assignment; you remove it by deleting the assignment.

## Role definitions

> **Key idea:** a role is a list of **allowed actions**, with optional exceptions.

Azure has many **built-in roles**. The four general ones:

| Role | What it allows |
|---|---|
| Owner | Manage everything, and assign roles |
| Contributor | Manage everything, but not assign roles |
| Reader | View resources |
| User Access Administrator | Manage who has access |

Each role is a definition of actions. Here's part of the Contributor role, as Microsoft's
documentation shows it in the Azure CLI:

```json
"actions": [ "*" ],
"notActions": [
  "Microsoft.Authorization/*/Delete",
  "Microsoft.Authorization/*/Write",
  "Microsoft.Authorization/elevateAccess/Action",
  ...
],
"dataActions": [],
```

`"*"` allows every management action; `notActions` removes the ones that change access. That's why
a Contributor can't assign roles. `dataActions` is empty: Contributor works on resources, not on
the data inside them, which is why lesson 9.3 needed **Storage Blob Data Contributor** to upload
blobs. If no built-in role fits, you can create a **custom role** with your own lists.

## Scope

> **Key idea:** assign at the **narrowest** scope that works; lower levels **inherit** from higher ones.

Lesson 4.1 introduced the hierarchy. A role can be assigned at four levels:

- a **management group**, covering its subscriptions;
- a **subscription**;
- a **resource group**;
- a single **resource**.

Lower levels inherit from higher ones: Reader on the subscription means Reader on every group and
resource in it. And RBAC is **additive**: Microsoft's example is a user with Contributor on a
subscription and Reader on one resource group; their effective permission on that group is still
Contributor. Only a **deny assignment**, which Azure creates for some managed scenarios, can block an
action a role allows.

> **You might think:** "To be safe, give everyone Owner, then take things away."
>
> **Actually:** RBAC can't take away with another role; permissions only add up. Start small and
> add. Microsoft's best practice is **least privilege**: only the access needed to get the work done.

## Try it

You need the café's groups from lesson 13.1 and permission to assign roles (Owner or User Access
Administrator on the scope).

**Step 1. Reader for the managers, on the production subscription.**

```bash
# Cloud Shell
SUB=$(az account show --query id --output tsv)
MANAGERS=$(az ad group show --group "Cafe Managers" --query id --output tsv)
az role assignment create --assignee-object-id $MANAGERS \
  --assignee-principal-type Group --role Reader --scope /subscriptions/$SUB
```

**Step 2. Contributor for the developers, on the development resource group only.**

```bash
# Cloud Shell
DEVS=$(az ad group show --group "Cafe Developers" --query id --output tsv)
az role assignment create --assignee-object-id $DEVS \
  --assignee-principal-type Group --role Contributor \
  --scope /subscriptions/$SUB/resourceGroups/rg-cafe-dev
```

`--assignee-principal-type Group` tells Azure what the ID is, which avoids a lookup that can fail
for brand-new groups. Microsoft also advises waiting a few minutes after creating a group before
assigning it a role.

**Step 3. Check.**

```bash
# Cloud Shell
az role assignment list --scope /subscriptions/$SUB/resourceGroups/rg-cafe-dev \
  --include-inherited --query "[].{who:principalName, role:roleDefinitionName}" --output table
```

`--include-inherited` also lists assignments made higher up, such as the managers' Reader. Microsoft
notes it can take up to 10 minutes for a new assignment to take effect.

## Azure roles and Entra roles

> **Key idea:** **Azure roles** control **resources**; **Microsoft Entra roles** control the **directory**.

There are two separate role systems:

- **Azure roles** (this lesson) control access to Azure resources: VMs, storage, databases.
- **Microsoft Entra roles** control the directory: creating users, resetting passwords, managing
  groups. Examples are **Global Administrator** and **User Administrator**.

They don't overlap by default. Microsoft points out that a Global Administrator has no access to
Azure resources unless they **elevate** their access, a switch in the portal that grants them User
Access Administrator over all subscriptions.

## Common mistakes

- **Assigning roles to individuals.** Use groups; lesson 13.1.
- **Assigning at the subscription when a resource group would do.** Use the narrowest scope.
- **Giving Owner when Contributor is enough.** Owner can also give access away.
- **Expecting Contributor to read blob data.** Data access needs data roles.
- **Testing a new assignment immediately.** Allow up to 10 minutes.

## Recap

- A role assignment is a security principal, a role definition and a scope.
- Owner, Contributor, Reader and User Access Administrator are the general built-in roles.
- Roles list `actions` and `dataActions`; management roles don't include data access.
- Scopes are management group, subscription, resource group and resource; lower levels inherit, and
  permissions add up.
- Azure roles govern resources; Microsoft Entra roles govern the directory.

**You now know how to give each person exactly the access they need.** Next, lesson 13.4 gives the
café's API an identity of its own.
