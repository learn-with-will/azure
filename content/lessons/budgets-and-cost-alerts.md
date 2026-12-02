---
slug: budgets-and-cost-alerts
title: "Budgets and cost alerts"
topic: costs
kind: task
summary: "Use Cost Management to see where the café's money goes, then create a monthly budget with actual and forecast alerts, and learn what a budget can't do."
goal: "Break down costs in cost analysis by resource group and tag, create a subscription budget with e-mail alerts, and explain why a budget doesn't stop spending."
requires: [azure-pricing, azure-portal-and-cloud-shell]
api: ["Cost Management", "Budgets", "Cost analysis"]
aliases: [azure-cost-management-and-budget-alerts]
tags: [cost-management, budgets, alerts, cost-analysis]
related: [azure-pricing, accounts-tenants-and-subscriptions, names-and-tags, project-menu-page]
---
## Why you need it

> **Key idea:** a budget is a **smoke alarm** for the bill: it warns you, early and by e-mail.

Lesson 5.1 showed how easily costs grow: a resource left running, a premium tier picked by default.
The owner doesn't want to find out from the invoice. **Microsoft Cost Management** is the part of
Azure that shows what you're spending and warns you when spending heads somewhere you didn't plan.

This lesson sets up that warning for the café before it builds anything that costs real money.

## Cost Management

> **Key idea:** Cost Management **shows** costs, **warns** about them, and helps **explain** them.

> **Cost Management:** Azure's set of tools for analysing, monitoring and controlling cloud costs,
> found in the portal under **Cost Management** (search for it, or open it from a subscription).

The parts this lesson uses:

- **Cost analysis**: charts and tables of costs, broken down by subscription, resource group,
  resource, service, region or tag.
- **Budgets**: an amount you plan to spend per month, quarter or year, with alerts.
- **Cost alerts**: one list of every cost-related alert, including budget alerts.

Cost data isn't live. Microsoft's documentation says it typically arrives within 8 to 24 hours, and
for pay-as-you-go subscriptions it can take up to 72 hours. A new subscription may need up to 48
hours before all Cost Management features work, but a budget can be set up straight away.

## Budgets

> **Key idea:** a budget **compares** spending with a plan and **e-mails** people at thresholds.

> **Budget:** a planned amount of spending for a scope, such as a subscription or resource group,
> over a period, with alerts at chosen percentages of it.

What you decide when you create one:

- **Scope.** A management group, subscription or resource group; filters can narrow it further,
  for example to one tag.
- **Reset period.** Monthly, quarterly or yearly. Spending counted by the budget starts at zero
  again each period.
- **Expiration date.** When the budget stops being checked.
- **Amount**, in your billing currency.
- **Alert conditions.** Up to five thresholds, each a percentage of the amount, and up to five
  e-mail addresses. Each threshold is either:
  - **Actual**: spending has reached it, or
  - **Forecasted**: Azure predicts spending will reach it by the end of the period.

Azure evaluates budgets every 24 hours, and e-mails normally go out within an hour of an evaluation.
Add `azure-noreply@microsoft.com` to your safe senders, or the warnings may land in junk mail.

## What a budget can't do

> **Key idea:** a budget **never** stops a resource; it only tells you.

> **You might think:** "With a budget of 20 a month, Azure won't let the café spend more than 20."
>
> **Actually:** Microsoft's budget documentation states that when a threshold is exceeded,
> "resources aren't affected, and your consumption isn't stopped". A budget is a warning, not a
> cap.

Two things are easy to confuse with it:

- The free account's **spending limit** (lesson 2.2) really does stop services, but only on offers
  with credit, and it disappears when you upgrade.
- A budget can call an **action group** (lesson 17.5), which can run automation, for example to shut
  down development resources at a threshold. That's something you build; it isn't automatic.

Because data arrives up to a day or more late, a budget also can't catch a mistake within minutes.
It catches the mistake you'd otherwise find at the end of the month.

## Try it

You need access to the café's subscription with the Owner or Contributor role (as the person who
created it, you're Owner). Everything here is free.

**Step 1. Open Budgets.** In the portal, search for **Subscriptions**, open the café's subscription,
and select **Budgets** in its menu. Select **Add**.

**Step 2. Describe the budget.** Check that the scope shows the subscription, then fill in:

| Field | Value |
|---|---|
| Name | `budget-cafe-dev` |
| Reset period | Monthly |
| Expiration date | A year from now |
| Amount | What you're willing to spend on practice in a month |

**Step 3. Add alerts.** Select **Next** and add three conditions:

| Type | % of budget |
|---|---|
| Actual | 50 |
| Actual | 90 |
| Forecasted | 100 |

Enter your e-mail address as a recipient and select **Create**.

**Step 4. Look at cost analysis.** Open **Cost analysis** in the same menu. Choose the
**Resources** or **Services** view, or group the chart by **Resource group name**. With little or
nothing built yet, it may be empty or tiny. Come back after lesson 5.3.

**Step 5. Group by tag.** In cost analysis, group by **Tag** and choose `environment`. Resources you
tagged in lesson 4.4 appear under their values; untagged ones appear together. That's the payoff of
tagging consistently.

**Step 6. Check it from the CLI.** The Azure CLI's `az consumption budget` commands are in
preview, but listing works well enough to confirm the budget exists:

```bash
# Cloud Shell (Bash)
az consumption budget list --query "[].{name:name, amount:amount, period:timeGrain}" --output table
```

The CLI prints a preview warning, then a row for `budget-cafe-dev`. For creating budgets from code,
the final project (lesson 23.3) uses a Bicep file instead.

## Common mistakes

- **Expecting a budget to stop spending.** It only alerts; delete or stop resources yourself.
- **Only using actual-cost alerts.** A forecasted alert warns you while there's still time to act.
- **Sending alerts to one person who's on holiday.** Add a second address.
- **Checking costs the hour after creating something.** Data can take a day or more to appear.

## Recap

- Cost Management shows costs (cost analysis), plans them (budgets) and collects warnings (cost
  alerts).
- A budget has a scope, a reset period, an amount, an expiration date and up to five alert
  thresholds, actual or forecasted.
- Cost data typically arrives within 8 to 24 hours, up to 72 for pay-as-you-go; budgets are
  checked every 24 hours.
- A budget never stops resources; the free account's spending limit is a different thing.

**You now know how to keep an eye on the café's spending.** Next, lesson 5.3 puts everything from
this track together: the café's menu page, live on Azure.
