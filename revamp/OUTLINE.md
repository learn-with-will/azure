# Azure course outline

Generated from `revamp/outline.json` by `revamp/build.py`. Status: ⬜ to write, ✅ written and checked.
"Old bites" become `aliases` (old URLs and progress move to the new lesson); "Old lessons" are the React-era lessons in `legacy.json`.

## Track: Foundations (beginner)

_From "what is the cloud" to the café's menu page live on Azure, with a budget watching the bill._

### 1. Cloud computing

_What the cloud is, the ways to use it, and why a small business would._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 1.1 | **Cloud computing** | `cloud-computing` | Concept | The café's back-office server and what goes wrong (it dies at lunch, the holiday rush, buying hardware up front); renting computing over the internet; the five NIST characteristics in plain words; CapEx vs. OpEx and paying for what you use; scalability vs. elasticity; why the cloud isn't automatically cheaper. | `cloud-computing-principles`, `capex-vs-opex-economics` | L1 | ✅ |
| 1.2 | **Cloud service models** | `cloud-service-models` | Concept | IaaS, PaaS and SaaS through one question: who looks after what? The shared responsibility table (what moves to Microsoft, what is always yours: data, accounts, devices); serverless as PaaS taken further; where the café's ordering app could run. | `cloud-service-models-iaas-paas-saas`, `shared-responsibility-model` | L1 | ✅ |
| 1.3 | **Cloud deployment models** | `cloud-deployment-models` | Concept | Public, private, hybrid and multicloud; when each makes sense; Azure Arc in one paragraph; which one the café is choosing. | `cloud-deployment-models` | L1 | ✅ |

### 2. Azure

_Microsoft's cloud, your account and subscription, and the tools you use it with._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 2.1 | **Microsoft Azure** | `microsoft-azure` | Concept | What Azure is (Microsoft's public cloud: datacenters, a global network, hundreds of services); the main service groups; how Azure relates to Microsoft 365 and Entra ID (formerly Azure AD). | `what-is-azure` | L2 | ✅ |
| 2.2 | **Accounts, tenants and subscriptions** | `accounts-tenants-and-subscriptions` | Concept | Your sign-in, the Microsoft Entra tenant, the subscription (billing and access boundary), several subscriptions for dev and prod; the free account (credit, free services, spending limit, what happens when it ends). | `azure-subscriptions-and-accounts` | L2 | ✅ |
| 2.3 | **The Azure portal and Cloud Shell** | `azure-portal-and-cloud-shell` | How-to | Signing in (multifactor sign-in is required for Azure); a tour of the portal (search, resource groups, Cost Management); Cloud Shell with Bash; Azure PowerShell and the mobile app in brief; when to click and when to script. | `azure-management-tools-portal-cli-powershell` | L2 | ✅ |
| 2.4 | **The Azure CLI** | `azure-cli` | How-to | Install or use Cloud Shell; `az login` and choosing a subscription; the shape of a command (group, command, parameters); `--output table`, `--query`, `--help`, `az find`; line breaks in Bash vs. PowerShell. | `azure-cli-authentication-and-commands` | L2 | ✅ |

### 3. Global infrastructure

_Where Azure runs: regions, availability zones and region pairs._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 3.1 | **Regions** | `regions` | Concept | Datacenter, region, geography; not every service is in every region; region pairs and regions without a pair; sovereign clouds (Azure Government, Azure operated by 21Vianet) and data residency; choosing a region for the café (distance to customers, data rules, services, price). | `azure-regions-and-geographies`, `region-pairs-and-sovereignty`, `selecting-azure-regions` | L3 | ✅ |
| 3.2 | **Availability zones** | `availability-zones` | Concept | Separate datacenters inside a region; zonal vs. zone-redundant resources; not every region has zones; what happens when one zone fails (stepped diagram). | `availability-zones-and-datacenter-resilience` | L3 | ✅ |

### 4. Resources

_How everything in Azure is organised, named and managed._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 4.1 | **The resource hierarchy** | `resource-hierarchy` | Concept | Management groups → subscriptions → resource groups → resources; settings such as access and policies flow down; the café's layout (one subscription per environment). | `azure-resource-hierarchy` | L4 | ✅ |
| 4.2 | **Resource groups** | `resource-groups` | How-to | Create `rg-cafe-dev`; group by lifecycle; a resource lives in exactly one group; deleting a group deletes everything in it; the group's own location. | `resource-groups-lifecycle` | L4 | ✅ |
| 4.3 | **Azure Resource Manager** | `azure-resource-manager` | Concept | One front door for the portal, the CLI, Bicep and the SDKs (stepped diagram: request → sign-in check → access check → resource provider); resource providers and resource IDs; control plane vs. data plane. | `azure-resource-manager-control-plane` | L4 | ✅ |
| 4.4 | **Names and tags** | `names-and-tags` | How-to | Naming rules (storage accounts: lowercase, globally unique) and the Cloud Adoption Framework abbreviations (`rg-`, `st`, `app-`, `kv-`); tags for environment, owner and cost centre; tags are not inherited by default. | `resource-tagging-strategies` | L4 | ✅ |

### 5. Costs

_Estimating and watching the bill, then a first small project._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 5.1 | **Azure pricing** | `azure-pricing` | Concept | What decides the bill (resource type and size, time running, region, data leaving Azure, tier); free services; estimating the café's costs with the Pricing calculator; the TCO calculator in brief. | `cloud-cost-estimation-and-pricing-calculator` | L21 | ✅ |
| 5.2 | **Budgets and cost alerts** | `budgets-and-cost-alerts` | How-to | Cost Management: cost analysis by resource group and tag; a budget with alert e-mails for the café's subscription; a budget warns, it doesn't stop spending; the free account's spending limit. | `azure-cost-management-and-budget-alerts` | L21 | ✅ |
| 5.3 | **Project: the café's menu page on Azure** | `project-menu-page` | Project | A tagged resource group, a storage account, the static website feature, upload `index.html`, open the page, look at its cost, delete the group. | `static-website-hosting-in-blob-storage` | L12 | ✅ |

## Track: Building on Azure (intermediate)

_Run the café's ordering app on Azure: compute, storage, databases, networks, identity and secrets._

### 6. Virtual machines

_Choosing where code runs, and running it on your own virtual machine._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 6.1 | **Compute options** | `compute-options` | Concept | Where the café's API could run: virtual machines, App Service, Azure Functions, Container Apps, Container Instances, AKS (Azure Virtual Desktop in one line); a decision flow; the path this track takes. | `azure-compute-decision-matrix` | L5 | ✅ |
| 6.2 | **Virtual machines** | `virtual-machines` | How-to | `az vm create` for the café API: image, size, SSH keys, what else it creates (disk, network card, network, security group, public address); connect with SSH; install with cloud-init (`--custom-data`); outbound access in new networks; Azure Bastion in brief. | `deploying-vms-with-azure-cli`, `connecting-via-ssh-and-bastion` | L9 | ✅ |
| 6.3 | **VM sizes and disks** | `vm-sizes-and-disks` | Concept | How to read a size name (family, vCPUs, version); the B, D, E and F families; resizing; managed disk types and OS vs. data disks. | `vm-sizing-and-series-selection`, `vm-managed-disks-and-storage-types` | L9 | ✅ |
| 6.4 | **VM costs** | `vm-costs` | Concept | Stopped vs. deallocated (what you still pay for); auto-shutdown; Spot VMs and eviction; burstable B-series credits; reservations later (21.3). | `vm-lifecycle-and-cost-deallocation`, `spot-vms-and-burstable-instances` | L5, L9 | ✅ |

### 7. App Service

_Hosting the café's API as a managed web app._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 7.1 | **App Service** | `app-service` | Concept | A managed home for web apps and APIs; the App Service plan is what you pay for; tiers (Free to Premium, Isolated), Linux vs. Windows, supported Node.js versions. | `app-service-architecture-and-plans` | L10 | ✅ |
| 7.2 | **Web apps** | `web-apps` | How-to | Deploy the café API (Node.js): create the plan and the web app, zip deploy (or `az webapp up`); app settings become environment variables; the `PORT` the platform gives you; streaming logs. | `deploying-apps-to-app-service` | L10 | ✅ |
| 7.3 | **Deployment slots** | `deployment-slots` | How-to | A staging slot, test it, swap into production, swap back; settings that stay with a slot; which tiers have slots. | `deployment-slots-and-zero-downtime` | L10 | ✅ |
| 7.4 | **A web app that won't start** | `web-app-that-wont-start` | Fix it | The café API shows "Application Error": reading the log stream and the deployment log; the app listening on the wrong port, a missing app setting, the wrong Node.js version or start command. | *(new)* |  | ✅ |
| 7.5 | **Custom domains and certificates** | `custom-domains-and-certificates` | How-to | `orders.cornercafe.example`: DNS records (CNAME, TXT verification), Azure DNS in brief, a free managed certificate and its limits, HTTPS only. | `custom-domains-and-managed-tls` | L10 | ✅ |

### 8. Azure Functions

_Small pieces of code that run when something happens._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 8.1 | **Azure Functions** | `azure-functions` | Concept | Code that runs when something happens; triggers and input/output bindings; the café's uses (a new order on a queue → kitchen notice; the nightly sales report on a timer). | `azure-functions-event-driven-serverless`, `functions-triggers-and-bindings` | L11 | ✅ |
| 8.2 | **Function apps** | `function-apps` | How-to | Azure Functions Core Tools and the Node.js v4 programming model; an HTTP function and a timer function run locally with the Azurite storage emulator; publish to a Flex Consumption function app. | `creating-functions-with-azure-cli` | L11 | ✅ |
| 8.3 | **Functions hosting plans** | `functions-hosting-plans` | Concept | Flex Consumption, Premium, Dedicated and Container Apps hosting; the legacy Consumption plan and the Linux Consumption retirement (30 September 2028); cold starts and always-ready instances. | `functions-hosting-plans-and-cold-starts` | L11 | ✅ |

### 9. Storage

_Storage accounts, blobs, redundancy and who may read what._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 9.1 | **Storage accounts** | `storage-accounts` | Concept | One account, several services (Blob, Files, Queue, Table); account types and endpoints; Azure Files shares (SMB, NFS) in one section; tools for moving data (AzCopy, Storage Explorer, File Sync, Data Box, Azure Migrate) in brief. | `azure-storage-account-types`, `azure-files-shares-and-protocols` | L6 | ✅ |
| 9.2 | **Storage redundancy** | `storage-redundancy` | Concept | LRS, ZRS, GRS, GZRS and read access to the secondary; what each survives (a disk, a zone, a region); what the café picks and why. | `storage-replication-lrs-zrs-grs` | L6 | ✅ |
| 9.3 | **Blob storage** | `blob-storage` | How-to | Containers and blobs; upload, list and download the café's menu photos with `az storage blob` and `--auth-mode login`; blob types in brief. | `managing-blobs-with-azure-cli` | L12 | ✅ |
| 9.4 | **Access tiers and lifecycle** | `access-tiers-and-lifecycle` | How-to | Hot, cool, cold and archive (storage price vs. read price, minimum days, rehydration); a lifecycle rule that moves old receipts to cool, then archive, then deletes them. | `blob-storage-containers-and-tiers`, `blob-lifecycle-management-rules` | L12 | ✅ |
| 9.5 | **Storage access** | `storage-access` | How-to | Microsoft Entra sign-in and roles vs. account keys vs. shared access signatures; a user delegation SAS for one photo, valid for one hour; turning off account keys. | `shared-access-signatures-sas`, `storage-security-and-entra-id-rbac` | L12 | ✅ |

### 10. Relational databases

_Managed PostgreSQL and Azure SQL, and getting data back._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 10.1 | **Databases on Azure** | `databases-on-azure` | Concept | Managed vs. running your own; relational vs. NoSQL; the Azure SQL family (SQL Database, Managed Instance, SQL Server on a VM), Azure Database for PostgreSQL and MySQL, Cosmos DB; what the café picks. | `azure-sql-service-tiers-and-deployment-options` | L13 | ✅ |
| 10.2 | **Azure Database for PostgreSQL** | `azure-database-for-postgresql` | How-to | A flexible server for the café's orders: compute tiers, `az postgres flexible-server create`, firewall rules vs. private access, connecting with `psql`, the API's connection settings. | `azure-sql-firewall-and-connectivity` | L13 | ✅ |
| 10.3 | **Azure SQL Database** | `azure-sql-database` | Concept | DTU vs. vCore, service tiers, the serverless tier that pauses when idle; when the café would choose it instead. | `azure-sql-dtu-vs-vcore-purchasing-models`, `azure-sql-serverless-and-auto-pause` | L13 | ✅ |
| 10.4 | **Database backups** | `database-backups` | Concept | Automatic backups and how long they are kept; point-in-time restore to a new server; geo-restore; the same ideas for PostgreSQL and Azure SQL. | `azure-sql-automated-backups-and-recovery` | L13 | ✅ |

### 11. Virtual networks

_Private networks, security rules and keeping services off the internet._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 11.1 | **Virtual networks** | `virtual-networks` | How-to | Address ranges in plain words (CIDR), subnets and the five addresses Azure keeps; the café's network (web, app, data subnets); create it with the CLI; outbound internet from private subnets (NAT gateway). | `virtual-networks-and-subnet-design`, `creating-vnets-and-subnets-with-azure-cli` | L7, L15 | ✅ |
| 11.2 | **Network security groups** | `network-security-groups` | How-to | Rules (priority, source, port, allow/deny), the default rules, service tags; only the web tier open to the internet; application security groups in brief. | `network-security-groups-and-security-rules` | L7 | ✅ |
| 11.3 | **Traffic that doesn't arrive** | `traffic-that-doesnt-arrive` | Fix it | The API can't reach the database: rule priority, subnet vs. network-card groups, effective security rules, IP flow verify in Network Watcher. | `nsg-troubleshooting-and-effective-security-rules` | L15 | ✅ |
| 11.4 | **Private endpoints** | `private-endpoints` | How-to | Take the database and storage off the internet: a private endpoint, Private Link, the private DNS zone; service endpoints compared. | `private-endpoints-and-private-link` | L15 | ✅ |

### 12. Connectivity

_Spreading traffic and connecting networks to each other and to the shops._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 12.1 | **Load balancing** | `load-balancing` | Concept | Azure Load Balancer, Application Gateway (with a web application firewall), Front Door and Traffic Manager: regional vs. global, network vs. HTTP; one table to choose. | `azure-load-balancer-vs-application-gateway`, `azure-front-door-and-traffic-manager` | L7 | ✅ |
| 12.2 | **Connecting networks** | `connecting-networks` | Concept | Virtual network peering and hub-and-spoke; VPN Gateway (site-to-site, point-to-site) and ExpressRoute for the café's shops and office; Azure DNS in brief. | `vnet-peering-hub-and-spoke-architecture`, `hybrid-connectivity-vpn-and-expressroute` | L7, L15 | ✅ |

### 13. Identity and access

_Who someone is, what they may do, and identities for apps._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 13.1 | **Microsoft Entra ID** | `microsoft-entra-id` | Concept | Users, groups and applications in a tenant; single sign-on; guests from other organisations (B2B); Microsoft Entra Domain Services in one line. | `microsoft-entra-id-fundamentals` | L8 | ✅ |
| 13.2 | **Sign-in security** | `sign-in-security` | Concept | Authentication vs. authorization; multifactor authentication and passwordless sign-in; Conditional Access (and the licence it needs); Azure's mandatory MFA. | `authentication-vs-authorization-in-cloud`, `mfa-and-conditional-access-policies` | L8 | ✅ |
| 13.3 | **Azure RBAC** | `azure-rbac` | How-to | Role definitions, assignments and scope; Reader for the café's manager, Contributor for developers; `az role assignment create`; least privilege; RBAC vs. Entra roles. | `azure-role-based-access-control-rbac` | L8 | ✅ |
| 13.4 | **Managed identities** | `managed-identities` | How-to | The API reads menu photos without a key: a system-assigned identity, a role on the storage account; user-assigned identities; how the code gets a token (`DefaultAzureCredential`). | `managed-identities-for-azure-resources` | L16 | ✅ |
| 13.5 | **Access denied** | `access-denied` | Fix it | `AuthorizationFailed` and 403 errors: no role, the wrong scope, a management role used for data (an Owner who can't read blobs), a new assignment that hasn't taken effect yet. | *(new)* |  | ✅ |

### 14. Secrets and configuration

_Passwords and settings kept out of code, then the whole app together._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 14.1 | **Azure Key Vault** | `azure-key-vault` | How-to | Secrets, keys and certificates; the RBAC permission model; soft delete and purge protection; the database password as a Key Vault reference in the web app's settings; App Configuration for settings that aren't secret. | `azure-key-vault-secrets-keys-certificates`, `app-service-key-vault-references`, `azure-app-configuration-centralized-settings` | L16 | ✅ |
| 14.2 | **A leaked secret** | `a-leaked-secret` | Fix it | A connection string pushed to GitHub: what to do first (rotate), removing it, moving to Key Vault or a managed identity, secret scanning. | `avoiding-hardcoded-credentials` | L16 | ✅ |
| 14.3 | **Project: the café's ordering app on Azure** | `project-ordering-app` | Project | Web app for the API with a managed identity, PostgreSQL flexible server, the password in Key Vault, menu photos in Blob storage, the nightly report as a function, tags and a budget; delete it all at the end. | *(new)* |  | ✅ |

## Track: Azure in production (advanced)

_Deep dives, picked as you need them: containers, monitoring, infrastructure as code, CI/CD, security, governance and reliability._

### 15. Containers

_Running the café's container image on Azure._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 15.1 | **Containers on Azure** | `containers-on-azure` | Concept | Container Instances, Container Apps, AKS and App Service for containers compared; which one fits the café's image from the Docker course. | `azure-container-options-decision-guide` | L18 | ✅ |
| 15.2 | **Azure Container Registry** | `azure-container-registry` | How-to | A private registry for the café image: push, or build in Azure with `az acr build`; tiers; pulling with a managed identity (AcrPull); image scanning with Defender for Containers. | `azure-container-registry-acr-basics`, `container-security-and-acr-vulnerability-scanning` | L18 | ✅ |
| 15.3 | **Azure Container Instances** | `azure-container-instances` | How-to | Run the café API image in one command; restart policy, environment variables, a DNS name; when ACI is enough and when it isn't. | `deploying-single-containers-with-aci` | L18 | ✅ |
| 15.4 | **Azure Container Apps** | `azure-container-apps` | How-to | Environment, app, ingress, revisions; scale rules (KEDA) and scale to zero; Dapr in brief; the café API from ACR. | `azure-container-apps-serverless-containers`, `container-apps-dapr-and-keda-integration` | L18 | ✅ |
| 15.5 | **Azure Kubernetes Service** | `azure-kubernetes-service` | Concept | What AKS runs for you (control plane) and what is yours (node pools, upgrades); networking (Azure CNI Overlay; kubenet retires 31 March 2028); links to the Kubernetes course. | `azure-kubernetes-service-aks-architecture`, `aks-cluster-networking-and-ingress` | L18 | ✅ |

### 16. Azure Cosmos DB

_A globally distributed NoSQL database, and how to design for it._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 16.1 | **Azure Cosmos DB** | `azure-cosmos-db` | Concept | Accounts, databases, containers and items; the APIs (NoSQL, MongoDB, Cassandra, Gremlin, Table); request units; provisioned, autoscale and serverless throughput; the café's loyalty card history. | `cosmos-db-architecture-and-multi-model-apis`, `request-units-and-capacity-planning` | L14 | ✅ |
| 16.2 | **Partition keys** | `partition-keys` | Concept | Logical and physical partitions; a hot partition; choosing a key for the loyalty data (`/customerId` vs. `/shopId` vs. the date). | `cosmos-db-partition-key-selection` | L14 | ✅ |
| 16.3 | **Consistency and global distribution** | `consistency-and-global-distribution` | Concept | Adding regions; the five consistency levels from strong to eventual, with Session as the most widely used; multi-region writes and conflicts. | `cosmos-db-five-consistency-levels`, `cosmos-db-global-distribution-and-multi-write` | L14 | ✅ |

### 17. Monitoring

_Metrics, logs, queries, traces and alerts for the café._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 17.1 | **Azure Monitor** | `azure-monitor` | Concept | Metrics vs. logs; the activity log; Service Health and Azure Advisor; where each signal goes. | `azure-monitor-architecture-metrics-and-logs` | L17 | ✅ |
| 17.2 | **Log Analytics** | `log-analytics` | How-to | A workspace for the café; diagnostic settings that send resource logs there; tables, retention and cost. | `log-analytics-workspaces-and-data-ingestion`, `diagnostic-settings-configuration` | L17 | ✅ |
| 17.3 | **KQL** | `kql` | How-to | Kusto Query Language on the café's logs: `where`, `project`, `summarize`, `bin`, `render`; from a query to a workbook or dashboard. | `querying-logs-with-kusto-query-language-kql`, `dashboards-and-workbooks-visualization` | L17 | ✅ |
| 17.4 | **Application Insights** | `application-insights` | How-to | The café API with the Microsoft OpenTelemetry Distro for Node.js; the connection string; requests, dependencies, exceptions; the application map and a trace across the API and the database. | `application-insights-apm-and-distributed-tracing` | L17 | ✅ |
| 17.5 | **Alerts** | `alerts` | How-to | Metric and log alerts, action groups; thresholds that matter (failed orders, not CPU spikes); avoiding alert fatigue. | `azure-monitor-alerts-and-action-groups`, `alert-fatigue-and-threshold-tuning` | L17 | ✅ |

### 18. Infrastructure as code

_Describing the café's resources in Bicep files._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 18.1 | **Infrastructure as code** | `infrastructure-as-code` | Concept | Declarative files instead of clicks; ARM templates and Bicep (Bicep compiles to ARM JSON); idempotent deployments; Terraform in brief. | `infrastructure-as-code-arm-vs-bicep` | L19 | ✅ |
| 18.2 | **Bicep files** | `bicep-files` | How-to | Resources, parameters, variables, outputs and decorators: the café's storage account and App Service plan in Bicep; `bicep build` and the linter. | `writing-bicep-declarative-templates`, `bicep-parameters-variables-and-outputs` | L19 | ✅ |
| 18.3 | **Bicep deployments** | `bicep-deployments` | How-to | `az deployment group create` with a `.bicepparam` file; what-if before every change; running it twice changes nothing; incremental vs. complete mode. | `deploying-bicep-with-azure-cli`, `what-if-operation-and-idempotency` | L19 | ✅ |
| 18.4 | **Bicep modules** | `bicep-modules` | How-to | Split the café's template into modules; module registries; Azure Verified Modules. | `bicep-modules-and-reusable-infrastructure` | L19 | ✅ |

### 19. CI/CD

_Deploying from GitHub to Azure without stored secrets._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 19.1 | **Delivery pipelines on Azure** | `delivery-pipelines-on-azure` | Concept | Build, test, deploy; GitHub Actions and Azure Pipelines; infrastructure and app in one pipeline; links to the CI/CD Pipelines course. | `cicd-fundamentals-github-actions-and-azure-pipelines` | L20 | ✅ |
| 19.2 | **Workload identity federation** | `workload-identity-federation` | How-to | GitHub signs in to Azure without a stored secret: an app registration or user-assigned identity with a federated credential, `permissions: id-token: write`, `azure/login`. | `oidc-workload-identity-federation` | L20 | ✅ |
| 19.3 | **Deployment workflows** | `deployment-workflows` | How-to | A workflow that deploys the Bicep files and then the café API; GitHub environments with required reviewers for production. | `github-actions-azure-deployment-workflow`, `deployment-environments-and-manual-approvals` | L20 | ✅ |

### 20. Security

_Zero Trust, encryption and security monitoring._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 20.1 | **Zero Trust** | `zero-trust` | Concept | Verify explicitly, least privilege, assume breach; defence in depth layer by layer, mapped to what the café already has. | `zero-trust-architecture-in-azure` | L22 | ✅ |
| 20.2 | **Encryption** | `encryption` | Concept | Encryption at rest (on by default, platform-managed vs. customer-managed keys) and in transit (TLS versions); where Key Vault fits. | `azure-data-encryption-at-rest-and-in-transit` | L22 | ✅ |
| 20.3 | **Microsoft Defender for Cloud** | `microsoft-defender-for-cloud` | How-to | Secure score and recommendations for the café's subscription; Defender plans; Microsoft Sentinel for security teams (SIEM) and its move to the Defender portal. | `microsoft-defender-for-cloud-and-secure-score`, `microsoft-sentinel-cloud-native-siem` | L22 | ✅ |

### 21. Governance and cost

_Rules, locks and committed-use discounts._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 21.1 | **Azure Policy** | `azure-policy` | How-to | Definitions, initiatives, assignments and effects (deny, audit, modify); "allowed locations" and "require a tag" for the café; compliance results; Microsoft Purview in one line. | `azure-policy-and-compliance-enforcement` | L21 | ✅ |
| 21.2 | **Resource locks** | `resource-locks` | How-to | CanNotDelete and ReadOnly on the production resource group; who can remove a lock; what ReadOnly breaks. | `resource-locks-preventing-accidental-deletion` | L21 | ✅ |
| 21.3 | **Reservations and savings plans** | `reservations-and-savings-plans` | Concept | Committing for one or three years; reservations vs. savings plans; when the café's steady database and web app qualify and when they don't. | `azure-reservations-and-savings-plans` | L21 | ✅ |

### 22. Reliability

_Availability promises, scaling, and recovering from failure._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 22.1 | **SLAs and composite availability** | `slas-and-composite-availability` | Concept | What an SLA promises (and pays back); multiplying SLAs for the café's chain of services; how zones and a second region raise it. | `azure-slas-and-composite-availability` | L23 | ✅ |
| 22.2 | **Autoscaling** | `autoscaling` | How-to | Scale up vs. scale out; an App Service autoscale rule for the lunch rush; cool-down and scale-in rules. | `vertical-vs-horizontal-autoscale-rules`, `app-service-scaling-up-and-out` | L10, L23 | ✅ |
| 22.3 | **Virtual machine scale sets** | `virtual-machine-scale-sets` | Concept | Identical VMs as one group; autoscale, spreading across zones, rolling upgrades; when the café would need them instead of App Service. | `virtual-machine-scale-sets` | L5 | ✅ |
| 22.4 | **Backup and disaster recovery** | `backup-and-disaster-recovery` | Concept | RTO and RPO for the café; Azure Backup (vaults, policies), Azure Site Recovery; a recovery drill. | `recovery-objectives-rto-and-rpo`, `azure-backup-and-azure-site-recovery` | L23 | ✅ |

### 23. Architecture

_Reviewing the design, and the final project._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 23.1 | **Azure Well-Architected Framework** | `azure-well-architected-framework` | Concept | The five pillars (reliability, security, cost optimization, operational excellence, performance efficiency) as questions to ask about the café; the trade-offs between them; the assessment. | `well-architected-framework-five-pillars` | L24 | ✅ |
| 23.2 | **Cloud Adoption Framework** | `cloud-adoption-framework` | Concept | The adoption journey and its methodologies; landing zones; how management groups, policies and naming fit together for a growing business. | `cloud-adoption-framework-guidance` | L24 | ✅ |
| 23.3 | **Project: the café's production infrastructure** | `project-production-infrastructure` | Project | Production as Bicep modules: a VNet, PostgreSQL with zone-redundant HA behind a private endpoint, Key Vault, a zone-redundant web app with VNet integration, a staging slot, autoscale and role assignments; preview with what-if and deploy. | *(new)* | L24 | ✅ |
| 23.4 | **Project: the café in production** | `project-cafe-in-production` | Project | Monitoring, an alert, an allowed-locations policy and a budget added in Bicep; the API creating its own table; a GitHub workflow with OIDC that deploys the files, refreshes Key Vault references and swaps the staging slot; a delete lock; a Well-Architected review of the result. | `cloud-architecture-capstone-solution-design` | L24 | ✅ |

## Old React lessons

| Old | Slug | New lessons |
|---|---|---|
| L1 | `what-is-cloud-computing` | cloud-computing, cloud-service-models, cloud-deployment-models |
| L2 | `what-is-azure-and-getting-started` | microsoft-azure, accounts-tenants-and-subscriptions, azure-portal-and-cloud-shell, azure-cli |
| L3 | `azure-global-infrastructure` | regions, availability-zones |
| L4 | `resource-management-and-arm` | resource-hierarchy, resource-groups, azure-resource-manager, names-and-tags |
| L5 | `core-compute-overview` | compute-options, vm-costs, virtual-machine-scale-sets |
| L6 | `core-storage-overview` | storage-accounts, storage-redundancy |
| L7 | `core-networking-overview` | virtual-networks, network-security-groups, load-balancing, connecting-networks |
| L8 | `identity-and-access` | microsoft-entra-id, sign-in-security, azure-rbac |
| L9 | `deploy-a-virtual-machine` | virtual-machines, vm-sizes-and-disks, vm-costs |
| L10 | `host-web-apps-with-app-service` | app-service, web-apps, deployment-slots, custom-domains-and-certificates, autoscaling |
| L11 | `serverless-with-azure-functions` | azure-functions, function-apps, functions-hosting-plans |
| L12 | `store-data-with-blob-storage` | project-menu-page, blob-storage, access-tiers-and-lifecycle, storage-access |
| L13 | `relational-data-with-azure-sql` | databases-on-azure, azure-database-for-postgresql, azure-sql-database, database-backups |
| L14 | `nosql-with-cosmos-db` | azure-cosmos-db, partition-keys, consistency-and-global-distribution |
| L15 | `networking-hands-on` | virtual-networks, traffic-that-doesnt-arrive, private-endpoints, connecting-networks |
| L16 | `secrets-and-configuration-with-key-vault` | managed-identities, azure-key-vault, a-leaked-secret |
| L17 | `monitoring-and-observability` | azure-monitor, log-analytics, kql, application-insights, alerts |
| L18 | `containers-on-azure` | containers-on-azure, azure-container-registry, azure-container-instances, azure-container-apps, azure-kubernetes-service |
| L19 | `infrastructure-as-code-with-bicep` | infrastructure-as-code, bicep-files, bicep-deployments, bicep-modules |
| L20 | `cicd-to-azure` | delivery-pipelines-on-azure, workload-identity-federation, deployment-workflows |
| L21 | `cost-management-and-governance` | azure-pricing, budgets-and-cost-alerts, azure-policy, resource-locks, reservations-and-savings-plans |
| L22 | `security-in-azure` | zero-trust, encryption, microsoft-defender-for-cloud |
| L23 | `reliability-and-scaling` | slas-and-composite-availability, autoscaling, backup-and-disaster-recovery |
| L24 | `well-architected-and-capstone` | azure-well-architected-framework, cloud-adoption-framework, project-production-infrastructure, project-cafe-in-production |

**23 chapters, 85 lessons**, 85 written.
