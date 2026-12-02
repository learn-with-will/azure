---
slug: function-apps
title: "Function apps"
topic: azure-functions
kind: task
summary: "The café's function app with Core Tools and the Node.js v4 model: an HTTP menu and a nightly timer, run locally with Azurite, published to Flex Consumption."
goal: "Create a Node.js function project with Core Tools, run HTTP and timer functions locally against Azurite, and publish them to a Flex Consumption function app."
requires: [azure-functions, web-apps]
api: ["func init", "func start", "az functionapp create"]
aliases: [creating-functions-with-azure-cli]
tags: [azure-functions, core-tools, azurite, nodejs, flex-consumption, azure-cli]
related: [azure-functions, functions-hosting-plans, storage-accounts, web-apps]
---
## Why you need it

> **Key idea:** build and test functions **on your computer**, then publish the **same project** to Azure.

Lesson 8.1 showed what functions are. This lesson builds the café's function app for real: a menu
function you call over HTTP and the **nightly sales report** on a timer. You run both locally first,
where a mistake costs nothing and the log is right in front of you, then publish to Azure.

Three tools do the work:

- **Azure Functions Core Tools** (`func`): creates projects and functions, runs them locally, and
  publishes them.
- **Azurite**: Microsoft's local emulator for Azure Storage. Functions need a storage account even
  locally, and Azurite stands in for it.
- The **Azure CLI**, to create the function app in Azure.

## Try it

You need Node.js 24 on your computer. Microsoft recommends Node.js 24 for new Functions apps; 22
is also supported, and 26 is in preview on Linux. Install the two tools with npm:

```bash
# any folder (Bash)
npm i -g azure-functions-core-tools@4 --unsafe-perm true
npm install -g azurite
```

Microsoft also documents Homebrew on macOS and APT on Ubuntu for Core Tools.

**Step 1. Create the project.** `func init` writes `package.json`, `host.json` and
`local.settings.json`, then runs `npm install`:

```bash
# any folder (Bash)
func init cafe-report --worker-runtime node --language javascript
cd cafe-report
func new --name menu --template "HTTP trigger" --authlevel anonymous
func new --name nightlyReport --template "Timer trigger"
```

`func new` adds one file per function in `src/functions`. That's the **v4 programming model**: each
file registers its function in code.

**Step 2. Write the menu function.** Replace `src/functions/menu.js`:

```javascript
// cafe-report/src/functions/menu.js
const { app } = require("@azure/functions");

const menu = [
  { id: "latte", name: "Latte", price: 3.5 },
  { id: "scone", name: "Scone", price: 2.8 },
  { id: "tea", name: "Tea", price: 2.2 },
];

app.http("menu", {
  methods: ["GET"],
  authLevel: "anonymous",
  handler: async (request, context) => {
    context.log(`Menu requested from ${request.url}`);
    return { jsonBody: { shop: process.env.SHOP_NAME || "Corner Café", items: menu } };
  },
});
```

`authLevel: "anonymous"` means no key is needed to call it, which suits a public menu.

**Step 3. Write the nightly report.** Replace `src/functions/nightlyReport.js`. The orders are made
up for now; lesson 10.2 reads real ones from the database:

```javascript
// cafe-report/src/functions/nightlyReport.js
const { app } = require("@azure/functions");

app.timer("nightlyReport", {
  schedule: "0 0 22 * * *", // 22:00:00 UTC every day
  handler: async (timer, context) => {
    const orders = [{ total: 7.0 }, { total: 3.5 }, { total: 5.0 }];
    const sales = orders.reduce((sum, o) => sum + o.total, 0);
    context.log(`Nightly report: ${orders.length} orders, sales ${sales.toFixed(2)}`);
    if (timer.isPastDue) context.log("The timer was late this time.");
  },
});
```

The **schedule** is an NCRONTAB expression with six fields: second, minute, hour, day, month, day
of week. `0 0 22 * * *` means 22:00:00 every day. Times are UTC; on the Flex Consumption plan
Microsoft doesn't support changing the time zone. `isPastDue` is true when a run is later than
scheduled, for example after a restart.

**Step 4. Start Azurite.** In a second terminal, keep it running:

```bash
# second terminal (Bash)
azurite --silent --location ~/azurite
```

`local.settings.json` already sets `AzureWebJobsStorage` to `UseDevelopmentStorage=true`, which
means "use the local emulator".

**Step 5. Run the functions.**

```bash
# cafe-report (Bash)
func start
```

Core Tools lists what it found:

```text
Functions:

	menu: [GET] http://localhost:7071/api/menu

	nightlyReport: timerTrigger
```

**Step 6. Call them.** In a third terminal, call the menu, then run the timer function now through
Core Tools' admin endpoint instead of waiting until 22:00:

```bash
# any folder (Bash)
curl http://localhost:7071/api/menu
curl -X POST -H "Content-Type: application/json" -d '{}' \
  http://localhost:7071/admin/functions/nightlyReport
```

The first prints the menu as JSON. The second returns `202 Accepted`, and the `func start` terminal
shows `Nightly report: 3 orders, sales 15.50`. Stop both terminals with **Ctrl+C**.

**Step 7. Create the function app in Azure.** A function app needs a storage account of its own.
`--flexconsumption-location` creates it on the Flex Consumption plan (lesson 8.3):

```bash
# cafe-report (Bash)
RG=rg-cafe-dev
ST=stcafefunc$RANDOM
FUNCAPP=func-cafe-report-$RANDOM
az group create --name $RG --location westeurope --tags environment=dev workload=cafe
az storage account create --name $ST --resource-group $RG --location westeurope \
  --sku Standard_LRS --allow-blob-public-access false
az functionapp create --name $FUNCAPP --resource-group $RG --storage-account $ST \
  --flexconsumption-location westeurope --runtime node --runtime-version 24
```

`az functionapp list-flexconsumption-locations` lists the regions that offer the plan.

**Step 8. Publish and call it.**

```bash
# cafe-report (Bash)
func azure functionapp publish $FUNCAPP
HOST=$(az functionapp show --name $FUNCAPP --resource-group $RG \
  --query defaultHostName --output tsv)
curl https://$HOST/api/menu
```

`func azure functionapp publish` zips the project and deploys it. The menu comes back from Azure,
and the timer function now runs at 22:00 UTC every night.

**Step 9. Clean up** when you're done with the chapter: `az group delete --name $RG --yes --no-wait`.

## What's in the project

> **Key idea:** three small files tell the Functions host **what to load** and **how**.

`func init` created these files, and each has one job:

| File | What it does |
|---|---|
| `package.json` | Dependencies and `main` |
| `host.json` | Settings for the host |
| `local.settings.json` | Local app settings |

`package.json` lists the `@azure/functions` package, and its `main` field is
`src/functions/*.js`.

The `main` field is how the host finds your functions: every file it matches is loaded, and each
`app.http` or `app.timer` call registers one function. A file that isn't matched is never loaded,
so its function silently doesn't exist.

`host.json` also names an **extension bundle**. Microsoft describes bundles as a versioned set of
compatible binding extensions, so the queue and blob bindings from lesson 8.1 work without
installing anything else.

## local.settings.json

> **Key idea:** **local settings** are for your computer; the function app in Azure has its own.

`local.settings.json` holds the app settings used by `func start`, such as `AzureWebJobsStorage`.
`func init` lists it in `.gitignore` and `.funcignore`, so it's neither committed nor published.
`func azure functionapp publish --publish-local-settings` copies its values to the function app if
you want that. In Azure, set settings on the function app with
`az functionapp config appsettings set`, exactly as for a web app.

## Common mistakes

- **Running `func start` without Azurite.** Timer and queue triggers need storage; start Azurite
  first.
- **Reading the schedule as local time.** It's UTC, and Flex Consumption can't change that.
- **Miscounting the fields.** The six-field form starts with **seconds**: `0 0 22 * * *` is 22:00.
  Functions also accepts five fields, so check which form you're reading.
- **Expecting local settings in Azure.** Set them on the function app.
- **Leaving the HTTP function anonymous when it shouldn't be.** Use `function` auth level for
  anything private.

## Recap

- Core Tools creates (`func init`, `func new`), runs (`func start`) and publishes function projects.
- The Node.js v4 model registers functions in code: `app.http`, `app.timer`, `app.storageQueue`.
- Azurite emulates Azure Storage locally; `UseDevelopmentStorage=true` points at it.
- Timer schedules are six-field NCRONTAB expressions in UTC; the admin endpoint runs one on demand.
- `az functionapp create --flexconsumption-location` creates a Flex Consumption app;
  `func azure functionapp publish` deploys to it.

**You now know how to build and publish a function app.** Next, lesson 8.3 compares the hosting
plans and explains cold starts.
