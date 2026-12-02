---
slug: microsoft-defender-for-cloud
title: "Microsoft Defender for Cloud"
topic: security
kind: task
summary: "Check the café's security posture: a free secure score and recommendations, paid Defender plans that detect threats, Sentinel for security teams."
goal: "Read the café's secure score and recommendations, explain what Foundational CSPM and the paid Defender plans add, and say what Microsoft Sentinel is for."
requires: [zero-trust, encryption, azure-portal-and-cloud-shell]
api: ["az security secure-scores list", "az security assessment list", "Microsoft Sentinel"]
aliases: [microsoft-defender-for-cloud-and-secure-score, microsoft-sentinel-cloud-native-siem]
tags: [security, defender-for-cloud, secure-score, sentinel, siem]
related: [zero-trust, encryption, azure-policy, alerts]
---
## Why you need it

> **Key idea:** you can't fix what you can't **see**: Defender for Cloud shows the café's **weak spots**.

The café now has a dozen resources across two resource groups. Is any storage account still
allowing keys? Is a VM missing updates? Did someone open a database firewall too wide? Checking by
hand doesn't scale, and lesson 20.1 ended on the missing piece of Zero Trust: **detection**.

**Microsoft Defender for Cloud** is Azure's built-in security service. Microsoft describes it as a
**cloud-native application protection platform (CNAPP)** with three parts:

- **Cloud security posture management (CSPM):** finds misconfigurations and scores your posture.
- **Cloud workload protection (CWPP):** detects threats against VMs, storage, databases and more.
- **DevSecOps:** security checks in code and pipelines.

## Secure score and recommendations

> **Key idea:** **recommendations** list what to fix; the **secure score** sums them up as one number.

Every subscription gets **Foundational CSPM** for free. It checks your resources against the
**Microsoft cloud security benchmark**, a built-in set of security rules, and turns failures into
**recommendations**, such as "Storage accounts should restrict network access".

The **secure score** summarizes them. Microsoft's description: the higher the score, the lower the
identified risk. Fixing a recommendation raises the score; preview recommendations don't count.
The score is recalculated regularly; Microsoft documents every eight hours per subscription.

> **You might think:** "A score of 100% means the café can't be attacked."
>
> **Actually:** it means the built-in recommendations are met. It doesn't cover the café's own
> code, a phished password, or anything the benchmark doesn't check.

Microsoft is also bringing Defender for Cloud into the **Microsoft Defender portal**, which has a
newer, risk-based **Cloud Secure Score**. The classic secure score in the Azure portal is a
different calculation, so compare scores from the same place.

## Try it

You need Reader (or Security Reader) on the café's subscription.

**Step 1. Open the overview.** In the portal, search for **Microsoft Defender for Cloud**. The
overview shows the secure score and the number of resources assessed.

**Step 2. Read the recommendations.** Open **Recommendations**. Each one shows the affected
resources, its risk, and the steps to fix it; many have a **Fix** button.

**Step 3. The same data with the CLI.**

```bash
# Cloud Shell
az security secure-scores list \
  --query "[].{name:displayName, percent:percentage}" --output table
az security assessment list \
  --query "[?status.code=='Unhealthy'].displayName" --output tsv
```

The first command lists the score; the second, the recommendations that currently fail.

**Step 4. Fix one.** Pick a recommendation for a café resource, such as a storage account setting
from lesson 20.2, apply the fix, and check back after the next recalculation.

## Defender plans

> **Key idea:** paid **Defender plans** add **threat detection** for specific kinds of resource.

Foundational CSPM finds weak settings; it doesn't watch for attacks. For that, you turn on
**Defender plans**, each billed per resource type. Among them:

| Plan | Watches |
|---|---|
| Defender for Servers | VMs: vulnerabilities, malware |
| Defender for Storage | Malicious uploads, odd access |
| Defender for App Service | Attacks on web apps |
| Defender for Databases | Suspicious database activity |
| Defender for Key Vault | Unusual secret access |
| Defender CSPM | Deeper posture analysis |

When a plan detects something, such as a sign-in to the database from an unusual place, it raises
a **security alert**. The café could start with the plans for its storage, web app and database.
Turn them on under **Environment settings**, choose the subscription, then **Defender plans**.

## Microsoft Sentinel

> **Key idea:** **Sentinel** is a **SIEM**: it gathers security signals from **everywhere** for a security team.

**Microsoft Sentinel** is a **security information and event management (SIEM)** service. It
collects logs and alerts from Azure, Microsoft 365, other clouds and on-premises systems into a Log
Analytics workspace, correlates them into **incidents**, and can respond automatically with
playbooks. It's for organizations with a security team; the café's owner doesn't need it.

Sentinel is moving into the **Microsoft Defender portal**. Microsoft states that after
**31 March 2027**, Sentinel will no longer be supported in the Azure portal and will be available
only in the Defender portal.

## Common mistakes

- **Ignoring recommendations because "we're small".** Attackers scan small and large alike.
- **Chasing the score instead of the risk.** Fix high-risk items on important resources first.
- **Assuming free CSPM detects attacks.** Threat detection needs Defender plans.
- **Turning on every plan everywhere.** Plans are billed per resource; start with what matters.
- **Comparing the classic and the risk-based scores.** They're calculated differently.

## Recap

- Defender for Cloud combines posture management, workload protection and DevSecOps.
- Foundational CSPM is free: recommendations from the Microsoft cloud security benchmark and a
  secure score.
- Paid Defender plans detect threats and raise security alerts for servers, storage, App Service,
  databases, Key Vault and more.
- Microsoft Sentinel is a SIEM for security teams; after 31 March 2027 it's only in the Defender
  portal.

**You now know how to see and improve the café's security posture.** Next, chapter 21 sets rules
that keep the café's subscriptions in order.
