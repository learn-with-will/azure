---
slug: bicep-modules
title: "Bicep modules"
topic: infrastructure-as-code
kind: task
summary: "Split the café's Bicep into modules for photos, the API and its role assignment; share modules through a registry; reuse Microsoft's Azure Verified Modules."
goal: "Write and call Bicep modules with parameters and outputs, assign a role in Bicep, and reference modules from a private registry or Azure Verified Modules."
requires: [bicep-deployments, managed-identities]
api: ["module", "az bicep publish", "br/public:avm/..."]
aliases: [bicep-modules-and-reusable-infrastructure]
tags: [iac, bicep, modules, azure-verified-modules]
related: [bicep-files, bicep-deployments, project-ordering-app, azure-container-registry]
---
## Why you need it

> **Key idea:** a **module** is a Bicep file that another Bicep file **calls**, like a function.

The café's `main.bicep` will grow: the database, the vault, role assignments, monitoring. One long
file is hard to review, and the café's next project would copy half of it. **Modules** split a
deployment into files with a clear job each, and let several projects reuse them.

## How modules work

> **Key idea:** a module takes **parameters** and returns **outputs**; the caller wires them together.

Any Bicep file can be a module. The caller uses the `module` keyword with a path and passes values
to the module's parameters; the module's `output` values come back as `<name>.outputs.<output>`.
Microsoft notes that modules are combined into **one ARM template** with nested deployments, so a
deployment is still a single unit.

The café's layout:

```text
cafe-infra/
  main.bicep
  main.dev.bicepparam
  modules/
    photos.bicep          storage account
    api.bicep             plan + web app with a managed identity
    photos-reader.bicep   role assignment for the app
```

## Try it

You need the `cafe-infra` folder from lessons 18.2 and 18.3.

**Step 1. The photos module.** The storage account from lesson 18.2, with its name passed in:

```bicep
// cafe-infra/modules/photos.bicep
@description('Storage account name, unique across Azure.')
param name string
param location string
param tags object

resource photos 'Microsoft.Storage/storageAccounts@2026-09-01' = {
  name: name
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

output name string = photos.name
output id string = photos.id
```

**Step 2. The API module.** The plan and web app, now with a system-assigned identity (lesson 13.4):

```bicep
// cafe-infra/modules/api.bicep
param name string
param location string
param tags object
param planSku string
param appSettings array

resource plan 'Microsoft.Web/serverfarms@2025-03-01' = {
  name: 'asp-${name}', location: location, tags: tags
  sku: { name: planSku }, kind: 'linux', properties: { reserved: true }
}

resource api 'Microsoft.Web/sites@2025-03-01' = {
  name: name, location: location, tags: tags
  identity: { type: 'SystemAssigned' }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: { linuxFxVersion: 'NODE|24-lts', appSettings: appSettings }
  }
}

output principalId string = api.identity.principalId
output hostName string = api.properties.defaultHostName
```

**Step 3. The role assignment.** In lesson 14.3 this was `az role assignment create`. In Bicep, a
role assignment is a resource too:

```bicep
// cafe-infra/modules/photos-reader.bicep
param accountName string
param principalId string

var blobDataReader = '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1'

resource photos 'Microsoft.Storage/storageAccounts@2026-09-01' existing = {
  name: accountName
}

resource canRead 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(photos.id, principalId, blobDataReader)
  scope: photos
  properties: {
    principalId: principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', blobDataReader)
  }
}
```

`existing` refers to a resource without deploying it. The GUID is the built-in **Storage Blob Data
Reader** role's ID, from Microsoft's list of built-in roles. `guid(...)` makes the assignment's name
from its inputs, so redeploying finds the same assignment instead of adding another.

**Step 4. The new main file.** It only wires the modules together:

```bicep
// cafe-infra/main.bicep
@allowed(['dev', 'prod'])
param environment string
param location string = resourceGroup().location
param planSku string = 'F1'

var suffix = uniqueString(resourceGroup().id)
var tags = { environment: environment, workload: 'cafe' }

module photos 'modules/photos.bicep' = {
  params: { name: 'stcafe${environment}${take(suffix, 8)}', location: location, tags: tags }
}

module api 'modules/api.bicep' = {
  params: {
    name: 'app-cafe-api-${environment}-${suffix}', location: location, tags: tags
    planSku: planSku, appSettings: [{ name: 'PHOTOS_ACCOUNT', value: photos.outputs.name }]
  }
}

module reader 'modules/photos-reader.bicep' = {
  params: { accountName: photos.outputs.name, principalId: api.outputs.principalId }
}

output apiHostName string = api.outputs.hostName
```

Using `photos.outputs.name` and `api.outputs.principalId` tells Bicep the order: photos and API
first, then the role assignment. A module's `name` property is optional; without it, Bicep
generates a unique name for the nested deployment. Deploy exactly as in lesson 18.3.

## Sharing modules

> **Key idea:** modules can come from a **local path**, a **private registry** or Microsoft's **public** one.

**A private registry.** The café can publish modules to its Azure Container Registry (lesson 15.2)
and reference them with `br:`:

```bash
# cafe-infra (Bash)
az bicep publish --file modules/photos.bicep \
  --target br:<registry>.azurecr.io/bicep/modules/photos:v1
```

Publishing needs permission to push to the registry; deploying needs permission to pull. **Template
specs** are the alternative Microsoft offers, and also work for teams that use JSON templates.

**Azure Verified Modules (AVM).** Microsoft's public registry, alias `br/public`, holds modules that
Microsoft employees build and own, aligned with the Well-Architected Framework. Other modules have
been retired from it.

```bicep
// cafe-infra/modules/photos-avm.bicep
param name string
param location string = resourceGroup().location

module photos 'br/public:avm/res/storage/storage-account:0.33.3' = {
  params: {
    name: name
    location: location
    skuName: 'Standard_LRS'
    kind: 'StorageV2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
  }
}

output id string = photos.outputs.resourceId
```

The tag after the colon is the module's version; pinning it means an update never surprises you.

> **You might think:** "A module is just copy and paste with extra steps."
>
> **Actually:** a module has a contract, its parameters and outputs, and one copy to fix. Change
> `photos.bicep` once, and every project that uses it gets the fix on its next deployment.

## Common mistakes

- **One module per resource for everything.** Group resources that change together.
- **Random role assignment names.** A redeploy then tries to add a duplicate; use `guid()`.
- **Unpinned versions.** Always give a registry module a version tag.
- **Passing secrets through outputs.** The linter warns; outputs are visible in deployment history.

## Recap

- A module is a Bicep file called with `module`, taking parameters and returning outputs.
- Module outputs set the deployment order; modules compile into one template.
- Role assignments are resources; `guid()` keeps their names stable.
- Private modules go to a container registry with `az bicep publish` and are referenced with `br:`.
- Azure Verified Modules are Microsoft's public, versioned modules under `br/public:avm/...`.

**You now know how to build the café's infrastructure from reusable pieces.** Next, chapter 19
deploys it automatically from GitHub.
