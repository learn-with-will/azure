---
slug: azure-monitor
title: "Azure Monitor"
topic: monitoring
kind: concept
summary: "How Azure watches the café's app: metrics and logs, the activity log, resource logs, Service Health for Azure's own problems, and Advisor's recommendations."
goal: "Tell metrics from logs, say what the activity log and resource logs record, explain Service Health and Azure Advisor, and pick where each signal goes."
requires: [web-apps, azure-database-for-postgresql]
api: ["Azure Monitor", "Azure Service Health", "Azure Advisor"]
aliases: [azure-monitor-architecture-metrics-and-logs]
tags: [monitoring, azure-monitor, metrics, logs, service-health, advisor]
related: [log-analytics, alerts, application-insights, budgets-and-cost-alerts]
---
## Why you need it

> **Key idea:** without monitoring, the **first** person to notice a problem is a **customer**.

It's Saturday lunchtime and orders fail for twenty minutes. Nobody at the café knows until a
customer complains at the till. Was it the API, the database, or Azure itself? With nothing
recorded, there's no way to tell, and no way to know whether it's happening again.

**Azure Monitor** is Microsoft's observability service for Azure. Microsoft describes it as a way
to collect, analyze and act on **telemetry**, the data that systems report about themselves, from
cloud and hybrid environments. This chapter sets it up for the café, one piece per lesson.

## Metrics and logs

> **Key idea:** **metrics** are numbers over time; **logs** are records with details.

Azure Monitor keeps two main kinds of data:

| | Metrics | Logs |
|---|---|---|
| What | Numbers at intervals | Records with fields |
| Café example | Requests per minute | One failed order, with its error |
| Good for | Charts, fast alerts | Searching, finding causes |

**Metrics** are numerical values collected at regular intervals, such as CPU percentage or HTTP
server errors. Microsoft states that **platform metrics** are collected automatically from Azure
resources, need no configuration and have no ingestion or storage cost. They're kept for **93
days**, and you browse them in **metrics explorer**.

**Logs** are records with many fields: a request's address, status code and duration; an error
message. They're stored in a **Log Analytics workspace** and searched with a query language,
**KQL** (lessons 17.2 and 17.3).

## The activity log and resource logs

> **Key idea:** the **activity log** records what was done **to** resources; **resource logs** record what happened **inside** them.

- The **activity log** records management operations: creating a VM, changing a setting, a failed
  deployment, and who did it. Azure keeps it for **90 days** at no charge, and it's collected
  without any setup. Lesson 14.2 used it to look for misuse.
- **Resource logs** record operations **within** a resource, such as each request to the web app or
  each read of a Key Vault secret. They **aren't collected by default**: you turn them on with a
  **diagnostic setting** (lesson 17.2).

> **You might think:** "Azure keeps all my logs anyway; I'll look when something breaks."
>
> **Actually:** only metrics and the activity log are collected by themselves. Resource logs need a
> diagnostic setting, set up **before** the problem, or there's nothing to look at.

## Where each signal goes

> **Key idea:** different tools read the same data: **charts**, **queries**, **alerts** and **app traces**.

```flow
res: Café resources | web app, database @blue
met: Metrics | automatic, 93 days @primary
law: Log Analytics workspace | resource logs @green
ai: Application Insights | requests, traces @amber
al: Alerts | e-mail the owner @neutral
res -> met
res -> law: diagnostic setting
ai -> law
met -> al
law -> al
```

- **Metrics explorer** charts metrics.
- **Log Analytics** (17.2) stores logs; **KQL** (17.3) queries them.
- **Application Insights** (17.4) watches the code itself: each request, the database calls it made,
  and the errors it threw.
- **Alerts** (17.5) watch metrics or logs and tell someone when a condition is met.

## Azure Service Health

> **Key idea:** **Service Health** tells you when **Azure itself** has a problem that affects you.

Sometimes the cause isn't your code. **Azure Service Health** combines three services:

| Service | Shows |
|---|---|
| Azure status | Outages for everyone, everywhere |
| Service Health | Issues in the services and regions you use |
| Resource Health | The health of one resource |

The **Azure status** page is a public, global view, useful for widespread incidents. **Service
Health** is personal: outages, planned maintenance and health advisories for the services and
regions the café actually uses. **Resource Health** reports on an individual resource, such as the
café's database server. Microsoft recommends **Service Health alerts** so the news reaches you by
e-mail instead of waiting to be read; lesson 17.5 sets one up.

## Azure Advisor

> **Key idea:** **Advisor** reviews your resources and suggests **improvements**, sorted into **five** categories.

**Azure Advisor** analyzes your resources' configuration and usage and recommends changes. Its
recommendations fall into five categories, which match the five pillars of the Azure
Well-Architected Framework (lesson 23.1):

- **Reliability**: keep business-critical apps running.
- **Security**: threats and vulnerabilities.
- **Performance**: the speed of your apps.
- **Cost**: reduce overall spending, such as a VM that's almost always idle.
- **Operational excellence**: processes, manageability and deployment practices.

The **Advisor score** shows, as a percentage, how closely your assessed resources follow its
recommendations, overall and for each category, and how that changes over time. A score of 100% in
a category means everything assessed follows its advice. The café's owner opens **Advisor** in the
portal once a month and works through the top recommendations.

## Common mistakes

- **Assuming resource logs are on.** They need a diagnostic setting.
- **Reading only the public status page.** Service Health shows what affects **your** resources.
- **Ignoring Advisor.** Its cost and reliability advice is personal to your subscription.
- **Expecting metrics forever.** They're kept for 93 days; send them to a workspace for longer.
- **Looking at logs for the first time during an outage.** Learn the tools while things are calm.

## Recap

- Azure Monitor collects telemetry: metrics (numbers over time) and logs (detailed records).
- Platform metrics and the activity log are automatic; resource logs need a diagnostic setting.
- Log Analytics stores logs, KQL queries them, Application Insights watches the code, alerts notify.
- Azure Service Health combines Azure status, Service Health and Resource Health.
- Azure Advisor recommends improvements in five categories and scores your progress.

**You now know what Azure Monitor collects and where it goes.** Next, lesson 17.2 gives the café's
logs a home in a Log Analytics workspace.
