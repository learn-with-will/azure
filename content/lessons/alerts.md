---
slug: alerts
title: "Alerts"
topic: monitoring
kind: task
summary: "Tell someone when orders fail: metric and log search alert rules, action groups, Service Health alerts, and thresholds that matter, without drowning in alerts."
goal: "Create an action group, a metric alert on server errors and a log search alert on failed orders, add a Service Health alert, and avoid alert fatigue."
requires: [application-insights, kql]
api: ["az monitor action-group create", "az monitor metrics alert create", "Http5xx"]
aliases: [azure-monitor-alerts-and-action-groups, alert-fatigue-and-threshold-tuning]
tags: [monitoring, alerts, action-groups, service-health, on-call]
related: [application-insights, kql, azure-monitor, budgets-and-cost-alerts]
---
## Why you need it

> **Key idea:** dashboards only help when someone is **looking**; alerts **come to you**.

Nobody at the café watches charts during the lunch rush. If orders start failing, the owner should
get an e-mail within minutes, and only when it really matters, or they'll learn to ignore it.

## How an alert works

> **Key idea:** an **alert rule** watches a **signal** on a **resource**; when the **condition** is met, its **action group** acts.

Microsoft describes an alert rule as a combination of the **resources** to monitor, the **signal**
from them, and **conditions**. When the conditions are met, an **alert** fires and calls the rule's
**action group**.

```flow
sig: Signal | metric or log query @blue
rule: Alert rule | condition, severity @primary
ag: Action group | who and how @green
out: E-mail to the owner @neutral
sig -> rule
rule -> ag: fires
ag -> out
```

| Alert type | Watches |
|---|---|
| Metric | A metric, such as `Http5xx` |
| Log search | The result of a KQL query |
| Activity log | Events, including Service Health |

Each rule has a **severity** from 0 (critical) to 4 (verbose). Fired alerts are kept for 30 days.

## Action groups

> **Key idea:** an **action group** is a reusable list of **who to notify** and **what to run**.

An **action group** can send e-mail, SMS, push and voice notifications, and can start automation:
Azure Functions, Logic Apps, Automation runbooks, webhooks. One action group, "the café owner",
can serve every alert rule. Lesson 5.2 noted that a budget can call one too.

## Stateful alerts

> **Key idea:** a **stateful** alert fires **once**, then stays quiet until the problem is **resolved**.

Metric alerts are **stateful** by default. Microsoft states that a stateful alert doesn't fire
again or trigger more actions until its condition is resolved; for metric alerts, that's when the
condition isn't met for **three consecutive checks**. Then a "resolved" notification is sent.
**Stateless** alerts fire every time the condition is met; all activity log alerts are stateless.

## Try it

You need the café API's web app (`RG`, `APP`) and Application Insights from lesson 17.4.

**Step 1. An action group that e-mails the owner.** The short name, at most 12 characters,
appears in SMS messages:

```bash
# cafe-api (Bash)
az monitor action-group create --name ag-cafe-owner --resource-group $RG \
  --short-name cafeowner \
  --action email owner owner@cornercafe.example
AG=$(az monitor action-group show --name ag-cafe-owner --resource-group $RG \
  --query id --output tsv)
```

**Step 2. A metric alert on server errors.** `Http5xx` counts responses with a 5xx status. This
rule checks every minute and fires if there are more than five in five minutes:

```bash
# cafe-api (Bash)
APPID=$(az webapp show --name $APP --resource-group $RG --query id --output tsv)
az monitor metrics alert create --name alert-cafe-5xx --resource-group $RG \
  --scopes $APPID --condition "total Http5xx > 5" \
  --window-size 5m --evaluation-frequency 1m --severity 2 \
  --action $AG --description "The café API is returning server errors"
```

**Step 3. A log search alert on failed orders.** In the portal, open `appi-cafe-dev`, select
**Alerts**, then **Create** and **Alert rule**, and choose **Custom log search**. Use this query:

```kusto
// appi-cafe-dev (KQL)
AppRequests
| where Url has "/orders" and Success == false
```

Measure **Table rows** with a **Count** aggregation over 15 minutes, fire when it's **greater than
3**, and pick `ag-cafe-owner` as the action group. (The CLI equivalent is
`az monitor scheduled-query create`.)

**Step 4. A Service Health alert.** In the portal, open **Service Health**, select **Create service
health alert**, choose the subscription, and send it to the same action group. Microsoft advises
selecting all services and all regions: you're only alerted for events that affect the regions
where your services run.

## Thresholds that matter

> **Key idea:** alert on what **customers feel**, such as failed orders, not on every **cause**.

**Alert fatigue** is what happens when alerts fire so often that people stop reading them. A
CPU spike to 90% during the lunch rush is normal and harmless; an e-mail for each one teaches the
owner to ignore the inbox. Failed orders are what hurts the café, so they get the alert.

> **You might think:** "More alerts mean better coverage."
>
> **Actually:** every alert that needs no action makes the next real one easier to miss. Start with
> a few symptom alerts, and add one only when you know what someone should do when it fires.

Ways to keep alerts useful:

- **Alert on symptoms**: failed orders, server errors, Service Health incidents.
- **Use windows**: "more than five in five minutes", not "any error".
- **Match severity to urgency**: reserve 0 and 1 for "act now".
- **Try dynamic thresholds**, which learn a metric's usual pattern with machine learning.
- **Silence planned work** with an **alert processing rule**, for example during maintenance.
- **Review** monthly: delete rules nobody acted on.

## Common mistakes

- **An alert per CPU spike.** Watch what customers feel instead.
- **No action group.** A fired alert that tells nobody is only a record in the portal.
- **Copying the same e-mail into every rule.** One action group, reused, is easier to change.
- **Forgetting Service Health.** Azure's own incidents affect the café too.
- **Never testing.** Trigger a rule once, on purpose, to see the e-mail arrive.

## Recap

- An alert rule combines resources, a signal and a condition; when met, an alert fires.
- Metric alerts watch metrics such as `Http5xx`; log search alerts run a KQL query.
- Action groups say who is notified and what runs; reuse them across rules.
- Metric alerts are stateful by default: one alert until the condition resolves.
- Alert on symptoms with sensible windows and severities to avoid alert fatigue.

**You now know how to make sure problems reach someone.** Next, chapter 18 describes the café's
infrastructure in code, so it can be rebuilt the same way every time.
