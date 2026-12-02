# Azure Learn

A self-paced, content-only course on Microsoft Azure, built on the shared
[course-shell](https://github.com/learn-with-will/course-shell) in its **guided** format: three
tracks, 23 chapters and 85 lessons in a fixed order, from "what is the cloud?" to a private,
monitored, zone-redundant production app deployed from Bicep by GitHub Actions. One running example,
Corner Café's ordering app (a menu page, a Node.js API, PostgreSQL and a nightly report), moves to
Azure and grows through the course. Commands and templates are checked against **Azure CLI 2.94** and
**Bicep 0.49.2**.

**Live:** <https://learn-with-will.github.io/azure/>

## Tracks

| Track | Chapters | Lessons |
|---|---|---|
| Foundations (beginner) | 1–5: cloud computing, Azure, regions and zones, resources, costs | 16 |
| Building on Azure (intermediate) | 6–14: VMs, App Service, Functions, storage, databases, networks, connectivity, identity, secrets | 35 |
| Azure in production (advanced) | 15–23: containers, Cosmos DB, monitoring, Bicep, CI/CD, security, governance, reliability, architecture | 34 |

Each track ends with a project: the café's menu page as a static website (5.3), the ordering app on
App Service with PostgreSQL, Key Vault and a managed identity (14.3), and production from Bicep
through a GitHub pipeline (23.3 and 23.4).

## AZ-900 coverage

The course isn't an exam-prep course, but Foundations and the concept lessons cover the
[AZ-900 skills outline](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-900)
as of 20 July 2026:

| AZ-900 skill area | Lessons |
|---|---|
| Cloud concepts: shared responsibility, cloud models, consumption-based pricing | 1.1–1.3, 5.1 |
| Benefits of the cloud: availability, scalability, reliability, security, manageability | 1.1, 3.2, 17.1, 21.1, 22.1–22.2 |
| Service types: IaaS, PaaS, SaaS, serverless | 1.2, 8.1 |
| Regions, region pairs, sovereign regions, availability zones, datacenters | 2.1, 3.1–3.2, 4.3 |
| Resources, resource groups, subscriptions, management groups, hierarchy | 2.2, 4.1–4.3 |
| Compute: VMs, scale sets, availability sets, Virtual Desktop, containers, Functions | 6.1–6.4, 22.3, 8.1, 15.1 |
| Application hosting: web apps, containers, VMs | 6.1, 7.1–7.2, 15.1 |
| Networking: VNets, subnets, peering, DNS, VPN Gateway, ExpressRoute, endpoints | 11.1–11.4, 12.2 |
| Storage: services, tiers, redundancy, account types, file movement, migration | 9.1–9.4 |
| Identity: Entra ID, authentication, external identities, Conditional Access | 13.1–13.2 |
| RBAC, Zero Trust, defense in depth, Defender for Cloud | 13.3, 20.1, 20.3 |
| Cost: factors, pricing calculator, Cost Management, tags | 4.4, 5.1–5.2, 21.3 |
| Governance: Purview, Azure Policy, resource locks | 21.1–21.2 |
| Managing resources: portal, Cloud Shell, CLI, PowerShell, Arc, IaC, ARM | 1.3, 2.3–2.4, 4.3, 18.1 |
| Monitoring: Advisor, Service Health, Azure Monitor, Log Analytics, alerts, Application Insights | 17.1–17.5, 23.1 |

## Course layout

```text
course.json                    course metadata, tracks, lesson kinds, brand, home page copy
content/topics.json            the 23 chapters, in order, with their lessons (generated)
content/lessons/*.md           one lesson per file
content/legacy.json            old lesson URLs (the 24-lesson React app) → the new lessons (generated)
content/glossary.json          terms and where each is defined (generated)
quiz/questions.json            practice questions (generated)
revamp/                        outline.json, build.py, quiz and glossary sources, the revamp plan
prompts/                       the authoring contract for this course
```

The 113 short lessons ("bites") of the previous version are listed as `aliases` in the new lessons,
so their URLs and learners' progress carry over.

## Working on the course

```bash
git clone https://github.com/learn-with-will/course-shell.git ../course-shell
cd ../course-shell
npm ci
npm run dev -- ../azure                  # live preview
npm run validate -- ../azure --strict    # the check the deploy runs
```

After editing `revamp/outline.json`, `revamp/quiz/*.json` or `revamp/glossary/*.json`, run
`python revamp/build.py` in this folder to regenerate the generated files.

## Accuracy

Every `az` command and flag is checked against `--help` in Azure CLI 2.94, every Bicep file in the
lessons builds and lints with no warnings in Bicep 0.49.2, and every workflow validates against the
GitHub Actions schema. Facts come from Microsoft Learn and the GitHub documentation. Example output
is shown only where it was produced locally or appears in the documentation, and the course quotes
no prices. See `prompts/azure-authoring-prompt.md`.
