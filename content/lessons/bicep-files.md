---
slug: bicep-files
title: "Bicep files"
topic: infrastructure-as-code
kind: task
summary: "Write the café's storage account, App Service plan and web app in Bicep: resources, parameters with decorators, variables, outputs, then build and lint it."
goal: "Write a Bicep file with resources, parameters, decorators, variables and outputs, reference one resource from another, and check it with bicep build and lint."
requires: [infrastructure-as-code, web-apps, storage-accounts]
api: ["az bicep build", "az bicep lint", "uniqueString()"]
aliases: [writing-bicep-declarative-templates, bicep-parameters-variables-and-outputs]
tags: [iac, bicep, parameters, linter]
related: [infrastructure-as-code, bicep-deployments, bicep-modules, names-and-tags]
---
## Why you need it

> **Key idea:** one Bicep file describes the café's **whole** environment, with **parameters** for what differs.

Lesson 18.1 showed one resource in Bicep. A real file describes several resources, takes inputs
such as "dev" or "prod", and returns values such as the web app's address. This lesson writes the
café's first full file: the photo storage account, the App Service plan and the API's web app.

## The parts of a Bicep file

> **Key idea:** **parameters** come in, **variables** help, **resources** get deployed, **outputs** go out.

| Element | Keyword |
|---|---|
| Input values | `param` |
| Values computed in the file | `var` |
| Things to deploy | `resource` |
| Values returned | `output` |

Each resource has a **symbolic name** (such as `plan`) used inside the file, and a type with an
**API version**: `'Microsoft.Web/serverfarms@2025-03-01'`. Elements can appear in any order.

**Decorators** above a parameter add rules or documentation. Common ones are `@description`,
`@allowed`, `@minLength` and `@maxLength`, `@minValue` and `@maxValue`, and `@secure` for values
such as passwords, which then aren't logged.

## Try it

You need the Azure CLI. `az bicep install` adds the Bicep CLI; the Bicep extension for Visual
Studio Code adds completion and checks as you type. Create a folder `cafe-infra` with `main.bicep`
in three parts.

**Step 1. Parameters and variables.**

```bicep
// cafe-infra/main.bicep (part 1 of 3)
@description('Short environment name, used in resource names.')
@allowed(['dev', 'prod'])
param environment string

@description('Azure region for every resource.')
param location string = resourceGroup().location

@description('App Service plan SKU.')
param planSku string = 'F1'

var suffix = uniqueString(resourceGroup().id)
var tags = {
  environment: environment
  workload: 'cafe'
}
```

`environment` has no default, so every deployment must say which. `location` defaults to the
resource group's region. `uniqueString` returns a 13-character hash of its inputs: the same
resource group always gives the same value, so names stay stable between deployments.

**Step 2. The storage account.**

```bicep
// cafe-infra/main.bicep (part 2 of 3)
resource photos 'Microsoft.Storage/storageAccounts@2026-09-01' = {
  name: 'stcafe${environment}${take(suffix, 8)}'
  location: location
  tags: tags
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
  }
}
```

`take(suffix, 8)` keeps the name within the 24-character limit (lesson 4.4). The properties are
the same choices as lessons 9.3 and 9.5, now written down.

**Step 3. The plan, the web app and the outputs.**

```bicep
// cafe-infra/main.bicep (part 3 of 3)
resource plan 'Microsoft.Web/serverfarms@2025-03-01' = {
  name: 'asp-cafe-${environment}'
  location: location
  tags: tags
  sku: { name: planSku }
  kind: 'linux'
  properties: { reserved: true }
}

resource api 'Microsoft.Web/sites@2025-03-01' = {
  name: 'app-cafe-api-${environment}-${suffix}'
  location: location
  tags: tags
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'NODE|24-lts'
      appSettings: [{ name: 'PHOTOS_ACCOUNT', value: photos.name }]
    }
  }
}

output apiHostName string = api.properties.defaultHostName
```

`reserved: true` is how a plan is marked as Linux. `plan.id` and `photos.name` refer to other
resources by symbolic name, and Bicep works out the order: plan and storage account first, then
the web app. `linuxFxVersion` is the runtime in the form App Service stores it, with a pipe
instead of the CLI's colon; this file uses Node.js 24, the long-term-support line, and
`az webapp config show --query linuxFxVersion` shows the exact value of an app you made with the CLI
(lesson 7.2), if you'd rather match it.

## Build and lint

> **Key idea:** **build** and **lint** catch mistakes **before** anything reaches Azure.

```bash
# cafe-infra (Bash)
az bicep build --file main.bicep
az bicep lint --file main.bicep
```

`build` writes `main.json`, the ARM template, and reports errors and warnings. `lint` runs the
**linter**, a set of best-practice rules. Add a parameter that's never used, and lint says:

```text
main.bicep(12,7) : Warning no-unused-params: Parameter "shopName" is
declared but never used.
```

Bicep also checks property names and values against the resource type. A misspelled
`allowBlobPublicAcess` gives warning BCP089: the property "is not allowed", with "Did you mean
"allowBlobPublicAccess"?". And a name that's always too long gets BCP332; the first draft of this
file used `stcafephotos` plus the 13-character hash, 25 characters at least.

> **You might think:** "Warnings don't matter; the file still builds."
>
> **Actually:** a misspelled property is only a warning, yet the setting you meant never reaches
> Azure, or the deployment fails. Treat warnings as errors in the café's files.

## Common mistakes

- **Hard-coding names.** Use parameters and `uniqueString` so each environment differs.
- **Names over the limit.** Check lengths; `take()` trims the hash.
- **Old API versions.** Newer versions have newer properties; the editor suggests current ones.
- **Ignoring warnings.** A typo in a property name is only a warning.
- **Putting secrets in default values.** Use `@secure()` and pass them at deployment.

## Recap

- A Bicep file has parameters, variables, resources and outputs, in any order.
- Decorators such as `@allowed` and `@description` validate and document parameters.
- Symbolic names let resources refer to each other; Bicep orders the deployment.
- `uniqueString` gives stable, unique-enough names from the resource group's ID.
- `az bicep build` and `az bicep lint` catch errors and risky patterns before deployment.

**You now know how to write the café's resources in Bicep.** Next, lesson 18.3 deploys the file.
