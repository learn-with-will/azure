---
slug: project-production-infrastructure
title: "Project: the café's production infrastructure"
topic: architecture
kind: build
summary: "Describe the café's production environment in Bicep modules: a private database, Key Vault, a zone-redundant web app with a slot and autoscale."
goal: "Write production as Bicep modules, with a database reachable only through a private endpoint, then preview the deployment, run it and check it."
requires: [bicep-modules, private-endpoints, deployment-slots, autoscaling]
api: ["az deployment group what-if", "az deployment group create", "az webapp delete"]
aliases: []
tags: [project, bicep, production, private-endpoint, autoscale]
related: [project-cafe-in-production, project-ordering-app, bicep-modules, private-endpoints]
---
## What you'll build

Lesson 14.3 built the café's app by hand, in development. This project and the next build
**production** the way Track 3 taught: every resource in **Bicep**. This lesson writes and deploys
the infrastructure; lesson 23.4 adds monitoring and guardrails and hands it to the pipeline.

- A **VNet** with a private DNS zone (lessons 11.1 and 11.4).
- **PostgreSQL** with zone-redundant high availability and geo-redundant backups, reachable only
  through a **private endpoint** (lessons 10.4, 11.4 and 22.4).
- **Key Vault** with purge protection, holding the database password (lesson 14.1).
- A **web app** on a zone-redundant Premium plan, with VNet integration, a **staging slot** and
  **autoscale** for the lunch rush (lessons 7.3, 22.1 and 22.2).
- **Managed identities** for the app and its slot, allowed to read the vault and the photos (lesson
  13.4).

A production environment like this costs real money every hour it runs, mostly for the Premium plan
and the General Purpose database with high availability. Finish lesson 23.4 soon after this one, and
delete it all at the end.

## Steps

You need the resource group `rg-cafe-prod` from lesson 19.3 and the `cafe-infra/modules` folder
from lesson 18.4. The new files go in a folder `cafe-prod`, next to `cafe-infra`, so the development
setup keeps working.

**Step 1. Make room.** Lesson 19.3's pipeline deployed the development-shaped app into
`rg-cafe-prod`, with the same names this project uses. Delete that web app; `az webapp delete` also
deletes its plan once it's empty, unless you add `--keep-empty-plan`:

```bash
# Cloud Shell
APP=$(az webapp list --resource-group rg-cafe-prod --query "[0].name" --output tsv)
az webapp delete --resource-group rg-cafe-prod --name $APP
```

Keep the storage account: the new files describe it with the same name and settings, so its photos
stay. Copy `photos.bicep` from `cafe-infra/modules` into `cafe-prod/modules`, unchanged.

**Step 2. The network.** One subnet for the web app's VNet integration, delegated to App Service, and
one for the private endpoint; the DNS zone is linked so the app resolves the database privately:

```bicep
// cafe-prod/modules/network.bicep
param location string
param tags object

resource vnet 'Microsoft.Network/virtualNetworks@2025-05-01' = {
  name: 'vnet-cafe-prod', location: location, tags: tags
  properties: {
    addressSpace: { addressPrefixes: ['10.20.0.0/16'] }
    subnets: [
      { name: 'snet-app', properties: { addressPrefix: '10.20.1.0/24', defaultOutboundAccess: false
          delegations: [{ name: 'web', properties: { serviceName: 'Microsoft.Web/serverFarms' } }] } }
      { name: 'snet-data', properties: { addressPrefix: '10.20.3.0/24', defaultOutboundAccess: false } }
    ]
  }
}
resource zone 'Microsoft.Network/privateDnsZones@2024-06-01' = {
  name: 'privatelink.postgres.database.azure.com', location: 'global', tags: tags
}
resource link 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2024-06-01' = {
  parent: zone, name: 'link-cafe-prod', location: 'global'
  properties: { virtualNetwork: { id: vnet.id }, registrationEnabled: false }
}
output appSubnetId string = vnet.properties.subnets[0].id
output dataSubnetId string = vnet.properties.subnets[1].id
output zoneId string = zone.id
```

**Step 3. The database, closed to the internet.** General Purpose, because zone-redundant high
availability needs it; 14 days of backups, copied to another region:

```bicep
// cafe-prod/modules/database.bicep
param name string
param location string
param tags object
@secure()
param adminPassword string

resource pg 'Microsoft.DBforPostgreSQL/flexibleServers@2025-08-01' = {
  name: name, location: location, tags: tags
  sku: { name: 'Standard_D2ds_v5', tier: 'GeneralPurpose' }
  properties: {
    version: '18'
    administratorLogin: 'cafeadmin'
    administratorLoginPassword: adminPassword
    storage: { storageSizeGB: 32 }
    backup: { backupRetentionDays: 14, geoRedundantBackup: 'Enabled' }
    highAvailability: { mode: 'ZoneRedundant' }
    network: { publicNetworkAccess: 'Disabled' }
  }
}
resource db 'Microsoft.DBforPostgreSQL/flexibleServers/databases@2025-08-01' = {
  parent: pg, name: 'cafe'
}
output id string = pg.id
output host string = pg.properties.fullyQualifiedDomainName
```

Geo-redundant backup can only be chosen when a server is created (lesson 10.4), one more reason to
describe it in a file from the start. The private endpoint, as in lesson 11.4:

```bicep
// cafe-prod/modules/private-endpoint.bicep
param location string
param tags object
param serverId string
param subnetId string
param zoneId string

resource pe 'Microsoft.Network/privateEndpoints@2025-05-01' = {
  name: 'pe-cafe-pg', location: location, tags: tags
  properties: {
    subnet: { id: subnetId }
    privateLinkServiceConnections: [
      { name: 'pg', properties: { privateLinkServiceId: serverId, groupIds: ['postgresqlServer'] } }
    ]
  }
}

resource dns 'Microsoft.Network/privateEndpoints/privateDnsZoneGroups@2025-05-01' = {
  parent: pe, name: 'default'
  properties: { privateDnsZoneConfigs: [{ name: 'pg', properties: { privateDnsZoneId: zoneId } }] }
}
```

**Step 4. The vault, and who may read what.** Purge protection is on, as lesson 14.1 advised for
production:

```bicep
// cafe-prod/modules/vault.bicep
param name string
param location string
param tags object
@secure()
param pgPassword string

resource kv 'Microsoft.KeyVault/vaults@2025-05-01' = {
  name: name, location: location, tags: tags
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enablePurgeProtection: true
  }
}

resource secret 'Microsoft.KeyVault/vaults/secrets@2025-05-01' = {
  parent: kv, name: 'pg-password', properties: { value: pgPassword }
}

output name string = kv.name
```

Two identities need two roles each: **Key Vault Secrets User** on the vault and **Storage Blob Data
Reader** on the photos. A `for` expression creates one role assignment per identity:

```bicep
// cafe-prod/modules/readers.bicep
param vaultName string
param accountName string
param principalIds array

var secretsUser = '4633458b-17de-408a-b874-0445c86b69e6'
var blobDataReader = '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1'

resource kv 'Microsoft.KeyVault/vaults@2025-05-01' existing = { name: vaultName }
resource photos 'Microsoft.Storage/storageAccounts@2026-09-01' existing = { name: accountName }

resource secrets 'Microsoft.Authorization/roleAssignments@2022-04-01' = [for id in principalIds: {
  name: guid(kv.id, id, secretsUser), scope: kv
  properties: { principalId: id, principalType: 'ServicePrincipal'
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', secretsUser) }
}]
resource blobs 'Microsoft.Authorization/roleAssignments@2022-04-01' = [for id in principalIds: {
  name: guid(photos.id, id, blobDataReader), scope: photos
  properties: { principalId: id, principalType: 'ServicePrincipal'
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', blobDataReader) }
}]
```

**Step 5. The web app.** A Premium v3 plan, because zone redundancy needs Premium v2 to v4 and at
least two instances; VNet integration needs a subnet and a Basic tier or higher:

```bicep
// cafe-prod/modules/api.bicep
param name string
param location string
param tags object
param subnetId string
param appSettings array

resource plan 'Microsoft.Web/serverfarms@2025-03-01' = {
  name: 'asp-${name}', location: location, tags: tags
  sku: { name: 'P0v3', capacity: 2 }, kind: 'linux'
  properties: { reserved: true, zoneRedundant: true }
}
resource api 'Microsoft.Web/sites@2025-03-01' = {
  name: name, location: location, tags: tags
  identity: { type: 'SystemAssigned' }
  properties: {
    serverFarmId: plan.id, httpsOnly: true, virtualNetworkSubnetId: subnetId
    siteConfig: { linuxFxVersion: 'NODE|24-lts', appSettings: appSettings, minTlsVersion: '1.2' }
  }
}
output id string = api.id
output name string = api.name
output hostName string = api.properties.defaultHostName
output planId string = plan.id
output principalId string = api.identity.principalId
```

The app routes only private traffic into the VNet, which is all the database needs; Microsoft notes
that private zones linked to the VNet are used automatically. The staging slot gets the same
settings and an identity of its own:

```bicep
// cafe-prod/modules/slot.bicep
param appName string
param location string
param tags object
param subnetId string
param appSettings array

resource api 'Microsoft.Web/sites@2025-03-01' existing = { name: appName }

resource staging 'Microsoft.Web/sites/slots@2025-03-01' = {
  parent: api, name: 'staging', location: location, tags: tags
  identity: { type: 'SystemAssigned' }
  properties: {
    serverFarmId: api.properties.serverFarmId, httpsOnly: true, virtualNetworkSubnetId: subnetId
    siteConfig: { linuxFxVersion: 'NODE|24-lts', appSettings: appSettings, minTlsVersion: '1.2' }
  }
}

output principalId string = staging.identity.principalId
```

Autoscale with lesson 22.2's rules: out by one above 70 % CPU, in by one below 30 %, both averaged
over 10 minutes, and a longer wait after scaling in:

```bicep
// cafe-prod/modules/scaling.bicep
param location string
param tags object
param planId string

var cpu = { metricName: 'CpuPercentage', metricResourceUri: planId, timeGrain: 'PT1M'
  statistic: 'Average', timeWindow: 'PT10M', timeAggregation: 'Average' }

resource lunch 'Microsoft.Insights/autoscalesettings@2022-10-01' = {
  name: 'autoscale-cafe-prod', location: location, tags: tags
  properties: {
    enabled: true, targetResourceUri: planId
    profiles: [{ name: 'default', capacity: { minimum: '2', maximum: '6', default: '2' }
      rules: [
        { metricTrigger: union(cpu, { operator: 'GreaterThan', threshold: 70 })
          scaleAction: { direction: 'Increase', type: 'ChangeCount', value: '1', cooldown: 'PT5M' } }
        { metricTrigger: union(cpu, { operator: 'LessThan', threshold: 30 })
          scaleAction: { direction: 'Decrease', type: 'ChangeCount', value: '1', cooldown: 'PT10M' } }
      ] }]
  }
}
```

**Step 6. The main file** wires the modules together. Names come from `uniqueString`, as in lesson
18.2, so the web app and storage account keep the names lesson 19.3 gave them:

```bicep
// cafe-prod/main.bicep (part 1 of 3)
param location string = resourceGroup().location
@secure()
param pgPassword string

var suffix = uniqueString(resourceGroup().id)
var tags = { environment: 'prod', workload: 'cafe' }
var kvName = 'kv-cafe-${take(suffix, 8)}'

module network 'modules/network.bicep' = { params: { location: location, tags: tags } }
module database 'modules/database.bicep' = {
  params: { name: 'psql-cafe-${suffix}', location: location, tags: tags, adminPassword: pgPassword }
}
module privateLink 'modules/private-endpoint.bicep' = {
  params: { location: location, tags: tags, serverId: database.outputs.id
    subnetId: network.outputs.dataSubnetId, zoneId: network.outputs.zoneId }
}
module vault 'modules/vault.bicep' = {
  params: { name: kvName, location: location, tags: tags, pgPassword: pgPassword }
}
module photos 'modules/photos.bicep' = {
  params: { name: 'stcafeprod${take(suffix, 8)}', location: location, tags: tags }
}
```

The settings name the vault and the secret, never the password:

```bicep
// cafe-prod/main.bicep (part 2 of 3)
var appSettings = [
  { name: 'PGHOST', value: database.outputs.host }
  { name: 'PGUSER', value: 'cafeadmin' }
  { name: 'PGDATABASE', value: 'cafe' }
  { name: 'PGSSLMODE', value: 'require' }
  { name: 'PGPASSWORD', value: '@Microsoft.KeyVault(VaultName=${kvName};SecretName=pg-password)' }
  { name: 'PHOTOS_ACCOUNT', value: photos.outputs.name }
  { name: 'SCM_DO_BUILD_DURING_DEPLOYMENT', value: 'true' }
]
module api 'modules/api.bicep' = {
  params: { name: 'app-cafe-api-prod-${suffix}', location: location, tags: tags
    subnetId: network.outputs.appSubnetId, appSettings: appSettings }
}
module staging 'modules/slot.bicep' = {
  params: { appName: api.outputs.name, location: location, tags: tags
    subnetId: network.outputs.appSubnetId, appSettings: appSettings }
}
```

```bicep
// cafe-prod/main.bicep (part 3 of 3)
module readers 'modules/readers.bicep' = {
  params: { vaultName: vault.outputs.name, accountName: photos.outputs.name
    principalIds: [api.outputs.principalId, staging.outputs.principalId] }
}
module scaling 'modules/scaling.bicep' = {
  params: { location: location, tags: tags, planId: api.outputs.planId }
}
output apiName string = api.outputs.name
output apiHostName string = api.outputs.hostName
```

The password never appears in a file: the parameter file reads it from an environment variable.

```bicep
// cafe-prod/main.prod.bicepparam
using 'main.bicep'

param pgPassword = readEnvironmentVariable('PG_PASSWORD')
```

`az bicep build --file main.bicep` and `az bicep build-params --file main.prod.bicepparam` should
both finish with no errors and no linter warnings.

**Step 7. Preview, then deploy.** Choose a strong database password and keep it in your password
manager; lesson 23.4 gives the same one to the pipeline. `read -s` keeps it off the screen and out of
your shell history:

```bash
# cafe (Bash)
read -s -p "Database password: " PG_PASSWORD; echo; export PG_PASSWORD
az deployment group what-if --resource-group rg-cafe-prod \
  --parameters cafe-prod/main.prod.bicepparam
az deployment group create --resource-group rg-cafe-prod --name cafe-prod \
  --parameters cafe-prod/main.prod.bicepparam
```

What-if should list the new resources as **Create** and the storage account as **Modify** or
**NoChange**, nothing as **Delete**. The deployment takes a while: high availability and the
private endpoint are the slowest parts.

## Check your work

**The deployment succeeded, and the database is private:**

```bash
# Cloud Shell
az deployment group show --resource-group rg-cafe-prod --name cafe-prod \
  --query properties.outputs --output json
PG=$(az postgres flexible-server list --resource-group rg-cafe-prod --query "[0].name" --output tsv)
az postgres flexible-server show --resource-group rg-cafe-prod --name $PG --query network
```

The outputs give the web app's name and host name; the network block shows public network access as
`Disabled`. No code is deployed yet, so the web app's address shows App Service's default page.

**The zones and the scaling are set.** In the portal, the plan shows zone redundancy and two
instances, and **Scale out** shows the rule-based autoscale with a minimum of two.

**A second preview changes nothing.** Run the what-if command again: the resources show as
**NoChange** or with only harmless differences, because the files and Azure agree.

**If something fails:** a deployment refused for zone redundancy usually means the region doesn't
offer it for that service; use a region with availability zones (lesson 22.1). One refused for the
web app's name usually means step 1's delete hasn't finished.

## Recap

- Production is described in Bicep modules: network, database, private endpoint, vault, readers,
  web app, slot and autoscale.
- The database has no public access; the app reaches it through VNet integration and a private
  endpoint resolved by a linked DNS zone.
- The password goes into Key Vault from an environment variable, never into a file.
- One `for` expression gives both identities the roles they need.
- What-if previews the deployment; running it twice changes nothing.

**You now have the café's production infrastructure.** Next, lesson 23.4 adds monitoring and
guardrails and lets GitHub ship the API.
