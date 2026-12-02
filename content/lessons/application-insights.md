---
slug: application-insights
title: "Application Insights"
topic: monitoring
kind: task
summary: "See inside the café API: Application Insights with the Microsoft OpenTelemetry Distro, requests, database calls, errors, and one order's trace."
goal: "Create an Application Insights resource, instrument the Node.js API with OpenTelemetry, and follow requests, dependencies and exceptions on the map and in KQL."
requires: [kql, web-apps, azure-database-for-postgresql]
api: ["@microsoft/opentelemetry", "APPLICATIONINSIGHTS_CONNECTION_STRING", "AppRequests"]
aliases: [application-insights-apm-and-distributed-tracing]
tags: [monitoring, application-insights, opentelemetry, tracing, nodejs]
related: [kql, alerts, log-analytics, azure-monitor]
---
## Why you need it

> **Key idea:** platform logs show **that** a request failed; Application Insights shows **why**, from inside the code.

The web server log from lesson 17.3 says `POST /orders` returned 500 at 12:41. It can't say which
database call was slow, what error the code threw, or how long each step took. That needs the
**code** to report what it's doing.

**Application Insights** is Azure Monitor's **application performance monitoring (APM)** feature.
Your app sends it **telemetry**: each incoming request, each call it makes to other services, and
each error. It uses **OpenTelemetry**, a vendor-neutral standard for collecting that data.

## What it records

> **Key idea:** a **request** comes in, **dependencies** go out, **exceptions** go wrong, all tied to one **operation**.

| Telemetry | Table |
|---|---|
| Request: `POST /orders` | `AppRequests` |
| Dependency: the SQL `INSERT` | `AppDependencies` |
| Exception: a recorded error | `AppExceptions` |

Everything that happens for one incoming request shares an **operation ID**, so you can follow a
single order from the request through the database call and back. That's **distributed tracing**.
A workspace-based Application Insights resource stores these tables in a Log Analytics workspace,
where KQL can query them.

```sequence
@steps
actor c: Customer's phone @neutral
actor a: Café API | Application Insights @primary
actor d: PostgreSQL @blue
c -> a: POST /orders
note a: one operation ID for all of it
a -> d: INSERT (dependency)
d -> a: id 42
a -> c: 201 Created
```

## Try it

You need the café API on App Service with PostgreSQL from lesson 10.2 (`RG`, `APP`, the `cafe-api`
folder) and the workspace from lesson 17.2 (`LAW`). For new Node.js apps Microsoft recommends the
**Microsoft OpenTelemetry Distro**, the npm package `@microsoft/opentelemetry`, which needs Node.js
22 or later.

**Step 1. The Application Insights resource, connected to the workspace.** The CLI may offer to
install its `application-insights` extension the first time:

```bash
# cafe-api (Bash)
az monitor app-insights component create --app appi-cafe-dev \
  --location westeurope --resource-group $RG --workspace $LAW
CONN=$(az monitor app-insights component show --app appi-cafe-dev \
  --resource-group $RG --query connectionString --output tsv)
```

**Step 2. Give the connection string to the app.** The **connection string** tells the code which
resource receives its telemetry. Microsoft recommends an environment variable for production:

```bash
# cafe-api (Bash)
az webapp config appsettings set --name $APP --resource-group $RG \
  --settings APPLICATIONINSIGHTS_CONNECTION_STRING="$CONN"
```

**Step 3. Instrument the code.** In `cafe-api`, run `npm install @microsoft/opentelemetry`, then
add this file:

```javascript
// cafe-api/telemetry.js
const { useMicrosoftOpenTelemetry } = require("@microsoft/opentelemetry");

useMicrosoftOpenTelemetry({
  azureMonitor: {
    azureMonitorExporterOptions: {
      connectionString: process.env.APPLICATIONINSIGHTS_CONNECTION_STRING,
    },
  },
});
```

Make it the **first line** of `server.js`, before `node:http` and `./db` are loaded, so the distro
can hook into them:

```javascript
// cafe-api/server.js (new first line)
require("./telemetry");
```

Deploy as in lesson 7.2. The distro instruments HTTP and PostgreSQL by default, so incoming
requests and the `pg` queries are recorded with no further code.

**Step 4. Make some traffic.** List and post a few orders with `curl`, as in lesson 10.2. Data
can take a few minutes to appear.

**Step 5. Look.** Open `appi-cafe-dev` in the portal:

- **Application map** shows the API as a node with a line to PostgreSQL; its details show
  failures and performance for each component and call.
- **Failures** and **Performance** list the operations with the most errors and the slowest
  durations; select a sample to open **End-to-end transaction details**: the request and its
  database call together.
- **Live metrics** shows requests as they happen.

**Step 6. The same data in KQL.** Failed requests, with the database calls they made:

```kusto
// log-cafe-dev (KQL)
AppRequests
| where Success == false
| project OperationId, Name, ResultCode, DurationMs
| join kind=inner (
    AppDependencies
    | project OperationId, Target, DependencySuccess = Success
  ) on OperationId
```

## What it costs and collects

> **Key idea:** telemetry is **data ingested**, so it's billed like other logs; the distro **samples** to limit it.

Application Insights data lands in the workspace and is charged like other logs (lesson 17.2). By
default the Node.js distro sends at most **five traces per second**, a form of **sampling**; quiet
apps like the café's stay well under that. Console output isn't collected by the distro by
default; the web app's console log (17.2) still has it.

> **You might think:** "Instrumenting means adding logging calls all through the code."
>
> **Actually:** the distro instruments common libraries automatically. A small file and one
> `require` gave the café's API its requests and database calls; custom code is for extra detail.

## Common mistakes

- **Loading telemetry too late.** It must run before the libraries it instruments.
- **Putting the connection string in code.** Use the app setting; it differs per environment.
- **One resource for dev and prod.** Use separate resources so test traffic doesn't hide real issues.
- **Expecting every request when traffic is high.** Sampling keeps a share; counts are estimated.
- **Initializing two distros.** Microsoft warns not to use both distros in the same app.

## Recap

- Application Insights is Azure Monitor's APM feature, based on OpenTelemetry.
- It records requests, dependencies and exceptions, linked by an operation ID.
- The connection string, in an app setting, says where telemetry goes.
- `@microsoft/opentelemetry`, loaded first, instruments HTTP and PostgreSQL automatically.
- The application map, failures view and transaction details show where time and errors come from.

**You now know how to see inside the café's API.** Next, lesson 17.5 turns these signals into
alerts that reach someone.
