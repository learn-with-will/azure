---
slug: infrastructure-as-code
title: "Infrastructure as code"
topic: infrastructure-as-code
kind: concept
summary: "Describe the café's Azure resources in files instead of clicks or one-off commands: ARM templates and Bicep, idempotent deployments, and Terraform in brief."
goal: "Explain declarative infrastructure as code, how Bicep relates to ARM JSON templates, why deployments are idempotent, and how Terraform differs."
requires: [azure-resource-manager, project-ordering-app]
api: ["Bicep", "ARM template", "bicep build"]
aliases: [infrastructure-as-code-arm-vs-bicep]
tags: [iac, bicep, arm-templates, terraform]
related: [azure-resource-manager, bicep-files, bicep-deployments, delivery-pipelines-on-azure]
---
## Why you need it

> **Key idea:** a list of commands builds the café **once**; a description builds it the **same way every time**.

Lesson 14.3 built the café's ordering app with about thirty commands. Now the café wants a second
copy for production. Running the commands again by hand risks a typo, a forgotten setting or a
step done in the wrong order, and in six months nobody will remember exactly what was typed.

**Infrastructure as code (IaC)** keeps the description of your infrastructure in files, next to
the app's code. The files are reviewed, versioned with Git and deployed by a tool, so every
environment is built from the same source.

## Describing instead of scripting

> **Key idea:** **declarative** files say **what** should exist; Azure works out **how**.

There are two ways to write infrastructure down:

| Style | You write |
|---|---|
| Imperative | Steps: create this, then that |
| Declarative | The end state you want |

The `az` scripts in this course are **imperative**: each line is an action. Running lesson 14.3's
script twice wouldn't update the first copy; with `$RANDOM` in the names, it would build a second
one. A **declarative** file describes
the resources and their settings. Lesson 4.3 introduced the idea: Azure Resource Manager takes the
description, compares it with what exists and makes the changes.

## ARM templates and Bicep

> **Key idea:** **Bicep** is a simpler language that **compiles** to an ARM JSON template.

Azure's native formats are:

- **ARM templates**, JSON files that Resource Manager deploys.
- **Bicep**, a language Microsoft created for the same job. Microsoft describes it as a transparent
  abstraction over an ARM template: during deployment, the Bicep tooling converts the Bicep file
  into an ARM JSON template.

The café's photo storage account in Bicep:

```bicep
// cafe-infra/photos.bicep
resource photos 'Microsoft.Storage/storageAccounts@2026-09-01' = {
  name: 'stcafe${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
}
```

`bicep build photos.bicep` turns it into JSON. The resource part of the output is:

```json
{
  "type": "Microsoft.Storage/storageAccounts",
  "apiVersion": "2026-09-01",
  "name": "[format('stcafe{0}', uniqueString(resourceGroup().id))]",
  "location": "[resourceGroup().location]",
  "sku": { "name": "Standard_LRS" },
  "kind": "StorageV2"
}
```

The JSON needs bracketed expressions such as `[format(...)]`; Bicep calls functions directly. Bicep
supports every resource type and API version as soon as Azure publishes it, so you don't wait for
the tool. New work at the café uses Bicep; existing JSON templates can be **decompiled** to Bicep.

## Idempotent deployments

> **Key idea:** deploying the **same** file again changes **nothing**; that's what makes it safe to repeat.

Microsoft describes Bicep files as **idempotent**: you can deploy the same file many times and get
the same resources in the same state. If the storage account already exists with those settings,
nothing changes. If someone changed a setting in the portal, the next deployment puts it back.

> **You might think:** "Infrastructure as code needs a state file that tracks what was deployed."
>
> **Actually:** that's true of Terraform, not Bicep. Azure itself stores the state; Bicep compares
> your file with what's really there each time.

## Terraform in brief

> **Key idea:** **Terraform** is a popular open-source alternative, especially across several clouds.

**HashiCorp Terraform** is another declarative tool, using its own language, HCL. Microsoft's
comparison points out the main differences:

- Terraform keeps a **state file** (`terraform.tfstate`) that must be stored, backed up and secured;
  Bicep has no state file.
- Terraform works with many clouds and services through **providers**; Bicep is for Azure only.
- For Azure, Terraform has two providers: **AzureRM**, tailored for stable services, and **AzAPI**, a
  thin layer that supports new Azure features at once, like Bicep.

A team already using Terraform for other clouds might choose it for Azure too. The café, on Azure
only, uses Bicep.

## Common mistakes

- **Fixing things in the portal.** The next deployment may undo it; change the file instead.
- **Scripts as "infrastructure as code".** Imperative scripts aren't repeatable the same way.
- **Editing generated JSON.** Change the Bicep file and build again.
- **Expecting a state file with Bicep.** Azure is the source of truth.

## Recap

- Infrastructure as code keeps resources in versioned, reviewable files.
- Declarative files describe the end state; Resource Manager works out the changes.
- Bicep compiles to ARM JSON templates and supports every resource type and API version.
- Deploying the same Bicep file again leaves matching resources unchanged.
- Terraform keeps a state file and works across clouds; Bicep is Azure-only and stateless.

**You now know why the café describes its infrastructure in files.** Next, lesson 18.2 writes its
first Bicep file.
