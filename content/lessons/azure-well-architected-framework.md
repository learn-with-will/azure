---
slug: azure-well-architected-framework
title: "The Azure Well-Architected Framework"
topic: architecture
kind: concept
summary: "Five pillars as questions about the café's app: reliability, security, cost, operational excellence and performance efficiency, and their trade-offs."
goal: "Name the five Well-Architected pillars, ask their questions about a workload, explain trade-offs between them, and use the Well-Architected Review."
requires: [slas-and-composite-availability, zero-trust, alerts]
api: ["Azure Well-Architected Review", "Azure Advisor"]
aliases: [well-architected-framework-five-pillars]
tags: [architecture, well-architected, reliability, security, cost]
related: [cloud-adoption-framework, project-cafe-in-production, slas-and-composite-availability, zero-trust]
---
## Why you need it

> **Key idea:** a working app isn't the same as a **well-designed** one; the framework gives you the **questions** to tell them apart.

By now the café's app runs on Azure, has an identity instead of passwords, logs, alerts, Bicep
files and a pipeline. But is it good? Would it survive a zone outage? Is it spending money it
doesn't need to? Could a new developer deploy it safely?

The **Azure Well-Architected Framework** is Microsoft's design framework for improving the quality
of a **workload**: the resources, code and data that together do one job, such as the café's
ordering app. It's built on **five pillars**.

## The five pillars

> **Key idea:** each pillar is a **concern** you weigh against the others.

| Pillar | Concern |
|---|---|
| Reliability | Resiliency, availability, recovery |
| Security | Protecting data, detecting threats |
| Cost Optimization | Budgets, reducing waste |
| Operational Excellence | Observability, safe deployments |
| Performance Efficiency | Scaling, load testing |

Each pillar comes with **design principles**, a **checklist** of strategies, and the
**trade-offs** it brings. Microsoft also publishes **service guides**, which apply the pillars to
one service, such as App Service or PostgreSQL.

## The pillars as questions about the café

> **Key idea:** turn each pillar into **questions** about your own app, and answer them with what you built.

**Reliability.** What happens when a zone fails, or the database? How long may orders be down
(the RTO), and how many may be lost (the RPO)? Lessons 22.1 and 22.4 answered with zones, backups
and a recovery drill.

**Security.** Who can reach what? Are there secrets in code? Is data encrypted? Chapters 13, 14 and
20 answered with managed identities, Key Vault, private endpoints and Defender for Cloud.

**Cost Optimization.** Does the café know what it spends and why? Is anything running that nobody
uses? Lessons 5.2 and 21.3 answered with budgets, tags and commitments for steady services.

**Operational Excellence.** Can the café deploy safely, see problems and fix them? Chapters 17, 18
and 19 answered with Application Insights, alerts, Bicep and a pipeline with approvals.

**Performance Efficiency.** Does the API keep up with the lunch rush? Lesson 22.2 answered with
autoscale; load testing before a busy season would prove it.

## Trade-offs

> **Key idea:** improving one pillar often **costs** another; the framework asks you to choose **on purpose**.

Microsoft is explicit that design decisions must be balanced across the pillars, given the
business's requirements. Some trade-offs the café met:

- **Reliability against cost.** A zone-redundant database and a second region raise availability,
  and the bill.
- **Security against operations.** A private endpoint closes the database to the internet, but
  developers can no longer connect from a laptop without a VPN or a jump box.
- **Performance against cost.** Scaling out for lunch helps customers; leaving five instances
  running all night only helps the bill grow.

> **You might think:** "A well-architected app scores top marks on every pillar."
>
> **Actually:** that's rarely affordable or needed. A small café accepts a few minutes of downtime
> to save money; a hospital wouldn't. The framework asks you to know which compromises you made.

## Assessing a workload

> **Key idea:** the **Well-Architected Review** asks the pillar questions for you and suggests improvements.

- The **Azure Well-Architected Review** is a free online assessment on Microsoft Learn. You answer
  questions about the workload, pillar by pillar, and get prioritized recommendations.
- **Azure Advisor** analyzes your actual resources and usage and makes recommendations grouped by
  the same pillars. Its **Advisor score** turns them into one number you can track.

Microsoft describes the framework as meant for **iterative** use: review, improve, review again as
the workload changes. Lesson 23.4 ends with such a review of the café's finished app.

## Common mistakes

- **Treating it as a one-off audit.** Review again after each big change.
- **Maximizing one pillar.** Balance them against what the business needs.
- **Answering from memory.** Check Advisor and your monitoring, not what you think is configured.
- **Confusing it with the Cloud Adoption Framework.** That one is for the organization; lesson 23.2.

## Recap

- The Well-Architected Framework improves the quality of one workload.
- Its pillars: Reliability, Security, Cost Optimization, Operational Excellence, Performance
  Efficiency.
- Each pillar has principles, checklists and trade-offs; choices must be balanced.
- The Well-Architected Review and Azure Advisor assess a workload against the pillars.

**You now know how to judge the café's design.** Next, lesson 23.2 looks at the organization around
it.
