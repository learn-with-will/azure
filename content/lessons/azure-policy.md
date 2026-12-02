---
slug: azure-policy
title: "Azure Policy"
topic: governance-and-cost
kind: task
summary: "Rules every resource must follow: definitions, initiatives, assignments and effects; allowed locations and a required tag; Purview in brief."
goal: "Explain policy definitions, initiatives, assignments and effects, assign two built-in policies with the CLI, read compliance, and tell Azure Policy from RBAC."
requires: [names-and-tags, azure-rbac, regions]
api: ["az policy assignment create", "az policy state list", "az policy definition show"]
aliases: [azure-policy-and-compliance-enforcement]
tags: [governance, azure-policy, compliance, tags]
related: [resource-locks, azure-rbac, names-and-tags, microsoft-defender-for-cloud]
---
## Why you need it

> **Key idea:** RBAC decides **who** may act; **Azure Policy** decides what the **result** may look like.

The café's developers have Contributor on their resource group, as lesson 13.3 set up. They may
create anything there, in any region, with or without tags. But the café wants its data in Europe
(lesson 3.1) and every resource tagged with its environment (lesson 4.4), so the costs can be
sorted.

**Azure Policy** enforces rules like these on every create and update, whoever makes the request,
and reports which existing resources break them.

> **You might think:** "RBAC already controls this: just don't give people permission."
>
> **Actually:** RBAC can allow or refuse "create storage accounts", but not "only in West Europe,
> only with a tag". Microsoft explains that Azure Policy checks the resource's **properties**,
> regardless of who made the change.

## Definitions, initiatives and assignments

> **Key idea:** a **definition** is a rule; an **initiative** groups rules; an **assignment** applies them to a **scope**.

| Part | What it is |
|---|---|
| Policy definition | One rule, in JSON |
| Initiative | A group of definitions |
| Assignment | A definition or initiative at a scope |

A definition's rule is an if-then: **if** a resource matches a condition, **then** apply an
**effect**. Azure has hundreds of **built-in** definitions; you can write custom ones. An
initiative, also called a policy set, bundles related rules, such as the Microsoft cloud security
benchmark behind lesson 20.3's recommendations.

An assignment applies a definition or initiative to a management group, subscription, resource
group or resource, and everything below it inherits it. Assignments can exclude sub-scopes.

## Effects

> **Key idea:** the **effect** decides what happens when a resource **matches**: block it, log it, or change it.

Each definition has one effect. The ones you'll meet most:

| Effect | What happens |
|---|---|
| deny | The request fails with 403 |
| audit | Allowed, marked non-compliant |
| modify | Adds or changes properties, e.g. tags |
| append | Adds fields to the request |
| auditIfNotExists | Flags a missing related resource |
| deployIfNotExists | Deploys the missing resource |
| disabled | The rule is switched off |

Microsoft's full list also includes `denyAction` (blocks actions such as delete), `manual` (for
attestation), and two for specialist resource types. `modify` and `deployIfNotExists` need a
managed identity on the assignment to make their changes.

## Try it

You need Owner (or Resource Policy Contributor) on `rg-cafe-prod`. Two built-in definitions:
**Allowed locations** and **Require a tag on resources**. Built-ins have fixed GUID names:

```bash
# Cloud Shell
RG=rg-cafe-prod
RGID=$(az group show --name $RG --query id --output tsv)
az policy definition show --name e56962a6-4747-49cd-b67b-bf8b01975c4c \
  --query "{name:displayName, params:keys(parameters)}"
```

**Step 1. Only European regions.** The definition's parameter is `listOfAllowedLocations`, and its
effect defaults to deny:

```bash
# Cloud Shell
az policy assignment create --name allowed-locations-eu \
  --display-name "Café: West and North Europe only" --scope $RGID \
  --policy e56962a6-4747-49cd-b67b-bf8b01975c4c \
  --params '{"listOfAllowedLocations": {"value": ["westeurope", "northeurope"]}}'
```

**Step 2. Every resource needs an `environment` tag.**

```bash
# Cloud Shell
az policy assignment create --name require-environment-tag \
  --display-name "Café: require the environment tag" --scope $RGID \
  --policy 871b6d14-10aa-478d-b590-94f262ecfa99 \
  --params '{"tagName": {"value": "environment"}}'
```

**Step 3. Try to break them.** After a few minutes, create a storage account in `eastus`, or one
without tags, in `rg-cafe-prod`. The request fails with the error code **RequestDisallowedByPolicy**,
and the message names the policy assignment that blocked it.

**Step 4. Check existing resources.** Resources created before the assignments aren't deleted;
they're marked **non-compliant**:

```bash
# Cloud Shell
az policy state list --resource-group $RG --filter "isCompliant eq false" \
  --query "[].{resource:resourceId, policy:policyAssignmentName}" --output table
```

Compliance is evaluated when a resource changes, when an assignment is created or updated, and in
a standard cycle once every 24 hours. The portal's **Policy** page shows the same results.

## Microsoft Purview in brief

> **Key idea:** Azure Policy governs **resources**; **Microsoft Purview** governs the **data** inside them.

**Microsoft Purview** is Microsoft's family of solutions for data governance, security and
compliance: it helps an organization see what data it has across its estate, including Azure,
Microsoft 365 and other clouds, classify sensitive data, and manage regulatory requirements. The
café, with one database, doesn't need it yet; a chain of cafés handling customer data might.

## Common mistakes

- **Assigning deny at the subscription without testing.** Try `audit` first, or a small scope.
- **Expecting a deny policy to remove existing resources.** It blocks new requests and flags the rest.
- **Forgetting that "Allowed locations" excludes resource groups.** There's a separate definition.
- **Using Policy to decide who may act.** That's RBAC; Policy decides what resources look like.
- **Typing parameter names from memory.** Read them with `az policy definition show`.

## Recap

- Azure Policy evaluates resource properties against rules on create, update and a 24-hour cycle.
- Definitions hold rules, initiatives group them, assignments apply them at a scope that inherits
  downward.
- Effects include deny, audit, modify, append, auditIfNotExists, deployIfNotExists and disabled.
- Built-ins such as Allowed locations and Require a tag on resources cover common rules.
- Microsoft Purview governs data across the estate; Azure Policy governs resources.

**You now know how to set rules every café resource must follow.** Next, lesson 21.2 protects the
most important resources from deletion.
