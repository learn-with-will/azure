---
slug: names-and-tags
title: "Names and tags"
topic: resources
kind: task
summary: "Azure's naming rules, a naming pattern from the Cloud Adoption Framework's abbreviations, and tags for environment, owner and cost, set with the CLI."
goal: "Name resources within Azure's rules using a consistent pattern, add tags to a resource group with az tag update, and find resources by tag."
requires: [azure-resource-manager]
api: ["az storage account check-name", "az tag update"]
aliases: [resource-tagging-strategies]
tags: [naming, tags, cloud-adoption-framework, cost, azure-cli]
related: [resource-groups, azure-policy, budgets-and-cost-alerts, project-menu-page]
---
## Why you need it

> **Key idea:** names are **permanent** and must be **valid**; tags are **flexible** labels you add later.

Six months from now the café will have dozens of resources. Someone looking at the bill will see a
storage account called `storage1` and have no idea whether it's the live menu photos or an old test.
And most Azure resource names can't be changed after creation.

This lesson sets two habits before the café creates its first real resources: a naming pattern that
says what a resource is, and tags that say who it belongs to and what it's for.

## Naming rules

> **Key idea:** each resource type has its own **length**, **characters** and **uniqueness** rules.

Microsoft lists three things every name must meet, and each resource type sets them differently:

- **Unique within its scope.** Some names only need to be unique in their resource group. Others
  must be unique across **all of Azure**, because they become part of a web address.
- **The right length.**
- **Only valid characters.**

A few that matter to the café:

| Resource | Rules |
|---|---|
| Resource group | 1–90 characters; letters, digits, `-`, `_`, `.`, `()`; can't end with `.` |
| Storage account | 3–24 characters; **lowercase letters and numbers only**; unique in all Azure |
| Web app | 2–60 characters; letters, digits, `-`; usually unique in all Azure |
| Key vault | 3–24 characters; letters, digits, `-`; starts with a letter; unique in all Azure |

The storage account is the one that catches everyone: no hyphens, no capitals, and someone else may
already have the name. You can check before creating:

```bash
# Cloud Shell (Bash)
az storage account check-name --name stcafedev --query nameAvailable
```

It answers `true` if the name is valid and free. If it's taken, add something of your own, such as
your initials: `stcafedevjb`.

## A naming pattern

> **Key idea:** start every name with the **type**, then the **workload**, then the **environment**.

Microsoft's **Cloud Adoption Framework** (CAF), its guidance for organizations moving to Azure,
suggests building names from parts, such as the resource type, the workload, the environment, the
region and an instance number. It also publishes a list of short type abbreviations. The ones this
course uses:

| Resource (abbreviation) | Café example |
|---|---|
| Resource group (`rg`) | `rg-cafe-dev` |
| App Service plan (`asp`) | `asp-cafe-dev` |
| Web app (`app`) | `app-cafe-dev` |
| Storage account (`st`) | `stcafedev` |
| Key vault (`kv`) | `kv-cafe-dev` |
| PostgreSQL server (`pgsql`) | `pgsql-cafe-dev` |

The café's pattern is **type-workload-environment**, with hyphens where they're allowed. Names that
must be globally unique may need an extra part, such as your initials or a short random string.

What CAF advises leaving **out** of names: anything that might change (put it in a tag instead) and
anything personal or confidential, since names aren't treated as protected data.

## Tags

> **Key idea:** a tag is a **name=value** label for finding, grouping and paying for resources.

> **Tag:** a name-value pair attached to a resource, resource group or subscription, such as
> `environment=dev`.

Tags answer questions names can't: who owns this, which environment, which cost centre. In Cost
Management you can group the bill by a tag (chapter 5). The café uses three:

| Tag | Example value |
|---|---|
| `environment` | `dev` or `prod` |
| `owner` | the person to ask |
| `workload` | `cafe` |

Rules from Microsoft's documentation:

- Up to **50** tags per resource, resource group or subscription.
- Tag **names** aren't case-sensitive; tag **values** are. `environment=Prod` and
  `environment=prod` show up as two values in cost reports, so pick one spelling.
- Tags are stored as **plain text**. Never put a password or key in a tag.
- Not every resource type supports tags.

> **You might think:** "If I tag `rg-cafe-dev`, everything inside it carries the tag."
>
> **Actually:** resources don't inherit tags from their resource group or subscription. Tag each
> resource as you create it (most `create` commands take `--tags`), or use a policy to copy tags
> down (lesson 21.1).

## Try it

You need `rg-cafe-dev` from lesson 4.2 and a signed-in Azure CLI.

**Step 1. Tag the café's group.** `az tag update` with `--operation Merge` adds tags and keeps any
that are already there. It needs the group's resource ID:

```bash
# Cloud Shell (Bash)
group_id=$(az group show --name rg-cafe-dev --query id --output tsv)
az tag update --resource-id "$group_id" --operation Merge \
  --tags environment=dev owner=yourname workload=cafe
```

Use `Replace` instead of `Merge` and every existing tag is removed first, so prefer `Merge`.

**Step 2. Find by tag.**

```bash
# Cloud Shell (Bash)
az group list --tag environment=dev --output table
```

`rg-cafe-dev` is listed. The same `--tag` filter works on `az resource list`.

**Step 3. Tag when creating.** From now on, create resources with their tags in one go. For example,
a resource group for a quick test:

```bash
# Cloud Shell (Bash)
az group create --name rg-cafe-scratch --location westeurope \
  --tags environment=dev owner=yourname workload=cafe
az group delete --name rg-cafe-scratch --yes --no-wait
```

**Step 4. Check a storage name.** Run the `check-name` command from earlier with the name you plan to
use in lesson 5.3, and adjust it until the answer is `true`.

## Common mistakes

- **Capitals or hyphens in a storage account name.** Only lowercase letters and numbers.
- **Putting changeable facts in names**, such as an owner's name. Put them in tags.
- **Spelling tag values two ways.** `Prod` and `prod` are different values.
- **Expecting tags to be inherited.** Tag each resource.
- **Secrets in tags.** They show up in cost reports and logs.

## Recap

- Each resource type has its own name rules: scope of uniqueness, length and characters; storage
  accounts need 3–24 lowercase letters and numbers, unique across Azure.
- The café names resources type-workload-environment with CAF abbreviations: `rg-cafe-dev`,
  `app-cafe-dev`, `stcafedev`.
- Tags are name=value labels for owners, environments and cost; up to 50, values case-sensitive,
  plain text, not inherited.
- `az tag update --operation Merge` adds tags; `--tag` filters lists.

**You now know how to keep the café's resources findable.** Next, chapter 5 turns to what they cost.
