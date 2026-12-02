---
slug: log-analytics
title: "Log Analytics"
topic: monitoring
kind: task
summary: "Give the café's logs a home: a Log Analytics workspace, diagnostic settings that send the web app's logs and the activity log there, tables, retention and cost."
goal: "Create a Log Analytics workspace, send resource logs to it with a diagnostic setting, export the activity log, and explain tables, retention and cost."
requires: [azure-monitor, web-apps]
api: ["Log Analytics workspace", "az monitor diagnostic-settings create", "AppServiceHTTPLogs"]
aliases: [log-analytics-workspaces-and-data-ingestion, diagnostic-settings-configuration]
tags: [monitoring, log-analytics, diagnostic-settings, logs, retention]
related: [azure-monitor, kql, application-insights, web-app-that-wont-start]
---
## Why you need it

> **Key idea:** a **workspace** keeps logs from **many** resources in **one** place, ready to query.

Lesson 7.4 read the café API's log stream: useful while you watch, but gone once you look away.
To ask "how many orders failed last Saturday?", the logs must be stored somewhere they can be
searched later, alongside the logs of the database and everything else.

A **Log Analytics workspace** is that place. Microsoft describes it as a data store into which you
can collect any type of log data from Azure and non-Azure resources. Azure Monitor features,
Microsoft Sentinel and Defender for Cloud all read from it.

## Tables

> **Key idea:** each kind of log lands in its **own table**, with its own columns.

A workspace holds many **tables**. Azure creates them as data arrives. For the café's web app,
two matter most:

| Table | Holds |
|---|---|
| `AppServiceHTTPLogs` | One row per web request |
| `AppServiceConsoleLogs` | The app's standard output and errors |

Rows in `AppServiceHTTPLogs` have columns such as `TimeGenerated`, `CsMethod`, `CsUriStem` (the
path, such as `/orders`), `ScStatus` (the HTTP status) and `TimeTaken`. Lesson 17.3 queries them.
Other sources have their own tables: the activity log goes to `AzureActivity`, and Application
Insights (17.4) writes `AppRequests`, `AppDependencies` and `AppExceptions`.

## Diagnostic settings

> **Key idea:** a **diagnostic setting** is a rule on a resource: send **these** log categories to **that** destination.

Resource logs aren't collected until you add a **diagnostic setting** (lesson 17.1). Each one
names the **categories** of log to send, such as `AppServiceHTTPLogs`, and a destination:

- a **Log Analytics workspace**, to query and alert;
- a **storage account**, to archive cheaply;
- an **event hub**, to stream to another tool.

A setting has at most one destination of each type, and a resource can have up to **five**
settings. The destination must exist first. For App Service, Microsoft notes that adding a
diagnostic setting adds app settings to the app, which **restarts** it.

## Try it

You need the café API's web app from lesson 7.2 (`RG`, `APP`). Microsoft's own App Service
walkthrough for this uses a Basic (B1) plan; if your plan's diagnostic settings offer no log
categories, scale it up first.

**Step 1. A workspace.** One per environment is a sensible start:

```bash
# cafe-api (Bash)
az monitor log-analytics workspace create --resource-group $RG \
  --workspace-name log-cafe-dev --location westeurope
LAW=$(az monitor log-analytics workspace show --resource-group $RG \
  --workspace-name log-cafe-dev --query id --output tsv)
```

**Step 2. Send the web app's logs there.** Web server logs and the app's console output:

```bash
# cafe-api (Bash)
APPID=$(az webapp show --name $APP --resource-group $RG --query id --output tsv)
az monitor diagnostic-settings create --name diag-cafe-api \
  --resource $APPID --workspace $LAW \
  --logs '[{"category": "AppServiceHTTPLogs", "enabled": true},
           {"category": "AppServiceConsoleLogs", "enabled": true}]'
```

**Step 3. Export the activity log too.** In the portal, open **Monitor**, then **Activity log**,
select **Export Activity Logs**, and add a diagnostic setting that sends the **Administrative**
category to `log-cafe-dev`. Microsoft states there's no ingestion charge for the activity log.

**Step 4. Look.** Call the API a few times (`curl https://$APP.azurewebsites.net/menu`), wait
several minutes for the data to arrive, then open the workspace, select **Logs**, and run:

```kusto
// log-cafe-dev (KQL)
AppServiceHTTPLogs
| take 10
```

You see the requests you just made, one per row. Lesson 17.3 makes the queries useful.

## Retention and cost

> **Key idea:** you pay mainly for **data ingested**; the first **31 days** of retention come with it.

By default, tables keep data for **30 days** (a few log tables, 90). You can extend the
**analytics retention**, when data can be queried at once, to up to **two years**, and keep data
in low-cost **long-term retention** for up to **12 years**. Microsoft states that 31 days of
analytics retention are included in the ingestion price.

> **You might think:** "I'll send every log category from every resource, just in case."
>
> **Actually:** Log Analytics charges for the data you send in. Collect the categories you'll query
> or alert on, and add more when you need them.

Tables also have a **plan**. Azure tables default to **Analytics**, which supports everything;
**Basic** and **Auxiliary** cost less for high-volume logs you rarely query, with limits on how you
query them.

## Common mistakes

- **No diagnostic setting.** Without one, resource logs aren't collected at all.
- **One workspace per resource.** A workspace per environment keeps related logs together.
- **Sending everything.** Ingestion is what you pay for; choose categories deliberately.
- **Expecting data at once.** Allow several minutes before the first rows appear.
- **Forgetting the restart.** A new diagnostic setting restarts an App Service app.

## Recap

- A Log Analytics workspace stores logs from many resources in tables.
- Diagnostic settings send chosen log categories to a workspace, storage account or event hub.
- The activity log can be exported to the `AzureActivity` table without an ingestion charge.
- Default retention is 30 days; analytics retention extends to two years, long-term to 12.
- Ingestion is the main cost; collect only what you'll use.

**You now know how to collect the café's logs in one workspace.** Next, lesson 17.3 asks them
questions with KQL.
