# Azure course: revamp plan

Draft, 2026-12-02. Goal: rebuild the Azure course in the same **guided** format as the Docker and
Kubernetes revamps (both live since 2026-12-01): an ordered path in tracks and chapters, chapters
and lessons named by nouns, lessons that are easy to read, every command and template checked
against the official docs (and run where that is possible without an Azure subscription), and
nothing invented.

**Approved 2026-12-02 with the defaults in §7** ("approve default"): (b) local lab + docs,
PostgreSQL hands-on, App Service for the Track 2 project, 84 lessons, AZ-900 coverage table, Bash,
Corner Café. Work happens in the worktree `azure-revamp`, branch `revamp/topics`; the live course
and the local `azure/` checkout are untouched.

## Status (2026-12-02)

- **Step 0 done.** Worktree `azure-revamp` (branch `revamp/topics` from `3e6a76c`). Lab in the
  session scratchpad `azure/lab/`: Azure CLI **2.94.0** from the official Windows ZIP (published
  2026-11-30; sha256 matched the GitHub release digest), wrapped by `az.sh` with its own config
  folder and telemetry off; Bicep CLI **v0.49.2** (2026-11-06, sha256 matched); Azurite **3.38.0**
  and Azure Functions Core Tools **4.17.0** (npm; Core Tools binaries from Microsoft's CDN). The
  Kusto.Language parser is added when chapter 17 is written. Private shell worktree
  `course-shell-azure` (detached `af8112b`, `node_modules` is a junction to
  `course-shell/node_modules`: unlink it first when removing); launch entry `azure-revamp-dev`
  (4213).
- **Step-0 facts so far:** the CLI's live VM image alias list (azcliprod `aliases.json`) has
  `Ubuntu2404`, `Ubuntu2404Pro`, `Ubuntu2204`, `AzureLinux4`, `Debian11`, `Win2022Datacenter` and
  older Windows aliases; `az functionapp create` has `--flexconsumption-location`;
  `az webapp list-runtimes` needs a sign-in (Node.js versions on App Service come from the docs).
  The rest of the §5 list is checked when the lesson that needs it is written, and recorded here.
- **Step 1 done, waiting for your review.** `course.json` is guided (3 tracks, 4 kinds, brand
  `#0067bb` with its scale, `codeLanguages` bash, powershell, bicep, json, yaml, javascript, kusto,
  sql, docker, html); `revamp/outline.json` (generated once by scratchpad `make_outline.py`; edit the
  JSON from now on) → `python revamp/build.py` → `content/topics.json`, `content/legacy.json`,
  `revamp/OUTLINE.md`. The 113 bites are removed (titles in `revamp/old/bites.json`, files in git
  history); the 130 old questions are in `revamp/old/old-questions.json` and the old bite-era
  `legacy.json` in `revamp/old/legacy-bites.json`. Two lessons keep their bite's slug
  (`cloud-deployment-models`, `virtual-machine-scale-sets`); the other 111 bites are aliases.
  `validate` fails only because no lesson or quiz exists yet.
- **Step 2 (samples) written, waiting for your review** ("go on", 2026-12-02): 1.2 *Cloud service
  models* (concept; Microsoft's shared responsibility matrix as a two-column table that fits 375 px,
  the "you always retain" list, myth/fact) and 7.2 *Web apps* (how-to: Free Linux plan, `NODE:26`
  web app, app setting, zip deploy, log stream, stepped request diagram). Sources read raw from
  MicrosoftDocs/azure-docs: shared-responsibility (2026-08-24), quickstart-nodejs, configure-language-nodejs
  (2026-11-06), overview-hosting-plans (2026-11-06), configure-common, deploy-zip; Oryx's Node.js
  start order (`npm start` first). Every `az` option checked with `--help` of CLI 2.94.0. Findings:
  `az appservice plan create` defaults to **P0V3** (paid), so the lesson passes `--sku F1`; zip deploy
  runs no build unless `SCM_DO_BUILD_DURING_DEPLOYMENT=true`; changing an app setting restarts the app;
  TLS ends at App Service's load balancers. The café API (`PORT`, `SHOP_NAME`, `/menu`, `/health`)
  ran with local Node 24.22. Prose about 1,200 and 1,090 words; both pages pass the 375 px check
  (light and dark; scratchpad `lab/check375.mjs` with Playwright + system Chrome); the sequence
  diagram scrolls inside its box, as in Docker. `validate` now only misses the quizzes.
- **Step 3 done: Track 1 written, waiting for your check-in** ("go on", 2026-12-02). One commit per
  chapter: ch1 `42ee852`, ch2 `1a7581e`, ch3 `2d1bb7f`, ch4 `6bfb518`, ch5 `63f96e3`. 16 lessons
  (plus sample 7.2), 64 quiz questions and 83 glossary terms. Every page passes the 375 px check in
  light and dark; `validate` fails only on "app-service has 0 questions" (the 7.2 sample sits there
  until chapter 7 is written). Findings that changed the outline or the facts:
  - **TCO calculator retired** (AZ-900 unit, 2025-07-29): 5.1 says so instead of teaching it.
  - **No charge for data between availability zones** in a region (availability-zones-overview,
    2026-02-11), which replaces the older AZ-900 wording; 3.2 states it as a myth/fact pair.
  - **Many newer regions have no pair** (Italy North, Poland Central, Spain Central); pairs are not
    automatic failover (regions-paired).
  - **Free account:** a credit for 30 days, free quantities for 12 months, a spending limit that
    disables services; no amounts in the lessons. **Mandatory MFA:** portal since October 2024;
    CLI, PowerShell, mobile app and IaC tools for create/update/delete since 1 October 2025.
  - **Cost data** arrives in 8–24 hours, up to 72 for pay-as-you-go; budgets are evaluated every 24
    hours and never stop resources. `az consumption` is in preview, so 5.2 creates the budget in the
    portal.
  - **Storage:** `az storage account create` defaults to `Standard_RAGRS`, so 5.3 passes
    `--sku Standard_LRS`; `'$web'` needs single quotes in Bash and PowerShell; the static-website
    and `upload-batch` commands were run against Azurite for real output (`upload-batch` sets
    `text/html` itself).
  - CLI output shown only where it was captured offline (`az version`, `--help`, the sign-in
    warning); `az account list -o table` columns confirmed from the CLI's own table transformer.
- **Step 5 done: Track 2 written, waiting for your check-in** ("go on", 2026-12-02). One commit
  per chapter: ch6 `3e5be21`, ch7 `4f8e651`, ch8 `23a80ef`, ch9 `c64a269`, ch10 `8d17eaf`, ch11
  `fa46d22`, ch12 `26db995`, ch13 `cf2ce28`, ch14 `83af2c5`. 51 lessons and 230 questions in all;
  `validate` passes; every new page passes the 375 px check in light and dark. Findings that
  changed the lessons:
  - **B-series v1 can't be deployed by new subscriptions** (capacity restrictions since July 2026),
    so the VM lessons use `Standard_B2ats_v2`.
  - **New VNets have private subnets** (`--default-outbound false`), and private endpoints' NSG
    policies are off by default, so 11.4 turns them on.
  - **Basic Load Balancer** retired 2025-09-30; **Application Gateway v1** retired 2026-04-28.
  - **Key Vault:** the CLI creates RBAC vaults by default; soft delete can't be turned off; purge
    protection is irreversible; Key Vault references refresh every 24 hours.
  - **Leaked secrets:** GitHub's guidance is to rotate first; rewriting history is for data that
    can't be rotated.
  - Code that is new in Track 2 ran locally: the café API against PostgreSQL 18 (embedded), the
    photo listing against Azurite, the nightly report against a stub API, and
    `DefaultAzureCredential`'s real failure text with no sign-in.
- **Track 3 and step 6 done** (you said "go on, do everything till finished and publish",
  2026-12-02). ch15 `47ed302`, ch16 `e50e258`, ch17 `b8a287b`, ch18 `5296323`, ch19 `74b9b2d`,
  ch20 `fa988b8`, ch21 `1ce469c`, ch22 `c813018`, ch23 `634b68f`. The final project was too long
  for one lesson (369 code lines), so it became **85 lessons**: 23.3 builds the infrastructure in
  Bicep, 23.4 adds monitoring and guardrails and ships it through GitHub. 365 questions;
  `validate --strict` passes. Findings that changed the lessons:
  - Cosmos DB: no Microsoft page calls Session the *default* consistency level; reworded to "most
    widely used".
  - Microsoft now recommends the `@microsoft/opentelemetry` distro for Node.js.
  - Zone-redundant App Service needs Premium v2–v4 and at least two instances; Contributor can't
    create policy assignments (Resource Policy Contributor can); a budget starts on the first of a
    month.
  - Every Bicep block in the lessons builds and lints with no warnings; every workflow validates
    against the GitHub Actions schema.
  - Step 6: home snippet replaced with café Bicep that lints clean; README rewritten with tracks
    and an AZ-900 coverage table; ten glossary names that pointed at two terms fixed.

---

## 1. Where the course is today

| | Today (live, `origin/main` = `3e6a76c`) | After the revamp |
|---|---|---|
| App | content-only repo on the shared shell, `bites` format | same shell, `format: "guided"`, with `tracks` and `kinds` (like Docker and Kubernetes) |
| Structure | 12 topics of 8–16 bites, no tracks | 3 tracks, 23 chapters |
| Lessons | 113 bites of 416–646 words (59.3k words, 3–4 min each) | 84 lessons of about 900–1,200 words (6–8 min) |
| Lesson frame | *In one line / The idea / See it / Go deeper / Watch out / Remember* | *Why you need it* → noun sections → *Common mistakes* → *Recap* |
| Kinds | concept 48, technique 24, tool 20, pattern 13, pitfall 6, api 2 | Concept, How-to, Project, Fix it |
| Quiz | 130 questions (10 per topic, 20 for the last), exactly 26 of each question type | about 260 (at least 8 per chapter), each checked against the new text |
| Glossary | none | `content/glossary.json`, about 200 terms |
| Examples | names change from bite to bite: `rg-learning-portal` (144 times), `vm-web-prod`, `aci-demo-app`, `func-order-processor-001`, `sql-portal-prod-001`, `contoso`, `myVM` | one running example: Corner Café's ordering app (see §3) |
| Code | in **80 of 113 bites** multi-line `az` commands lost their line breaks (`az vm create   --resource-group rg-learning-portal   --name vm-web-prod   --image ...` on one line): hard to read and far too wide on a phone | one option per line with `\`, at most 25 lines per block, every command and template checked (see §5) |
| Diagrams | box-drawing ASCII art in 34 bites | stepped diagrams and small tables where they help |
| Currency | lessons never say which CLI version or date they describe; Bicep examples pin 2023 API versions; the README says the facts come from "Microsoft Certified Azure Solutions Architect standards, and real-world enterprise production operations" (no sources) | facts checked on Microsoft Learn as of December 2026; every version- or date-dependent claim says so (see §5) |

**Problems found (the same kind Docker and Kubernetes had):**

- **Wording.** Bites read like reference notes. The first one, `cloud-computing-principles`,
  explains resource pooling as "Multi-tenant architecture dynamically assigns physical resources to
  meet customer demand without exposing physical hardware boundaries", and its *See it* already runs
  `az group list` with a `--query` filter, before the CLI, resource groups or queries are taught.
- **Topics are buckets, not steps.** The last topic has 16 bites mixing cost, policy, locks,
  Defender, Sentinel, encryption, Zero Trust, SLAs, backup, autoscale, the Well-Architected
  Framework and the capstone. Cost tools, which a beginner needs on day one to avoid a surprise
  bill, come last of all.
- **The same idea in several places.** Scaling: `vertical-vs-horizontal-autoscale-rules`,
  `app-service-scaling-up-and-out`, `virtual-machine-scale-sets` in three topics. Credentials:
  `avoiding-hardcoded-credentials`, `managed-identities-for-azure-resources`,
  `app-service-key-vault-references`, `storage-security-and-entra-id-rbac`. Two bites repeat a
  paragraph in other words (`deploying-vms-with-azure-cli` explains `--custom-data` twice).
- **Pitfalls as lessons.** 6 *pitfall* bites and 2 *api* reference bites belong in *Common
  mistakes* sections or in a few real *Fix it* lessons.
- **Out of date** (checked today, see §5): the Functions bite creates a Consumption-plan app on Node.js 20
  (`--consumption-plan-location ... --runtime-version 20`), but the Consumption plan is now called
  legacy, Flex Consumption is the recommended plan, and Linux Consumption retires on 30 September
  2028 with Node.js 22 as its last version; the AKS bite offers
  kubenet without saying it retires on 31 March 2028; the Sentinel bite doesn't mention the move to
  the Defender portal; VM examples use the `Ubuntu2204`, `Debian11` and `Win2022Datacenter` image
  aliases (current aliases checked at step 0); nothing says that new virtual networks are now
  private by default.
- **No running example.** The learner never sees one app go from a single resource to a secured,
  monitored, automated production setup.
- **Small gaps.** Azure Virtual Desktop, Storage Explorer, Data Box, external identities (B2B) and
  defence in depth are never mentioned, though they are in the AZ-900 outline (confirmed against
  the current study guide at step 0).

**Repository notes.** The local `azure/` checkout is on `main` = `origin/main` (`3e6a76c`), clean,
with no other remote branches: no half-done work to watch out for. `.github/workflows/deploy.yml`
already calls the shell's reusable workflow. `prompts/azure-authoring-prompt.md` and
`prompts/azure-study-pathway.md` still describe the React app of August 2026. Progress from the old
React app is stored under `azure-learning-progress` with ids `lesson-01` … `lesson-24`
(`content/legacy.json` maps them to bites today; checked at step 1). The portal card still says
"113 short lessons", 8 hours.

---

## 2. Rules for every lesson (as in the Docker and Kubernetes revamps)

- **Chapter and lesson titles are nouns** (*Regions*, *Resource groups*, *Managed identities*),
  never commands, questions or "Pitfall: ..." titles.
- **One lesson covers one small topic in full, and each idea is taught once.** Later lessons link
  back instead of re-explaining (roles are taught in 13.3; 13.4 and 15.2 only use them). Each new
  lesson lists the old bite slugs it replaces in `aliases`, so every old link and every learner's
  progress keeps working.
- **Length:** 900–1,200 words (6–8 minutes). If a topic needs more, split it; never pad.
- **Frame:** *Why you need it* (a real problem at the café) → sections named by nouns, each
  starting with `> **Key idea:** ... **one bold word** ...` → *Common mistakes* (1–5) → *Recap*
  (3–6 points) → closing line "**You now know ...** Next, ...". How-to lessons have a `## Try it`;
  projects use the fixed project sections; Fix-it lessons use *What you see / Why it happens / How
  to fix it / Recap*.
- **Plain language:** every term is explained in normal words the first time it appears; no lesson
  uses a term that a later lesson teaches. `> **You might think:** / > **Actually:**` for the
  classic myths, each "Actually" backed by a sentence in the docs: "the cloud is always cheaper",
  "shutting a VM down from inside stops the bill", "a resource group's location is where its
  resources run", "geo-redundant storage is a backup", "an Owner can read every blob", "a budget
  stops spending", "an SLA means the service never goes down", "Azure AD and Microsoft Entra ID are
  different products".
- **Dates and versions:** Azure has no single version number, so every claim that can change says
  when it was true ("as of December 2026"), names the tool version where it matters ("Azure CLI
  2.9x"), and gives dates for retirements. Each such fact goes into the "where volatile facts live"
  table of the authoring prompt (step 6), so a later update knows what to re-check.
- **No prices.** Prices differ by region and currency and change often: lessons say which tier is
  free or cheapest and why something costs more, and link the Pricing calculator. No invented
  numbers of any kind (sizes, times, limits); a limit is quoted only with its page.
- **CLI first, portal where it helps:** commands are repeatable and checkable; portal steps only
  for orientation (2.3) or where the CLI is awkward (budgets, 5.2), described with the docs'
  current labels. No screenshots.
- **Cost safety:** every hands-on lesson says what its resources cost in words (free tier,
  cheapest tier) and ends by deleting its resource group; the budget comes in 5.2, before anything
  costs money.
- **Visuals only where they help:** stepped diagrams (`@steps`, at most 3 actors) for a request
  through Azure Resource Manager, a zone failure, a deployment slot swap, a managed identity getting
  a token, a request through a private endpoint, an OIDC sign-in from GitHub; small tables (at most
  3–4 short columns) instead of ASCII boxes.
- **Code blocks:** files start with their path (`// main.bicep`, `# .github/workflows/deploy.yml`,
  `// server.js`) so the shell shows a file tab; terminal commands are `bash` blocks, one option per
  line, at most 25 lines. Output goes in a `text` block, only where it was produced or where the
  docs show it (see §5).

---

## 3. The running example: Corner Café's ordering app

The same café as the Angular, Docker, Kubernetes, Clean Architecture and Kafka courses. Its
ordering app runs on a small server in the back office: when that server breaks at lunchtime,
nobody can order; a holiday rush is more than it can take; a second shop is opening; and the owner
wants to know what IT costs each month. Moving to the cloud is the answer this course follows.

- **The app** (the same as in the Docker course, but nobody needs that course except for chapter
  15): `web`, the menu page and order form (static files); `api`, a small **Node.js** program
  (`node:http` plus `pg`: `GET /menu`, `POST /orders`, `GET /health`); `db`, **PostgreSQL**.
  Lessons give the few files they need.
- **Where each part lands:** the menu page as a static website in a storage account (5.3); the API
  first on a virtual machine (6.2, "lift and shift"), then on App Service (7.2); orders in Azure
  Database for PostgreSQL (10.2); menu photos in Blob storage (9.3) and old receipts archived (9.4);
  the nightly sales report and kitchen notices as Azure Functions (8.2); the database password in Key
  Vault and the API's own identity (13.4, 14.1). Track 2 ends with all of it together (14.3).
- **Track 3 grows it:** the café's container image on Container Apps (15.4), a loyalty-card history
  in Cosmos DB (16.x), logs, traces and alerts (17), everything in Bicep (18), deployed by GitHub
  Actions without stored secrets (19), policies and locks (21), autoscale for the lunch rush (22.2),
  backups and a recovery drill (22.4), and the final project (23.3).
- **Names** follow the Cloud Adoption Framework abbreviations: `rg-cafe-dev`, `app-cafe-api`,
  `psql-cafe`, `kv-cafe-<suffix>`, `stcafe<suffix>`, `func-cafe-reports`, `vnet-cafe`, `log-cafe`,
  `appi-cafe`, `crcafe<suffix>`. One region, chosen at step 0 (has availability zones and every
  service the course uses), kept in a `LOCATION` variable so learners can pick their own.
- **Pressure points:** the back-office server that dies at lunch (1.1), a surprise bill (5.2, 6.4),
  a datacenter outage (3.2), "Application Error" after a deploy (7.4), a deploy that breaks the site
  at lunchtime (7.3), the API that can't reach the database (11.3), the database open to the
  internet (11.4), the manager who should only read (13.3), the password pushed to GitHub (14.2),
  the lunch rush (22.2), someone deleting production (21.2), a whole region down (22.4).

Track 1 gets the café's menu page live on Azure with a budget watching the bill. Track 2 runs the
whole ordering app on Azure. Track 3 secures, automates, monitors and scales it.

---

## 4. Outline: 3 tracks, 23 chapters, 84 lessons (85 as built: the final project became 23.3 + 23.4)

Kinds are the shell's guided kinds: Concept, How-to, Project, Fix it. "From" = the old bites whose
content moves into the new lesson: each of the 113 bites is used **exactly once**, so it becomes one
`alias` (checked with a script; the outline data is in the session scratchpad and becomes
`revamp/outline.json` at step 1). Where a new lesson is mostly one old bite, it may keep that bite's
slug so the old URL opens it directly (decided at step 1).

### Track 1: Foundations (beginner)
*From "what is the cloud" to the café's menu page live on Azure, with a budget watching the bill.*

#### 1. Cloud computing
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 1.1 | **Cloud computing** | Concept | The café's back-office server and what goes wrong (it dies at lunch, the holiday rush, buying hardware up front); renting computing over the internet; the five NIST characteristics in plain words; CapEx vs. OpEx and paying for what you use; scalability vs. elasticity; why the cloud isn't automatically cheaper. | cloud-computing-principles, capex-vs-opex-economics |
| 1.2 | **Cloud service models** | Concept | IaaS, PaaS and SaaS through one question: who looks after what? The shared responsibility table (what moves to Microsoft, what is always yours: data, accounts, devices); serverless as PaaS taken further; where the café's ordering app could run. | cloud-service-models-iaas-paas-saas, shared-responsibility-model |
| 1.3 | **Cloud deployment models** | Concept | Public, private, hybrid and multicloud; when each makes sense; Azure Arc in one paragraph; which one the café is choosing. | cloud-deployment-models |

#### 2. Azure
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 2.1 | **Microsoft Azure** | Concept | What Azure is (Microsoft's public cloud: datacenters, a global network, hundreds of services); the main service groups; how Azure relates to Microsoft 365 and Entra ID (formerly Azure AD). | what-is-azure |
| 2.2 | **Accounts, tenants and subscriptions** | Concept | Your sign-in, the Microsoft Entra tenant, the subscription (billing and access boundary), several subscriptions for dev and prod; the free account (credit, free services, spending limit, what happens when it ends). | azure-subscriptions-and-accounts |
| 2.3 | **The Azure portal and Cloud Shell** | How-to | Signing in (multifactor sign-in is required for Azure); a tour of the portal (search, resource groups, Cost Management); Cloud Shell with Bash; Azure PowerShell and the mobile app in brief; when to click and when to script. | azure-management-tools-portal-cli-powershell |
| 2.4 | **The Azure CLI** | How-to | Install or use Cloud Shell; `az login` and choosing a subscription; the shape of a command (group, command, parameters); `--output table`, `--query`, `--help`, `az find`; line breaks in Bash vs. PowerShell. | azure-cli-authentication-and-commands |

#### 3. Global infrastructure
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 3.1 | **Regions** | Concept | Datacenter, region, geography; not every service is in every region; region pairs and regions without a pair; sovereign clouds (Azure Government, Azure operated by 21Vianet) and data residency; choosing a region for the café (distance to customers, data rules, services, price). | azure-regions-and-geographies, region-pairs-and-sovereignty, selecting-azure-regions |
| 3.2 | **Availability zones** | Concept | Separate datacenters inside a region; zonal vs. zone-redundant resources; not every region has zones; what happens when one zone fails (stepped diagram). | availability-zones-and-datacenter-resilience |

#### 4. Resources
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 4.1 | **The resource hierarchy** | Concept | Management groups → subscriptions → resource groups → resources; settings such as access and policies flow down; the café's layout (one subscription per environment). | azure-resource-hierarchy |
| 4.2 | **Resource groups** | How-to | Create `rg-cafe-dev`; group by lifecycle; a resource lives in exactly one group; deleting a group deletes everything in it; the group's own location. | resource-groups-lifecycle |
| 4.3 | **Azure Resource Manager** | Concept | One front door for the portal, the CLI, Bicep and the SDKs (stepped diagram: request → sign-in check → access check → resource provider); resource providers and resource IDs; control plane vs. data plane. | azure-resource-manager-control-plane |
| 4.4 | **Names and tags** | How-to | Naming rules (storage accounts: lowercase, globally unique) and the Cloud Adoption Framework abbreviations (`rg-`, `st`, `app-`, `kv-`); tags for environment, owner and cost centre; tags are not inherited by default. | resource-tagging-strategies |

#### 5. Costs
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 5.1 | **Azure pricing** | Concept | What decides the bill (resource type and size, time running, region, data leaving Azure, tier); free services; estimating the café's costs with the Pricing calculator; the TCO calculator in brief. | cloud-cost-estimation-and-pricing-calculator |
| 5.2 | **Budgets and cost alerts** | How-to | Cost Management: cost analysis by resource group and tag; a budget with alert e-mails for the café's subscription; a budget warns, it doesn't stop spending; the free account's spending limit. | azure-cost-management-and-budget-alerts |
| 5.3 | **Project: the café's menu page on Azure** | Project | A tagged resource group, a storage account, the static website feature, upload `index.html`, open the page, look at its cost, delete the group. | static-website-hosting-in-blob-storage |

### Track 2: Building on Azure (intermediate)
*Run the café's ordering app on Azure: compute, storage, databases, networks, identity and secrets.*

#### 6. Virtual machines
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 6.1 | **Compute options** | Concept | Where the café's API could run: virtual machines, App Service, Azure Functions, Container Apps, Container Instances, AKS (Azure Virtual Desktop in one line); a decision flow; the path this track takes. | azure-compute-decision-matrix |
| 6.2 | **Virtual machines** | How-to | `az vm create` for the café API: image, size, SSH keys, what else it creates (disk, network card, network, security group, public address); connect with SSH; install with cloud-init (`--custom-data`); outbound access in new networks; Azure Bastion in brief. | deploying-vms-with-azure-cli, connecting-via-ssh-and-bastion |
| 6.3 | **VM sizes and disks** | Concept | How to read a size name (family, vCPUs, version); the B, D, E and F families; resizing; managed disk types and OS vs. data disks. | vm-sizing-and-series-selection, vm-managed-disks-and-storage-types |
| 6.4 | **VM costs** | Concept | Stopped vs. deallocated (what you still pay for); auto-shutdown; Spot VMs and eviction; burstable B-series credits; reservations later (21.3). | vm-lifecycle-and-cost-deallocation, spot-vms-and-burstable-instances |

#### 7. App Service
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 7.1 | **App Service** | Concept | A managed home for web apps and APIs; the App Service plan is what you pay for; tiers (Free to Premium, Isolated), Linux vs. Windows, supported Node.js versions. | app-service-architecture-and-plans |
| 7.2 | **Web apps** | How-to | Deploy the café API (Node.js): create the plan and the web app, zip deploy (or `az webapp up`); app settings become environment variables; the `PORT` the platform gives you; streaming logs. | deploying-apps-to-app-service |
| 7.3 | **Deployment slots** | How-to | A staging slot, test it, swap into production, swap back; settings that stay with a slot; which tiers have slots. | deployment-slots-and-zero-downtime |
| 7.4 | **A web app that won't start** | Fix it | The café API shows "Application Error": reading the log stream and the deployment log; the app listening on the wrong port, a missing app setting, the wrong Node.js version or start command. | *(new)* |
| 7.5 | **Custom domains and certificates** | How-to | `orders.cornercafe.example`: DNS records (CNAME, TXT verification), Azure DNS in brief, a free managed certificate and its limits, HTTPS only. | custom-domains-and-managed-tls |

#### 8. Azure Functions
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 8.1 | **Azure Functions** | Concept | Code that runs when something happens; triggers and input/output bindings; the café's uses (a new order on a queue → kitchen notice; the nightly sales report on a timer). | azure-functions-event-driven-serverless, functions-triggers-and-bindings |
| 8.2 | **Function apps** | How-to | Azure Functions Core Tools and the Node.js v4 programming model; an HTTP function and a timer function run locally with the Azurite storage emulator; publish to a Flex Consumption function app. | creating-functions-with-azure-cli |
| 8.3 | **Functions hosting plans** | Concept | Flex Consumption, Premium, Dedicated and Container Apps hosting; the legacy Consumption plan and the Linux Consumption retirement (30 September 2028); cold starts and always-ready instances. | functions-hosting-plans-and-cold-starts |

#### 9. Storage
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 9.1 | **Storage accounts** | Concept | One account, several services (Blob, Files, Queue, Table); account types and endpoints; Azure Files shares (SMB, NFS) in one section; tools for moving data (AzCopy, Storage Explorer, File Sync, Data Box, Azure Migrate) in brief. | azure-storage-account-types, azure-files-shares-and-protocols |
| 9.2 | **Storage redundancy** | Concept | LRS, ZRS, GRS, GZRS and read access to the secondary; what each survives (a disk, a zone, a region); what the café picks and why. | storage-replication-lrs-zrs-grs |
| 9.3 | **Blob storage** | How-to | Containers and blobs; upload, list and download the café's menu photos with `az storage blob` and `--auth-mode login`; blob types in brief. | managing-blobs-with-azure-cli |
| 9.4 | **Access tiers and lifecycle** | How-to | Hot, cool, cold and archive (storage price vs. read price, minimum days, rehydration); a lifecycle rule that moves old receipts to cool, then archive, then deletes them. | blob-storage-containers-and-tiers, blob-lifecycle-management-rules |
| 9.5 | **Storage access** | How-to | Microsoft Entra sign-in and roles vs. account keys vs. shared access signatures; a user delegation SAS for one photo, valid for one hour; turning off account keys. | shared-access-signatures-sas, storage-security-and-entra-id-rbac |

#### 10. Relational databases
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 10.1 | **Databases on Azure** | Concept | Managed vs. running your own; relational vs. NoSQL; the Azure SQL family (SQL Database, Managed Instance, SQL Server on a VM), Azure Database for PostgreSQL and MySQL, Cosmos DB; what the café picks. | azure-sql-service-tiers-and-deployment-options |
| 10.2 | **Azure Database for PostgreSQL** | How-to | A flexible server for the café's orders: compute tiers, `az postgres flexible-server create`, firewall rules vs. private access, connecting with `psql`, the API's connection settings. | azure-sql-firewall-and-connectivity |
| 10.3 | **Azure SQL Database** | Concept | DTU vs. vCore, service tiers, the serverless tier that pauses when idle; when the café would choose it instead. | azure-sql-dtu-vs-vcore-purchasing-models, azure-sql-serverless-and-auto-pause |
| 10.4 | **Database backups** | Concept | Automatic backups and how long they are kept; point-in-time restore to a new server; geo-restore; the same ideas for PostgreSQL and Azure SQL. | azure-sql-automated-backups-and-recovery |

#### 11. Virtual networks
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 11.1 | **Virtual networks** | How-to | Address ranges in plain words (CIDR), subnets and the five addresses Azure keeps; the café's network (web, app, data subnets); create it with the CLI; outbound internet from private subnets (NAT gateway). | virtual-networks-and-subnet-design, creating-vnets-and-subnets-with-azure-cli |
| 11.2 | **Network security groups** | How-to | Rules (priority, source, port, allow/deny), the default rules, service tags; only the web tier open to the internet; application security groups in brief. | network-security-groups-and-security-rules |
| 11.3 | **Traffic that doesn't arrive** | Fix it | The API can't reach the database: rule priority, subnet vs. network-card groups, effective security rules, IP flow verify in Network Watcher. | nsg-troubleshooting-and-effective-security-rules |
| 11.4 | **Private endpoints** | How-to | Take the database and storage off the internet: a private endpoint, Private Link, the private DNS zone; service endpoints compared. | private-endpoints-and-private-link |

#### 12. Connectivity
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 12.1 | **Load balancing** | Concept | Azure Load Balancer, Application Gateway (with a web application firewall), Front Door and Traffic Manager: regional vs. global, network vs. HTTP; one table to choose. | azure-load-balancer-vs-application-gateway, azure-front-door-and-traffic-manager |
| 12.2 | **Connecting networks** | Concept | Virtual network peering and hub-and-spoke; VPN Gateway (site-to-site, point-to-site) and ExpressRoute for the café's shops and office; Azure DNS in brief. | vnet-peering-hub-and-spoke-architecture, hybrid-connectivity-vpn-and-expressroute |

#### 13. Identity and access
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 13.1 | **Microsoft Entra ID** | Concept | Users, groups and applications in a tenant; single sign-on; guests from other organisations (B2B); Microsoft Entra Domain Services in one line. | microsoft-entra-id-fundamentals |
| 13.2 | **Sign-in security** | Concept | Authentication vs. authorization; multifactor authentication and passwordless sign-in; Conditional Access (and the licence it needs); Azure's mandatory MFA. | authentication-vs-authorization-in-cloud, mfa-and-conditional-access-policies |
| 13.3 | **Azure RBAC** | How-to | Role definitions, assignments and scope; Reader for the café's manager, Contributor for developers; `az role assignment create`; least privilege; RBAC vs. Entra roles. | azure-role-based-access-control-rbac |
| 13.4 | **Managed identities** | How-to | The API reads menu photos without a key: a system-assigned identity, a role on the storage account; user-assigned identities; how the code gets a token (`DefaultAzureCredential`). | managed-identities-for-azure-resources |
| 13.5 | **Access denied** | Fix it | `AuthorizationFailed` and 403 errors: no role, the wrong scope, a management role used for data (an Owner who can't read blobs), a new assignment that hasn't taken effect yet. | *(new)* |

#### 14. Secrets and configuration
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 14.1 | **Azure Key Vault** | How-to | Secrets, keys and certificates; the RBAC permission model; soft delete and purge protection; the database password as a Key Vault reference in the web app's settings; App Configuration for settings that aren't secret. | azure-key-vault-secrets-keys-certificates, app-service-key-vault-references, azure-app-configuration-centralized-settings |
| 14.2 | **A leaked secret** | Fix it | A connection string pushed to GitHub: what to do first (rotate), removing it, moving to Key Vault or a managed identity, secret scanning. | avoiding-hardcoded-credentials |
| 14.3 | **Project: the café's ordering app on Azure** | Project | Web app for the API with a managed identity, PostgreSQL flexible server, the password in Key Vault, menu photos in Blob storage, the nightly report as a function, tags and a budget; delete it all at the end. | *(new)* |

### Track 3: Azure in production (advanced)
*Deep dives, picked as you need them: containers, monitoring, infrastructure as code, CI/CD, security, governance and reliability. Chapters 15–22 can be taken in any order (19 builds on 18); chapter 23 comes last.*

#### 15. Containers
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 15.1 | **Containers on Azure** | Concept | Container Instances, Container Apps, AKS and App Service for containers compared; which one fits the café's image from the Docker course. | azure-container-options-decision-guide |
| 15.2 | **Azure Container Registry** | How-to | A private registry for the café image: push, or build in Azure with `az acr build`; tiers; pulling with a managed identity (AcrPull); image scanning with Defender for Containers. | azure-container-registry-acr-basics, container-security-and-acr-vulnerability-scanning |
| 15.3 | **Azure Container Instances** | How-to | Run the café API image in one command; restart policy, environment variables, a DNS name; when ACI is enough and when it isn't. | deploying-single-containers-with-aci |
| 15.4 | **Azure Container Apps** | How-to | Environment, app, ingress, revisions; scale rules (KEDA) and scale to zero; Dapr in brief; the café API from ACR. | azure-container-apps-serverless-containers, container-apps-dapr-and-keda-integration |
| 15.5 | **Azure Kubernetes Service** | Concept | What AKS runs for you (control plane) and what is yours (node pools, upgrades); networking (Azure CNI Overlay; kubenet retires 31 March 2028); links to the Kubernetes course. | azure-kubernetes-service-aks-architecture, aks-cluster-networking-and-ingress |

#### 16. Azure Cosmos DB
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 16.1 | **Azure Cosmos DB** | Concept | Accounts, databases, containers and items; the APIs (NoSQL, MongoDB, Cassandra, Gremlin, Table); request units; provisioned, autoscale and serverless throughput; the café's loyalty card history. | cosmos-db-architecture-and-multi-model-apis, request-units-and-capacity-planning |
| 16.2 | **Partition keys** | Concept | Logical and physical partitions; a hot partition; choosing a key for the loyalty data (`/customerId` vs. `/shopId` vs. the date). | cosmos-db-partition-key-selection |
| 16.3 | **Consistency and global distribution** | Concept | Adding regions; the five consistency levels from strong to eventual, with Session as the default; multi-region writes and conflicts. | cosmos-db-five-consistency-levels, cosmos-db-global-distribution-and-multi-write |

#### 17. Monitoring
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 17.1 | **Azure Monitor** | Concept | Metrics vs. logs; the activity log; Service Health and Azure Advisor; where each signal goes. | azure-monitor-architecture-metrics-and-logs |
| 17.2 | **Log Analytics** | How-to | A workspace for the café; diagnostic settings that send resource logs there; tables, retention and cost. | log-analytics-workspaces-and-data-ingestion, diagnostic-settings-configuration |
| 17.3 | **KQL** | How-to | Kusto Query Language on the café's logs: `where`, `project`, `summarize`, `bin`, `render`; from a query to a workbook or dashboard. | querying-logs-with-kusto-query-language-kql, dashboards-and-workbooks-visualization |
| 17.4 | **Application Insights** | How-to | The café API with the Azure Monitor OpenTelemetry Distro for Node.js; the connection string; requests, dependencies, exceptions; the application map and a trace across the API and the database. | application-insights-apm-and-distributed-tracing |
| 17.5 | **Alerts** | How-to | Metric and log alerts, action groups; thresholds that matter (failed orders, not CPU spikes); avoiding alert fatigue. | azure-monitor-alerts-and-action-groups, alert-fatigue-and-threshold-tuning |

#### 18. Infrastructure as code
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 18.1 | **Infrastructure as code** | Concept | Declarative files instead of clicks; ARM templates and Bicep (Bicep compiles to ARM JSON); idempotent deployments; Terraform in brief. | infrastructure-as-code-arm-vs-bicep |
| 18.2 | **Bicep files** | How-to | Resources, parameters, variables, outputs and decorators: the café's storage account and App Service plan in Bicep; `bicep build` and the linter. | writing-bicep-declarative-templates, bicep-parameters-variables-and-outputs |
| 18.3 | **Bicep deployments** | How-to | `az deployment group create` with a `.bicepparam` file; what-if before every change; running it twice changes nothing; incremental vs. complete mode. | deploying-bicep-with-azure-cli, what-if-operation-and-idempotency |
| 18.4 | **Bicep modules** | How-to | Split the café's template into modules; module registries; Azure Verified Modules. | bicep-modules-and-reusable-infrastructure |

#### 19. CI/CD
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 19.1 | **Delivery pipelines on Azure** | Concept | Build, test, deploy; GitHub Actions and Azure Pipelines; infrastructure and app in one pipeline; links to the CI/CD Pipelines course. | cicd-fundamentals-github-actions-and-azure-pipelines |
| 19.2 | **Workload identity federation** | How-to | GitHub signs in to Azure without a stored secret: an app registration or user-assigned identity with a federated credential, `permissions: id-token: write`, `azure/login`. | oidc-workload-identity-federation |
| 19.3 | **Deployment workflows** | How-to | A workflow that deploys the Bicep files and then the café API; GitHub environments with required reviewers for production. | github-actions-azure-deployment-workflow, deployment-environments-and-manual-approvals |

#### 20. Security
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 20.1 | **Zero Trust** | Concept | Verify explicitly, least privilege, assume breach; defence in depth layer by layer, mapped to what the café already has. | zero-trust-architecture-in-azure |
| 20.2 | **Encryption** | Concept | Encryption at rest (on by default, platform-managed vs. customer-managed keys) and in transit (TLS versions); where Key Vault fits. | azure-data-encryption-at-rest-and-in-transit |
| 20.3 | **Microsoft Defender for Cloud** | How-to | Secure score and recommendations for the café's subscription; Defender plans; Microsoft Sentinel for security teams (SIEM) and its move to the Defender portal. | microsoft-defender-for-cloud-and-secure-score, microsoft-sentinel-cloud-native-siem |

#### 21. Governance and cost
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 21.1 | **Azure Policy** | How-to | Definitions, initiatives, assignments and effects (deny, audit, modify); "allowed locations" and "require a tag" for the café; compliance results; Microsoft Purview in one line. | azure-policy-and-compliance-enforcement |
| 21.2 | **Resource locks** | How-to | CanNotDelete and ReadOnly on the production resource group; who can remove a lock; what ReadOnly breaks. | resource-locks-preventing-accidental-deletion |
| 21.3 | **Reservations and savings plans** | Concept | Committing for one or three years; reservations vs. savings plans; when the café's steady database and web app qualify and when they don't. | azure-reservations-and-savings-plans |

#### 22. Reliability
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 22.1 | **SLAs and composite availability** | Concept | What an SLA promises (and pays back); multiplying SLAs for the café's chain of services; how zones and a second region raise it. | azure-slas-and-composite-availability |
| 22.2 | **Autoscaling** | How-to | Scale up vs. scale out; an App Service autoscale rule for the lunch rush; cool-down and scale-in rules. | vertical-vs-horizontal-autoscale-rules, app-service-scaling-up-and-out |
| 22.3 | **Virtual machine scale sets** | Concept | Identical VMs as one group; autoscale, spreading across zones, rolling upgrades; when the café would need them instead of App Service. | virtual-machine-scale-sets |
| 22.4 | **Backup and disaster recovery** | Concept | RTO and RPO for the café; Azure Backup (vaults, policies), Azure Site Recovery; a recovery drill. | recovery-objectives-rto-and-rpo, azure-backup-and-azure-site-recovery |

#### 23. Architecture
| # | Lesson | Kind | Content | From (old bites) |
|---|---|---|---|---|
| 23.1 | **Azure Well-Architected Framework** | Concept | The five pillars (reliability, security, cost optimization, operational excellence, performance efficiency) as questions to ask about the café; the trade-offs between them; the assessment. | well-architected-framework-five-pillars |
| 23.2 | **Cloud Adoption Framework** | Concept | The adoption journey and its methodologies; landing zones; how management groups, policies and naming fit together for a growing business. | cloud-adoption-framework-guidance |
| 23.3 | **Project: the café in production** | Project | The whole app from Bicep modules: web app with slots and autoscale, PostgreSQL behind a private endpoint, Key Vault, managed identities, Application Insights and alerts, a policy, a budget, backups, and a GitHub workflow with OIDC; a Well-Architected review of the result. | cloud-architecture-capstone-solution-design |

**Totals:**

| Track | Chapters | Lessons |
|---|---|---|
| 1. Foundations | 1–5 | 16 |
| 2. Building on Azure | 6–14 | 35 |
| 3. Azure in production | 15–23 | 33 |
| **Total** | **23** | **84** |

Kinds: 41 Concept, 36 How-to, 3 Project, 4 Fix it. About 10 hours of reading, more with the hands-on parts.

Three lessons have no bite behind them: the project 14.3 and the Fix-it lessons 7.4 (*A web app
that won't start*) and 13.5 (*Access denied*). The other two Fix-its (11.3, 14.2) come from old
pitfall bites; the remaining four pitfall bites become *Common mistakes* sections (in 6.4, 9.5,
15.2 and 17.5).

### 4.1 Old React lessons and where they go (`content/legacy.json`)

The course was a React app with 24 long lessons before the bites; `legacy.json` maps them to bites
today and is rewritten to map them to the new lessons. The first lesson listed is where the old URL
lands; old `/quiz` URLs go to that lesson's chapter. Bite URLs and bite progress follow the
`aliases`. No old React slug is also a bite slug (checked).

| Old | Slug | → New |
|---|---|---|
| L1 | `what-is-cloud-computing` | 1.1, 1.2, 1.3 |
| L2 | `what-is-azure-and-getting-started` | 2.1, 2.2, 2.3, 2.4 |
| L3 | `azure-global-infrastructure` | 3.1, 3.2 |
| L4 | `resource-management-and-arm` | 4.1, 4.2, 4.3, 4.4 |
| L5 | `core-compute-overview` | 6.1, 6.4, 22.3 |
| L6 | `core-storage-overview` | 9.1, 9.2 |
| L7 | `core-networking-overview` | 11.1, 11.2, 12.1, 12.2 |
| L8 | `identity-and-access` | 13.1, 13.2, 13.3 |
| L9 | `deploy-a-virtual-machine` | 6.2, 6.3, 6.4 |
| L10 | `host-web-apps-with-app-service` | 7.1, 7.2, 7.3, 7.5, 22.2 |
| L11 | `serverless-with-azure-functions` | 8.1, 8.2, 8.3 |
| L12 | `store-data-with-blob-storage` | 5.3, 9.3, 9.4, 9.5 |
| L13 | `relational-data-with-azure-sql` | 10.1, 10.2, 10.3, 10.4 |
| L14 | `nosql-with-cosmos-db` | 16.1, 16.2, 16.3 |
| L15 | `networking-hands-on` | 11.1, 11.3, 11.4, 12.2 |
| L16 | `secrets-and-configuration-with-key-vault` | 13.4, 14.1, 14.2 |
| L17 | `monitoring-and-observability` | 17.1, 17.2, 17.3, 17.4, 17.5 |
| L18 | `containers-on-azure` | 15.1, 15.2, 15.3, 15.4, 15.5 |
| L19 | `infrastructure-as-code-with-bicep` | 18.1, 18.2, 18.3, 18.4 |
| L20 | `cicd-to-azure` | 19.1, 19.2, 19.3 |
| L21 | `cost-management-and-governance` | 5.1, 5.2, 21.1, 21.2, 21.3 |
| L22 | `security-in-azure` | 20.1, 20.2, 20.3 |
| L23 | `reliability-and-scaling` | 22.1, 22.2, 22.4 |
| L24 | `well-architected-and-capstone` | 23.1, 23.2, 23.3, 23.4 |

---

## 5. How facts and code are checked (the "no-hallucination" contract)

**Sources:** primary ones only: learn.microsoft.com (Azure docs, the Azure CLI reference, Bicep
docs and the resource reference, Microsoft Entra docs, Well-Architected Framework, Cloud Adoption
Framework, the AZ-900 study guide), Microsoft's SLA page and Azure Updates retirement notices,
azure.microsoft.com only for what is free, the GitHub repositories of Azure/bicep, Azure/Azurite,
Azure/azure-functions-core-tools and the `azure/*` GitHub Actions (their `action.yml`), nodejs.org
and postgresql.org for supported versions. A claim that cannot be checked is left out.

**Found today (2026-12-02) through Microsoft Learn searches; each is re-read on its page at step 0
before a lesson relies on it:**

| Fact | Where |
|---|---|
| Linux Consumption (Functions) retires 30 September 2028; Flex Consumption is the recommended plan; Node.js 22 is the last version on Linux Consumption; Node.js 24 is GA (support until 30 April 2028), 26 in preview on Linux; only runtime 4.x is supported | Functions docs: Consumption plan (legacy), supported languages |
| New virtual networks are private by default for network API versions released after 31 March 2026 (subnets get `defaultOutboundAccess: false`); existing networks are unchanged | Virtual Network docs: default outbound access |
| Mandatory MFA phase 2: since 1 October 2025, create/update/delete through Azure CLI, Azure PowerShell, IaC tools and REST needs MFA (reads don't); Azure CLI 2.76 or later recommended; workload identities are out of scope | Entra docs: mandatory MFA |
| AKS stops supporting kubenet on 31 March 2028 (move to Azure CNI Overlay) | AKS docs: legacy CNI |
| Sentinel's Azure portal experience: supported until 31 March 2027, then Defender portal only (one Sentinel page still says July 2026: confirm on the retirement page) | Unified security operations "What's new" |
| AZ-900 study guide as of 20 July 2026: cloud concepts 25–30 %, architecture and services 35–40 %, management and governance 30–35 % | AZ-900 study guide |
| Free account: credit for the first 30 days, some services free for 12 months, always-free services; services stop when the credit ends unless you upgrade | Cost Management docs, free account page |
| Azure CLI 2.90.0 is in Cloud Shell (September 2026 notes); the CLI release notes have entries up to 17 November 2026 (exact latest at step 0) | Cloud Shell and Azure CLI release notes |
| Bicep: GitHub marks v0.49.2 as the latest release (to confirm on the live page) | github.com/Azure/bicep |
| Azurite emulates Blob, Queue and Table storage, not Azure Files | Azurite docs |

**To check at step 0:** the exact Azure CLI and Bicep versions and how to install them on Windows
without admin rights (CLI ZIP package); current VM image aliases and the default size of
`az vm create`; what `az vm create` does about outbound access in a new network; Node.js versions on
App Service (Linux) and whether `az webapp up` still suits Node.js; Flex Consumption create
commands; Functions Core Tools version and the Node.js v4 model templates; Azure Database for
PostgreSQL flexible server versions, tiers and free offer; Azure SQL Database free offer; Cosmos DB
free tier and serverless, and which APIs are current; Basic Load Balancer and Basic public IP
retirements; Application Insights connection strings and the OpenTelemetry Distro for Node.js; the
Log Analytics agent retirement; Azure Blueprints' status; the Cloud Adoption Framework's current
methodologies; Cloud Shell without a storage account; App Service managed certificate limits; the
latest majors of `azure/login` and the deploy actions; the TCO calculator; the AZ-900 skills list
item by item (for the coverage table in the README).

**What this machine has:** Node 24.22, Python 3.11, .NET SDK 10.0.401, Windows PowerShell 5.1. No
Azure CLI, Bicep, Functions Core Tools, Azurite, Docker or PowerShell 7, and no Azure subscription
signed in. So nothing can be created in Azure without you (decision 1).

**How lessons are checked** (assuming decision 1 = (b), the recommendation):

- **Every `az` command and option** is checked against `az <command> --help` of the current Azure
  CLI installed in the scratchpad (no sign-in needed) and its reference page. Output of commands
  that talk to Azure follows the docs' examples with the café's names, introduced as "something
  like this", with the values that differ named (ids, IP addresses, times). No invented output.
- **Every Bicep file compiles** with the Bicep CLI (`bicep build`, `bicep lint`,
  `bicep build-params`): resource types, API versions and property names are checked against
  Bicep's built-in type definitions, linter warnings are real, and the ARM JSON shown in 18.1 is
  the real compiler output. What-if and deployment output come from the docs.
- **Blob storage runs for real** against Azurite (Microsoft's storage emulator): container, upload,
  list, download and SAS commands in 9.3 and 9.5 show real output. What Azurite doesn't do (static
  websites, lifecycle rules, redundancy) comes from the docs.
- **Functions run for real** with Azure Functions Core Tools and the Node.js v4 model, against
  Azurite: `func init`, `func new`, `func start`, an HTTP function called with `curl`, a timer
  function firing (8.2).
- **The café's own code** (the Node.js API, the Azure SDK code for Blob storage, the
  OpenTelemetry setup) runs with local Node where it needs no Azure; code that needs a real sign-in
  (`DefaultAzureCredential`) is checked for syntax and against the SDK docs.
- **KQL queries** are parsed by Microsoft's open-source Kusto.Language parser (.NET, run with the
  installed SDK) against the table schemas from the Azure Monitor table reference: syntax and
  column names are checked; result tables follow the docs.
- **GitHub workflows** are checked against SchemaStore's workflow schema and each action's
  `action.yml`, as in the Docker course.
- **Behaviour claims** (what a deallocated VM still costs, which tiers have slots, which regions
  have zones, how long a role assignment takes to apply) need a sentence on Microsoft Learn that
  says so; SLA numbers and limits are quoted with their page and date, or left out.
- **Quiz:** the 130 old questions are a starting pool only; each kept question is checked against
  the new lesson text.
- Each lesson passes `npm run validate -- ../azure-revamp --strict` (from `course-shell`) and every
  page is checked at 375 px width, from a private detached course-shell worktree
  (`course-shell-azure`, because other revamps share `course-shell`), launch entry
  `azure-revamp-dev` on port **4213** (free today).

---

## 6. Steps (⏸ = stop for your review)

| Step | What | Result |
|---|---|---|
| 0 | Worktree `azure-revamp`, branch `revamp/topics` from `origin/main` (`3e6a76c`); move this plan into it. Lab per decision 1 (downloads checked against their published checksums); the step-0 facts in §5; private course-shell worktree + launch entry. | Clean working copy, lab ready |
| 1 ⏸ | `course.json` → `format: "guided"`, tracks, kinds, keep the brand (`#0067bb` with its current scale; portal colour `#0078D4`), `codeLanguages` bash, powershell, bicep, json, yaml, javascript, kusto, sql, docker; `revamp/outline.json` + `revamp/build.py` (from the Docker revamp) → `content/topics.json`, `content/legacy.json`, `revamp/OUTLINE.md` (plus quiz and glossary from `revamp/quiz/`, `revamp/glossary/`); old bites removed (they stay in git history, titles in `revamp/old/bites.json`), the 130 old questions kept in `revamp/old/`. | You approve the outline |
| 2 ⏸ | Write **2 sample lessons**: 1.2 *Cloud service models* (the most beginner-facing concept: tone, the responsibility table, myth/fact) and 7.2 *Web apps* (a how-to with the café API: commands checked against `--help`, docs-based output). | You approve tone, length, visuals, code |
| 3 | Write Track 1 (chapters 1–5) with quiz and glossary per chapter; commit per chapter. | 16 lessons |
| 4 ⏸ | Short check-in after Track 1. | Feedback applied |
| 5 | Write Track 2 (chapters 6–14), then Track 3 (chapters 15–23); commit per chapter. | 68 more lessons |
| 6 | Quiz pass, glossary, home copy in `course.json` (badge, headline without "five-minute bites", featured lesson and code, quiz preview), README (with an AZ-900 coverage table if decision 5 says so, and without the unsourced accuracy claim), and a guided authoring prompt in `prompts/` with a "where volatile facts live" table (replacing the two React-era prompts). | `validate --strict` passes |
| 7 ⏸ | Full check: every page at 375 px; all 113 bite URLs and all 24 old React URLs (and their `/quiz` URLs) redirect; bite progress and old React progress carried over. | Ready to publish |
| 8 ⏸ | Publish: check the default branch and the `github-pages` environment's branch policy; push to `origin/main`; check the live site; portal card (84 lessons, hours, description; through a temporary worktree of the portal repo, because the root `index.html` is deleted in the local working copy); fast-forward the local `azure/` checkout; remove the launch entry, the private shell worktree and the lab. | Live |

**Dependencies:** none blocking. The Docker, Kubernetes and CI/CD Pipelines courses that lessons
link to are live. Shell `main` (`af8112b`) already has everything: guided format, tracks, glossary,
aliases, legacy redirects and progress import, stepped diagrams, file tabs, myth/fact quotes; Prism
languages come from `codeLanguages` (Prism ships `bicep`, `kusto` and `powershell`).

---

## 7. Decisions for you

1. **How lessons are checked** (the big one).
   (a) **You give me an Azure subscription to work in** (the free account or pay-as-you-go): you
   sign in once in this session (`! az login`, with MFA); I create resources only in `rg-cafe-*`
   resource groups in one region, under a budget alert, and delete each group at the end of its
   chapter. Every command then shows real output. Costs come out of the free credit; expensive
   services (Application Gateway, Azure Firewall, VPN Gateway, ExpressRoute, AKS, Front Door
   Premium, Defender plans, Sentinel) stay docs-only either way.
   (b) **Recommended: local lab + docs**, nothing for you to install or pay. I download into the
   scratchpad, each checked against its published checksum: the Azure CLI (ZIP package), the Bicep
   CLI, Azurite and Azure Functions Core Tools (npm), and the Kusto.Language parser (NuGet). Commands
   are checked against the real CLI's help, Bicep files compile, Blob storage and Functions run for
   real, everything else follows the docs (§5). Can switch to (a) later and replace "something like
   this" output with real output.
   (c) Docs only (what the Docker course did).
2. **The café's database:** Azure Database for PostgreSQL as the hands-on database (recommended:
   the café already uses PostgreSQL in the Docker and Kubernetes courses), with Azure SQL Database
   taught as a concept lesson (10.3); or Azure SQL Database hands-on and PostgreSQL as a mention.
3. **Where the API runs in the Track 2 project:** App Service (recommended: plain code deploy, no
   container knowledge needed, slots and Key Vault references from chapters 7 and 14), or Container
   Apps with the café's image from the Docker course (then the project moves after chapter 15).
4. **Outline size:** 23 chapters / 84 lessons as above (recommended), or about 72 by folding 1.3
   into 1.2, 6.4 into 6.3, 7.5 into 7.2, 8.3 into 8.1, 9.4 into 9.3, 10.4 into 10.2, 12.1 with
   12.2, 15.3 into 15.2, 19.1 into 19.3, 21.2 into 21.1, 22.3 into 22.2 and 23.2 into 23.1 (longer,
   broader lessons).
5. **AZ-900:** cover every item of the current AZ-900 skills list at least briefly and add a table
   in the README mapping each item to its lesson (recommended: the course was built as
   "fundamentals + hands-on"), or don't track the exam.
6. **Shell for commands:** Bash, in Cloud Shell or locally, with one note on PowerShell line breaks
   in 2.4 (recommended: what most Azure docs show, and Cloud Shell needs no install), PowerShell
   first, or both side by side (doubles every command block).
7. **Running example:** Corner Café continued (recommended), or something else?
