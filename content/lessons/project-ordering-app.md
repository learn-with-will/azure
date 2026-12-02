---
slug: project-ordering-app
title: "Project: the café's ordering app on Azure"
topic: secrets-and-configuration
kind: build
summary: "Track 2 in one project: the API on App Service with a managed identity, PostgreSQL, Key Vault, photos in Blob Storage, a nightly function, a budget."
goal: "Build the café's ordering app from managed services with no secrets in code or settings, check every part, and delete it all cleanly, vault included."
requires: [azure-key-vault, managed-identities, function-apps, azure-database-for-postgresql]
api: ["az webapp identity assign", "az keyvault secret set", "az group delete"]
aliases: []
tags: [project, app-service, postgresql, key-vault, managed-identity, functions]
related: [azure-key-vault, managed-identities, web-apps, function-apps]
---
## What you'll build

The café's ordering app, built from the managed services of Track 2, with **no password or key** in
the code or the app's settings:

- The **API** on App Service (lesson 7.2) with a **managed identity** (lesson 13.4).
- The **orders** in Azure Database for PostgreSQL (lesson 10.2).
- The **database password** in Key Vault, as a Key Vault reference (lesson 14.1).
- The **menu photos** in Blob Storage, with account keys turned off (lessons 9.3 and 9.5).
- The **nightly report** as a timer function (lesson 8.2), reading the orders through the API.
- **Tags** and a **budget** (lessons 4.4 and 5.2), then one delete.

```flow
fn: Function | nightly report @amber
app: Web app | API, managed identity @primary
pg: PostgreSQL | orders @blue
kv: Key Vault | pg-password @green
st: Blob Storage | photos @blue
fn -> app: GET /orders
app -> pg: SQL
app -> kv: password
app -> st: photos
```

## Steps

You need the Azure CLI signed in to the development subscription (Cloud Shell works), and the
`cafe-api` folder from lesson 10.2, the `photos` folder from lesson 9.3 and the `cafe-report`
project from lesson 8.2. Permission to assign roles (Owner) is needed on the resource group.

**Step 1. Names and the resource group.** One suffix keeps every global name unique:

```bash
# cafe (Bash)
N=$RANDOM; RG=rg-cafe-orders; LOC=westeurope
PG=psql-cafe-$N; KV=kv-cafe-$N; ST=stcafephotos$N
APP=app-cafe-api-$N; FUNCAPP=func-cafe-report-$N; FST=stcafefunc$N
ME=$(az ad signed-in-user show --query id --output tsv)
MYIP=$(curl -s https://api.ipify.org)
read -s -p "Database password: " PGPW; echo
az group create --name $RG --location $LOC --tags environment=dev workload=cafe
```

**Step 2. The database.** As in lesson 10.2, open the firewall to your own address only, then load
the table:

```bash
# cafe (Bash)
az postgres flexible-server create --resource-group $RG --name $PG \
  --location $LOC --tier Burstable --sku-name Standard_B1ms \
  --storage-size 32 --version 18 --admin-user cafeadmin --admin-password "$PGPW" \
  --public-access $MYIP --tags environment=dev workload=cafe --yes
az postgres flexible-server db create --resource-group $RG --server-name $PG --name cafe
PGHOST=$PG.postgres.database.azure.com PGUSER=cafeadmin PGDATABASE=cafe \
  PGPASSWORD="$PGPW" PGSSLMODE=require psql -f cafe-api/schema.sql
```

**Step 3. The vault and the password.** Wait a few minutes after the role assignment before
setting the secret:

```bash
# cafe (Bash)
az keyvault create --name $KV --resource-group $RG --location $LOC \
  --tags environment=dev workload=cafe
KVID=$(az keyvault show --name $KV --query id --output tsv)
az role assignment create --role "Key Vault Secrets Officer" --assignee $ME --scope $KVID
az keyvault secret set --vault-name $KV --name pg-password --value "$PGPW" --output none
```

**Step 4. The photos, with keys turned off.**

```bash
# cafe (Bash)
az storage account create --name $ST --resource-group $RG --location $LOC \
  --sku Standard_LRS --allow-blob-public-access false \
  --allow-shared-key-access false --tags environment=dev workload=cafe
STID=$(az storage account show --name $ST --query id --output tsv)
az role assignment create --role "Storage Blob Data Contributor" --assignee $ME --scope $STID
az storage container create --account-name $ST --name photos --auth-mode login
az storage blob upload-batch --account-name $ST --destination photos \
  --source photos --pattern "*.jpg" --auth-mode login
```

**Step 5. The web app and its identity.** A Free plan, then the identity and its two roles, each on
one resource:

```bash
# cafe (Bash)
az appservice plan create --name asp-cafe --resource-group $RG --sku F1 --is-linux
az webapp create --name $APP --resource-group $RG --plan asp-cafe --runtime "NODE:26"
PRINCIPAL=$(az webapp identity assign --name $APP --resource-group $RG \
  --query principalId --output tsv)
for pair in "Key Vault Secrets User:$KVID" "Storage Blob Data Reader:$STID"; do
  az role assignment create --role "${pair%%:*}" --scope "${pair#*:}" \
    --assignee-object-id $PRINCIPAL --assignee-principal-type ServicePrincipal
done
```

**Step 6. The settings: names, not secrets.** `PGPASSWORD` is a Key Vault reference:

```bash
# cafe (Bash)
az webapp config appsettings set --name $APP --resource-group $RG --settings \
  PGHOST=$PG.postgres.database.azure.com PGUSER=cafeadmin PGDATABASE=cafe \
  PGSSLMODE=require PHOTOS_ACCOUNT=$ST SCM_DO_BUILD_DURING_DEPLOYMENT=true \
  "PGPASSWORD=@Microsoft.KeyVault(VaultName=$KV;SecretName=pg-password)"
```

**Step 7. Let the web app through the database firewall.** One rule per outbound address
(lesson 10.2):

```bash
# cafe (Bash)
IPS=$(az webapp show --name $APP --resource-group $RG \
  --query possibleOutboundIpAddresses --output tsv | tr ',' ' ')
for ip in $IPS; do
  az postgres flexible-server firewall-rule create --resource-group $RG \
    --server-name $PG --name app-${ip//./-} \
    --start-ip-address $ip --end-ip-address $ip --output none
done
```

**Step 8. Deploy the API.** Add `photos.js` from lesson 13.4 to `cafe-api`, run
`npm install @azure/identity @azure/storage-blob` there, and give `server.js` one more route, next
to the `/orders` routes:

```javascript
// cafe-api/server.js (new line; also add: const photos = require("./photos");)
if (req.method === "GET" && req.url === "/photos") return send(res, 200, await photos.listPhotos());
```

Then zip and deploy as in lesson 7.2, leaving out `node_modules`, since App Service installs the
packages:

```bash
# cafe (Bash)
(cd cafe-api && zip -r ../cafe-api.zip . -x "node_modules/*")
az webapp deploy --name $APP --resource-group $RG --src-path cafe-api.zip --type zip
```

**Step 9. The nightly report.** In `cafe-report`, replace the sample orders in `nightlyReport.js`
with a call to the API:

```javascript
// cafe-report/src/functions/nightlyReport.js
const { app } = require("@azure/functions");

app.timer("nightlyReport", {
  schedule: "0 0 22 * * *", // 22:00:00 UTC every day
  handler: async (timer, context) => {
    const res = await fetch(`${process.env.API_URL}/orders`);
    if (!res.ok) throw new Error(`Orders API answered ${res.status}`);
    const orders = await res.json();
    const items = orders.reduce((sum, o) => sum + o.qty, 0);
    context.log(`Nightly report: ${orders.length} orders, ${items} items`);
  },
});
```

Create the function app as in lesson 8.2, point it at the API and publish:

```bash
# cafe-report (Bash)
az storage account create --name $FST --resource-group $RG --location $LOC \
  --sku Standard_LRS --allow-blob-public-access false
az functionapp create --name $FUNCAPP --resource-group $RG --storage-account $FST \
  --flexconsumption-location $LOC --runtime node --runtime-version 24
HOST=$(az webapp show --name $APP --resource-group $RG --query defaultHostName --output tsv)
az functionapp config appsettings set --name $FUNCAPP --resource-group $RG \
  --settings API_URL=https://$HOST
func azure functionapp publish $FUNCAPP
```

**Step 10. A budget.** In the portal, open **Cost Management**, then **Budgets**, set the scope to
the resource group `rg-cafe-orders`, and add a monthly budget with an alert e-mail, as in lesson 5.2.

## Check your work

**The API answers.** The first request after a deployment can take a while:

```bash
# cafe (Bash)
curl https://$HOST/health
curl -X POST https://$HOST/orders -H "content-type: application/json" \
  -d '{"item":"tea","qty":3,"table":7}'
curl https://$HOST/orders
curl https://$HOST/photos
```

`/orders` lists the two sample orders and the new one, which proves the Key Vault reference and the
firewall rules work. `/photos` lists the photo names, which proves the identity's storage role.

**No secrets in the settings.**
`az webapp config appsettings list --name $APP --resource-group $RG --output table` shows
`PGPASSWORD` as the `@Microsoft.KeyVault(...)` text, not the password.

**The report runs.** Start it now instead of waiting for 22:00 UTC, with the function app's master
key:

```bash
# cafe-report (Bash)
FHOST=$(az functionapp show --name $FUNCAPP --resource-group $RG \
  --query defaultHostName --output tsv)
KEY=$(az functionapp keys list --name $FUNCAPP --resource-group $RG \
  --query masterKey --output tsv)
curl -X POST -H "x-functions-key: $KEY" -H "Content-Type: application/json" \
  -d '{}' https://$FHOST/admin/functions/nightlyReport
```

The request returns `202 Accepted`. The log line appears a few minutes later in the Application
Insights resource that `az functionapp create` added.

**If something fails:** a `500` with "database unavailable" from `/orders` usually means a missing
firewall rule or an unresolved Key Vault reference (a missing role, or one not yet in effect); a
`500` from `/photos` usually means the storage role hasn't taken effect yet (lesson 13.5).

**It's gone when you're done.** Delete the group, then purge the soft-deleted vault so its name is
free again:

```bash
# cafe (Bash)
az group delete --name $RG --yes
az keyvault purge --name $KV
```

## Recap

- The web app's managed identity reads the password from Key Vault and the photos from Blob
  Storage; no key or password is stored in the app.
- Each role sits on one resource: Key Vault Secrets User on the vault, Storage Blob Data Reader on
  the storage account.
- The database firewall allows only your address and the web app's outbound addresses.
- The timer function reads the orders through the API, not the database.
- One resource group and its tags make cost tracking and clean-up simple; a vault needs a purge.

**You've finished Track 2.** The café runs on managed services, with identities instead of secrets.
Track 3 takes it to production: monitoring, infrastructure as code, reliability and security.
