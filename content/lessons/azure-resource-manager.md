---
slug: azure-resource-manager
title: "Azure Resource Manager"
topic: resources
kind: concept
summary: "The front door every portal click, CLI command and template goes through: its checks, resource providers, resource IDs, and control vs data plane."
goal: "Trace a request through Azure Resource Manager, read a resource ID, register a resource provider, and tell control plane from data plane operations."
requires: [resource-groups]
api: ["az provider register", "az resource show"]
aliases: [azure-resource-manager-control-plane]
tags: [arm, resource-manager, resource-provider, resource-id, control-plane, data-plane]
related: [resource-hierarchy, bicep-files, azure-rbac, resource-locks]
---
## Why you need it

> **Key idea:** the portal, the CLI and templates are different **doors** into one **building**.

In lesson 2.1 you read that a resource group created in the portal shows up in the CLI straight away.
That works because every tool sends its requests to the same service: **Azure Resource Manager**,
often shortened to ARM.

Knowing what ARM does explains a lot of what comes later: why an access rule applies whether someone
clicks or scripts, why some commands fail with "not registered", why a delete lock doesn't stop
someone emptying a database, and how a template in chapter 18 can create a whole environment.

## One front door

> **Key idea:** every management request is **checked** by Resource Manager before any service sees it.

> **Azure Resource Manager:** Azure's deployment and management service. It receives every request
> to create, change or delete resources, checks it, and passes it to the right service.

Whichever tool you use, the request ends up at the same address, `https://management.azure.com`
(other addresses for the sovereign clouds). Microsoft's documentation states that everything you can
do in the portal can also be done with PowerShell, the Azure CLI, the REST API and the SDKs, because
all of them go through ARM.

Here is what happens when the café creates a storage account. Step through it:

```sequence
@steps
actor you: You | az storage account create @neutral
actor arm: Resource Manager | management.azure.com @primary
actor rp: Resource provider | Microsoft.Storage @green
you -> arm: Create stcafedev | a PUT request
= The CLI sends a PUT request for the new account in rg-cafe-dev, with the token you got from az login.
note arm: Who are you? | sign-in check @blue
= ARM checks the token: a real, signed-in identity from your tenant.
note arm: May you do this? | access, policy, locks @amber
= ARM checks your role on this scope, any policies that apply, and any locks.
arm -> rp: Create the storage account
= Only now does the request reach the service that builds storage accounts.
rp --> arm: Created
arm --> you: The new account as JSON
= The same answer, whether the request came from the CLI, the portal or a template.
```

Because these checks live in one place, they apply to everyone equally. A role that forbids deleting
a database forbids it in the portal and in the CLI alike (chapter 13).

## Resource providers

> **Key idea:** each kind of resource is supplied by a **resource provider**, named like `Microsoft.Storage`.

> **Resource provider:** the Azure service that supplies a set of resource types, such as
> `Microsoft.Compute` for virtual machines or `Microsoft.Web` for App Service.

Each resource **type** is written `{provider}/{type}`: a storage account is
`Microsoft.Storage/storageAccounts`, a key vault is `Microsoft.KeyVault/vaults`.

A subscription must be **registered** for a provider before it can use it. Usually you don't notice:
the portal registers providers for you when you create a resource, and templates register the ones
they use. Some are registered by default. Occasionally, mostly with the CLI, a command fails with a
message that the subscription isn't registered for a namespace. You met one case in lesson 2.3:
Cloud Shell's `Microsoft.CloudShell`. The fix:

```bash
# Cloud Shell (Bash)
az provider register --namespace Microsoft.Web --wait
az provider show --namespace Microsoft.Web --query registrationState --output tsv
```

Microsoft recommends registering providers only when you need them, which keeps the subscription
tidy.

## Resource IDs

> **Key idea:** a resource ID is the resource's **full address**, from subscription down to name.

Every resource has an ID built from the hierarchy in lesson 4.1:

```text
/subscriptions/<subscription ID>
  /resourceGroups/rg-cafe-dev
  /providers/Microsoft.Storage
  /storageAccounts/stcafedev
```

It's one line without spaces; it is split here to read. Read it top-down: which subscription, which
resource group, which provider, which type, which name. Many commands accept `--ids` with a resource
ID instead of separate name, group and type parameters, and access rules and locks are attached to
these addresses. To get one:

```bash
# Cloud Shell (Bash)
az resource show --resource-group rg-cafe-dev --name stcafedev \
  --resource-type Microsoft.Storage/storageAccounts --query id --output tsv
```

## Control plane and data plane

> **Key idea:** ARM manages the **resource**; what's **inside** it goes through the resource's own address.

Azure splits operations in two:

- **Control plane**: managing resources themselves. Creating a storage account, resizing a virtual
  machine, deleting a database. These go through ARM.
- **Data plane**: using what a resource offers. Reading a file from a storage account, querying a
  database, signing in to a virtual machine. These go to the resource's own address. For the
  storage account `stcafedev`, that's an address ending in `blob.core.windows.net`.

This split has real consequences. Microsoft's documentation notes that you can still reach a
resource's data plane while ARM is having trouble. And the features ARM enforces, such as locks, may
not apply to data plane operations.

> **You might think:** "With a delete lock on the café's database, nobody can delete its orders."
>
> **Actually:** a lock is a control plane feature. Microsoft's example: a lock that prevents users
> from deleting a database doesn't stop users from deleting data through queries. Protect the data
> itself with access control inside the database and with backups (chapter 10).

## Describing, not scripting

> **Key idea:** ARM can take a **description** of what should exist and work out the steps.

So far you've sent one command per resource. ARM also accepts a **template**: a file that describes
every resource you want, which ARM creates in the right order. Run it again and ARM updates what
changed instead of creating copies. Azure's template formats are ARM templates (JSON) and **Bicep**,
a simpler language that becomes the same thing. Chapter 18 builds the café from Bicep files.

## Common mistakes

- **Thinking the portal and the CLI have separate permissions.** Both go through ARM; one set of
  rules applies.
- **Panicking at "not registered for namespace".** Register the provider and retry.
- **Assuming locks protect data.** They protect the resource, not what's in it.
- **Mistyping a resource ID.** Copy it with `--query id` instead of building it by hand.

## Recap

- Azure Resource Manager is the single management layer: every tool's create, change and delete
  requests go through it.
- It checks who you are, what you may do (access, policies, locks), then hands the request to a
  resource provider.
- Resource types are `{provider}/{type}`; a subscription must be registered for a provider.
- A resource ID is the full path from subscription to resource name.
- Control plane operations manage resources through ARM; data plane operations use them directly,
  and locks don't cover them.

**You now know the path every management request takes.** Next, lesson 4.4 names and tags the café's
resources so they stay easy to find.
