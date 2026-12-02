---
slug: project-cafe-in-production
title: "Project: the café in production"
topic: architecture
kind: build
summary: "Finish the café's production app: monitoring, a policy and a budget in Bicep, a GitHub workflow with OIDC and a slot swap, then a Well-Architected review."
goal: "Add monitoring and guardrails to production, deploy it through a pipeline with no stored passwords, check every part, and review it against the pillars."
requires: [project-production-infrastructure, deployment-workflows, alerts, azure-well-architected-framework]
api: ["az webapp deployment slot swap", "az lock create", "az rest"]
aliases: [cloud-architecture-capstone-solution-design]
tags: [project, bicep, production, github-actions, well-architected]
related: [project-production-infrastructure, deployment-workflows, azure-well-architected-framework, resource-locks]
---
## What you'll build

Lesson 23.3 deployed the café's production infrastructure from your own sign-in. This project
finishes the job and hands it to **GitHub Actions**:

- **Application Insights**, an action group and an alert on server errors (chapter 17).
- An **allowed-locations policy**, a **budget** and a **delete lock** (chapter 21 and lesson 5.2).
- An API that creates its own table, since nobody can reach the database from outside.
- A **GitHub workflow** that signs in with OIDC, deploys the Bicep files, then the API through the
  staging slot (chapter 19).
- A **Well-Architected review** of the finished app (lesson 23.1).

```flow
gh: GitHub Actions | OIDC, no secret @neutral
app: Web app + staging slot | VNet integration @primary
pe: Private endpoint @blue
pg: PostgreSQL | zone-redundant HA @blue
kv: Key Vault | pg-password @green
ai: Application Insights | alerts @amber
gh -> app: deploy, swap
app -> pe: SQL
pe -> pg
app -> kv: password
app -> ai: telemetry
```

## Steps

You need the `cafe-prod` folder and the password from lesson 23.3, the GitHub repository and the
production identity `id-cafe-github-prod` from lesson 19.3, and the `cafe-api` folder.

**Step 1. Monitoring.** A workspace, workspace-based Application Insights and an action group, as in
chapter 17:

```bicep
// cafe-prod/modules/monitoring.bicep
param location string
param tags object
param alertEmail string

resource logs 'Microsoft.OperationalInsights/workspaces@2025-07-01' = {
  name: 'log-cafe-prod', location: location, tags: tags
  properties: { sku: { name: 'PerGB2018' }, retentionInDays: 30 }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: 'appi-cafe-prod', location: location, tags: tags, kind: 'web'
  properties: { Application_Type: 'web', WorkspaceResourceId: logs.id }
}

resource owner 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: 'ag-cafe-owner', location: 'global', tags: tags
  properties: {
    groupShortName: 'cafeowner', enabled: true
    emailReceivers: [{ name: 'owner', emailAddress: alertEmail, useCommonAlertSchema: true }]
  }
}

output connectionString string = appi.properties.ConnectionString
output actionGroupId string = owner.id
```

And the alert from lesson 17.5: more than five server errors in five minutes.

```bicep
// cafe-prod/modules/alert.bicep
param tags object
param appId string
param actionGroupId string

resource errors 'Microsoft.Insights/metricAlerts@2026-01-01' = {
  name: 'alert-cafe-5xx', location: 'global', tags: tags
  properties: { severity: 2, enabled: true, scopes: [appId], evaluationFrequency: 'PT1M', windowSize: 'PT5M'
    criteria: { 'odata.type': 'Microsoft.Azure.Monitor.SingleResourceMultipleMetricCriteria'
      allOf: [{ name: '5xx', criterionType: 'StaticThresholdCriterion', metricName: 'Http5xx'
        operator: 'GreaterThan', threshold: 5, timeAggregation: 'Total' }] }
    actions: [{ actionGroupId: actionGroupId }] }
}
```

**Step 2. Guardrails.** The built-in **Allowed locations** policy from lesson 21.1, assigned to this
resource group, and a monthly budget:

```bicep
// cafe-prod/modules/governance.bicep
param location string
param budgetAmount int
param budgetStart string
param alertEmail string

var allowedLocations = 'e56962a6-4747-49cd-b67b-bf8b01975c4c'

resource onlyHere 'Microsoft.Authorization/policyAssignments@2025-03-01' = {
  name: 'cafe-allowed-locations'
  properties: {
    policyDefinitionId: tenantResourceId('Microsoft.Authorization/policyDefinitions', allowedLocations)
    parameters: { listOfAllowedLocations: { value: [location, 'global'] } }
  }
}

resource budget 'Microsoft.Consumption/budgets@2026-06-01' = {
  name: 'budget-cafe-prod'
  properties: {
    category: 'Cost', amount: budgetAmount, timeGrain: 'Monthly'
    timePeriod: { startDate: budgetStart }
    notifications: { actual80: { enabled: true, operator: 'GreaterThan', threshold: 80
      contactEmails: [alertEmail] } }
  }
}
```

**Step 3. Wire them in.** Add the new parameters and modules at the end of `main.bicep`:

```bicep
// cafe-prod/main.bicep (add at the end)
param alertEmail string
param budgetAmount int
param budgetStart string

module monitoring 'modules/monitoring.bicep' = {
  params: { location: location, tags: tags, alertEmail: alertEmail }
}
module alert 'modules/alert.bicep' = {
  params: { tags: tags, appId: api.outputs.id, actionGroupId: monitoring.outputs.actionGroupId }
}
module governance 'modules/governance.bicep' = {
  params: { location: location, budgetAmount: budgetAmount, budgetStart: budgetStart
    alertEmail: alertEmail }
}
```

In `appSettings`, add one line before `SCM_DO_BUILD_DURING_DEPLOYMENT`, so the app sends telemetry:

```bicep
// cafe-prod/main.bicep (add to appSettings)
  { name: 'APPLICATIONINSIGHTS_CONNECTION_STRING', value: monitoring.outputs.connectionString }
```

Set the budget's start to the first day of the current month, and the amount to what the café is
willing to spend, in its billing currency:

```bicep
// cafe-prod/main.prod.bicepparam
using 'main.bicep'

param alertEmail = 'owner@cornercafe.example'
param budgetAmount = 300
param budgetStart = '2027-01-01'
param pgPassword = readEnvironmentVariable('PG_PASSWORD')
```

**Step 4. The API creates its table.** Nobody can run `psql` against a database with no public
access, so the API creates the `orders` table when it starts. `CREATE TABLE IF NOT EXISTS` makes
that safe on every start. Add to `db.js`:

```javascript
// cafe-api/db.js (add before module.exports)
async function init() {
  await pool.query(`CREATE TABLE IF NOT EXISTS orders (
    id        integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    item      text    NOT NULL,
    qty       integer NOT NULL CHECK (qty > 0),
    table_no  integer NOT NULL,
    placed_at timestamptz NOT NULL DEFAULT now()
  )`);
}
```

Add `init` to `module.exports`, and in `server.js` wrap the existing `server.listen(...)` call in
`db.init().then(() => { ... })`, so the API listens only once the table exists. Run against an empty
PostgreSQL 18 database, `init` succeeded twice in a row, and an order inserted afterwards came back
as `{ id: 1, item: 'tea', qty: 3, table_no: 7 }`.

**Step 5. The pipeline's permissions.** Lesson 19.3 gave `id-cafe-github-prod` Contributor and Role
Based Access Control Administrator on `rg-cafe-prod`. Neither can create a policy assignment, so add
**Resource Policy Contributor**, then store lesson 23.3's password as an environment secret:

```bash
# Cloud Shell
PROD_ID=$(az identity show --name id-cafe-github-prod --resource-group rg-cafe-ops \
  --query principalId --output tsv)
az role assignment create --assignee-object-id $PROD_ID \
  --assignee-principal-type ServicePrincipal --role "Resource Policy Contributor" \
  --scope $(az group show --name rg-cafe-prod --query id --output tsv)
gh secret set PG_PASSWORD --env production
```

`gh secret set` without `--body` asks for the value, so it doesn't land in your shell history.

**Step 6. The production workflow.** It replaces the production job's call to `deploy.yml`:

```yaml
# cafe/.github/workflows/production.yml (part 1 of 2)
name: Deploy production
on:
  workflow_call:
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    env:
      RG: rg-cafe-prod
    steps:
      - uses: actions/checkout@v7
      - uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy the Bicep files
        env:
          PG_PASSWORD: ${{ secrets.PG_PASSWORD }}
        run: >
          az deployment group create --resource-group "$RG" --name cafe-prod
          --parameters cafe-prod/main.prod.bicepparam
```

```yaml
# cafe/.github/workflows/production.yml (part 2 of 2)
      - name: Refresh Key Vault references
        run: |
          APP=$(az deployment group show --resource-group "$RG" --name cafe-prod \
            --query properties.outputs.apiName.value --output tsv)
          echo "APP=$APP" >> "$GITHUB_ENV"
          APPID=$(az webapp show --resource-group "$RG" --name "$APP" --query id --output tsv)
          az rest --method post \
            --url "$APPID/config/configreferences/appsettings/refresh?api-version=2022-03-01"
      - name: Deploy the API to staging, then swap
        run: |
          (cd cafe-api && zip -r ../cafe-api.zip . -x "node_modules/*")
          az webapp deploy --resource-group "$RG" --name "$APP" --slot staging \
            --src-path cafe-api.zip --type zip
          az webapp deployment slot swap --resource-group "$RG" --name "$APP" --slot staging
```

The refresh matters: the app was created before its identity could read the vault, and App Service
otherwise fetches Key Vault references again only every 24 hours (lesson 14.1). In `cafe.yml`,
change the `production` job to `uses: ./.github/workflows/production.yml` with `secrets: inherit`,
and keep `needs: dev`.

**Step 7. Ship, then lock.** Commit and push; approve the production job when GitHub asks (lesson
19.3). Once it has succeeded, lock the group against deletion (lesson 21.2):

```bash
# Cloud Shell
az lock create --name lock-cafe-prod --lock-type CanNotDelete --resource-group rg-cafe-prod
```

## Check your work

**The app answers, and uses the database.** Get the host name from the deployment's output:

```bash
# Cloud Shell
HOST=$(az deployment group show --resource-group rg-cafe-prod --name cafe-prod \
  --query properties.outputs.apiHostName.value --output tsv)
curl https://$HOST/health
curl -X POST https://$HOST/orders -H "content-type: application/json" \
  -d '{"item":"latte","qty":2,"table":4}'
curl https://$HOST/orders
```

The order comes back, which proves VNet integration, the private endpoint, its DNS zone, the Key
Vault reference and the table created by `init`. After a few requests, Application Insights shows
them in **Transaction search**, with the database calls as dependencies on the **application map**
(lesson 17.4).

**The guardrails hold.** Try to create something in another region:

```bash
# Cloud Shell
az storage account create --name stcafetest$RANDOM --resource-group rg-cafe-prod \
  --location eastus --sku Standard_LRS
```

It fails with `RequestDisallowedByPolicy` (lesson 21.1). The budget is listed under **Cost
Management**, then **Budgets**, for the group, and `az lock list --resource-group rg-cafe-prod`
shows the lock.

**A second deploy is safe.** Push a small change, such as a new menu item. The workflow redeploys
the Bicep files with nothing to change, deploys to `staging` and swaps: customers never see a
half-started app (lesson 7.3).

**If something fails:** `/orders` returning a 500 usually means the Key Vault reference wasn't
resolved (run the workflow again) or the app can't resolve the private endpoint (check the DNS zone's
link to the VNet). A deployment refused for the policy assignment means step 5's role is missing;
one refused for the budget usually means its start date isn't the first of a month.

**A Well-Architected review.** Lesson 23.1's pillars, applied to what you built:

| Pillar | What the café has |
|---|---|
| Reliability | Zone-redundant plan and database; geo-backups |
| Security | No secrets in code; private database |
| Cost Optimization | Budget, tags, autoscale back to two |
| Operational Excellence | Bicep, pipeline, slots, alerts |
| Performance Efficiency | Autoscale for the rush |

And what's still open, which is normal for a small business:

- **Reliability:** everything runs in one region. A regional outage means restoring from
  geo-redundant backups into another region, with a longer RTO (lesson 22.4).
- **Security:** the web app itself is public. A web application firewall in front (lesson 12.1)
  would add protection; Defender for Cloud's recommendations (lesson 20.3) list what else to fix.
- **Cost:** a steady production database and plan qualify for reservations or a savings plan
  (lesson 21.3) once the café is sure of its size.
- **Performance:** a load test before the holiday rush would show whether six instances are enough.

Run the **Azure Well-Architected Review** on Microsoft Learn with these answers, and check **Azure
Advisor** a day after deploying: both turn this list into prioritized recommendations.

**When you're done,** remove the lock, then the group:

```bash
# Cloud Shell
az lock delete --name lock-cafe-prod --resource-group rg-cafe-prod
az group delete --name rg-cafe-prod --yes
```

With purge protection on, the deleted vault stays recoverable, and its name taken, for the 90-day
retention period, and nobody can purge it sooner. A new group with a different name gets new names
from `uniqueString`.

## Recap

- Monitoring, an alert, a policy and a budget join production as more Bicep modules.
- The API creates its own table, because nothing outside the VNet can reach the database.
- GitHub deploys with OIDC, refreshes the Key Vault references, and ships the API through a staging
  slot.
- A policy, a budget, a lock, alerts and tags keep production safe and visible.
- A Well-Architected review shows what's done and what to improve next.

**You've finished the course.** The café went from a server in the back office to a monitored,
secured, automated production app on Azure, and you know why each part is there.
