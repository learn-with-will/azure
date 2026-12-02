---
slug: kql
title: "KQL"
topic: monitoring
kind: task
summary: "Ask the café's logs questions with Kusto Query Language: where, project, summarize, bin and render, then save a query to a dashboard or a workbook."
goal: "Write KQL queries that filter, shape, count and chart the café's web logs, read who changed what in the activity log, and reuse a query on a dashboard."
requires: [log-analytics]
api: ["where / project / summarize", "bin()", "render timechart"]
aliases: [querying-logs-with-kusto-query-language-kql, dashboards-and-workbooks-visualization]
tags: [monitoring, kql, log-analytics, queries, workbooks]
related: [log-analytics, application-insights, alerts, azure-monitor]
---
## Why you need it

> **Key idea:** **KQL** turns thousands of log rows into **answers**: how many, which, when.

The café's workspace from lesson 17.2 now fills with a row for every request. Scrolling through
them won't tell the owner whether Saturday's lunch rush had more failures than usual. A query will.

**Kusto Query Language (KQL)** is the language Log Analytics uses. It's read-only: queries never
change the data.

## How a query reads

> **Key idea:** a query starts with a **table** and passes rows through **operators**, joined by `|`.

Each operator takes the rows from the line before it and hands on its result, like an assembly line:

```kusto
// log-cafe-dev (KQL)
AppServiceHTTPLogs
| where TimeGenerated > ago(1d)
| where ScStatus >= 500
| project TimeGenerated, CsMethod, CsUriStem, ScStatus
```

In words: from the web server logs, keep the last day's rows, keep only server errors, and show four
columns. `ago(1d)` means one day before now. Log Analytics also applies the **time range** chosen
above the editor, **Last 24 hours** by default.

## The operators you'll use most

> **Key idea:** **filter** with `where`, **shape** with `project`, **count** with `summarize`.

| Operator | Does |
|---|---|
| `take` | Any few rows, to look |
| `where` | Keeps matching rows |
| `project` | Picks columns |
| `extend` | Adds a column |
| `summarize` | Groups and counts |
| `sort by` | Orders rows |
| `render` | Draws a chart |

> **You might think:** "KQL is SQL with different words."
>
> **Actually:** the ideas overlap, but the order is different: KQL starts with the table and reads
> top to bottom, filtering step by step, and it can't change data.

## Try it

You need the workspace `log-cafe-dev` from lesson 17.2, with a few hours of the café API's
requests in it. Open it in the portal, select **Logs**, switch to **KQL mode** if needed, and run
each query.

**Step 1. Which paths fail?** Count server errors by path:

```kusto
// log-cafe-dev (KQL)
AppServiceHTTPLogs
| where ScStatus >= 500
| summarize failures = count() by CsUriStem
| sort by failures desc
```

**Step 2. Failures over time.** `bin` rounds each time down to a 15-minute slot, so rows group
into slots:

```kusto
// log-cafe-dev (KQL)
AppServiceHTTPLogs
| summarize requests = count(), failures = countif(ScStatus >= 500)
    by bin(TimeGenerated, 15m)
| render timechart
```

The chart shows two lines: all requests and failures. A spike in failures without a spike in
requests points at the app, not the load.

**Step 3. The slowest requests.** `TimeTaken` is in milliseconds:

```kusto
// log-cafe-dev (KQL)
AppServiceHTTPLogs
| extend seconds = TimeTaken / 1000.0
| project TimeGenerated, CsUriStem, ScStatus, seconds
| sort by seconds desc
| take 5
```

**Step 4. What the API printed.** The console log holds the API's own output: its start-up line,
and the error messages it prints with `console.error` when the database call fails (lesson 10.2).
The latest twenty lines:

```kusto
// log-cafe-dev (KQL)
AppServiceConsoleLogs
| project TimeGenerated, ResultDescription
| sort by TimeGenerated desc
| take 20
```

To search them, add a filter such as `| where ResultDescription contains "password"`.

**Step 5. Who changed what.** From the exported activity log:

```kusto
// log-cafe-dev (KQL)
AzureActivity
| where ActivityStatusValue == "Failed"
| project TimeGenerated, OperationNameValue, Caller, ResourceGroup
```

## From a query to a dashboard or workbook

> **Key idea:** **save** the queries you'll ask again, then put them where people **look**.

- **Save** a query in Log Analytics with a name and category, building a library the team shares.
- **Pin to dashboard** puts a query's chart on an **Azure dashboard**, a portal page of tiles. A new
  dashboard is private until you **share** it.
- **Workbooks** combine text, log queries, metrics and parameters into an interactive report in the
  portal. The café's monthly review could be one workbook: requests, failures, slowest paths, with
  a short explanation of each.

## Common mistakes

- **Forgetting the time range.** The picker limits results even if the query doesn't.
- **Starting with a huge query.** Begin with `take 10`, then add one operator at a time.
- **`summarize` without `bin` on time.** Every distinct timestamp becomes its own group.
- **`render` before the end.** It must be the last operator.
- **Expecting to fix data with a query.** KQL only reads.

## Recap

- A KQL query starts with a table and passes rows through operators separated by `|`.
- `where` filters, `project` picks columns, `extend` adds them, `sort by` orders.
- `summarize` with `count()` or `countif()` groups rows; `bin()` groups times into slots.
- `render timechart` draws the result; it must come last.
- Saved queries go on shared dashboards; workbooks make interactive reports.

**You now know how to ask the café's logs questions.** Next, lesson 17.4 looks inside the API
itself with Application Insights.
