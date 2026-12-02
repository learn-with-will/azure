# Azure Learn: Authoring Contract (guided format)

Every lesson and quiz question in this course follows this contract. Facts were checked on
**2026-12-02** against Microsoft Learn, the **Azure CLI 2.94.0** help, the **Bicep CLI 0.49.2**
compiler and linter, **Azurite 3.38.0** and **Azure Functions Core Tools 4.17.0**. Re-check a fact
before editing a lesson that states it, and update the date here.

## Audience and format

- Beginners who can use a terminal and read a little JavaScript. Every term is explained the first
  time it appears; a term taught later gets a pointer to its lesson.
- Guided format of the shared course shell: `content/topics.json` (chapters with `track`), one
  Markdown file per lesson, `content/glossary.json`, `quiz/questions.json` (at least 8 per chapter),
  `content/legacy.json` (the 24 lessons of the old React app).
- **Generated files** come from `revamp/outline.json`, `revamp/quiz/<chapter>.json` and
  `revamp/glossary/<chapter>.json`; run `python revamp/build.py` after editing them. The 113 old
  bite slugs are `aliases` in front matter and must match the outline (the build script checks).
- Front matter: `slug`, `title` (a noun), `topic`, `kind` (`concept`, `task`, `build`,
  `troubleshoot`), `summary` and `goal` (≤160 chars), `requires`, `api` (≤3 items, ≤40 chars each),
  `aliases`, `tags`, `related` (≤4).
- Sections: concept = `## Why you need it` … noun headings … `## Common mistakes` … `## Recap`; task
  adds `## Try it`; build = `What you'll build / Steps / Check your work / Recap`; troubleshoot =
  `What you see / Why it happens / How to fix it / Recap`.
- Each section opens with `> **Key idea:** … **bold word** …`; myths as `> **You might think:**` /
  `> **Actually:**`; close with "**You now know …** Next, lesson X …".
- Code blocks ≤25 lines; the first line names where it runs or the file (`# Cloud Shell`,
  `# cafe-api (Bash)`, `// cafe-api/photos.js`, `// main.bicep`). Commands are Bash (Cloud Shell or
  local); PowerShell only where it differs.
- At 375 px: tables of ≤3 short columns; long domains, URLs and one-liners go in a `text` block, not
  inline; sequence diagrams start with `@steps`, have ≤3 actors and no self-arrows.
- No prices. No output that wasn't produced or shown by Microsoft's docs.

## Running example

**Corner Café's ordering app** moves to Azure: the menu page as a static website (5.3), the Node.js
API on a VM (6.2) then App Service (7.2), orders in Azure Database for PostgreSQL (10.2), photos in
Blob Storage (9.3), the nightly report as a Flex Consumption function (8.2), a managed identity and
Key Vault (13.4, 14.1), all together in 14.3; Track 3 adds containers, Cosmos DB, monitoring, Bicep,
GitHub Actions with OIDC, security, governance, reliability and the final project (23.3 and 23.4). Names
follow the Cloud Adoption Framework abbreviations (`rg-cafe-dev`, `app-cafe-api-<n>`,
`psql-cafe-<n>`, `kv-cafe-<n>`, `stcafe…<n>`), region `westeurope`.

## Verification contract (local lab + docs)

No Azure subscription was used, so:

- Every `az` command and option is checked against `az <command> --help` of the Azure CLI installed
  from Microsoft's ZIP package (checksum verified), plus its reference page.
- Every Bicep file compiles with `bicep build` / `bicep build-params` with no linter warnings.
- Blob Storage and Functions examples ran against Azurite and Core Tools; the café's Node.js code
  (API with PostgreSQL 18, the photo listing, the nightly report) ran locally. Code that needs a real
  sign-in shows only output captured locally (such as `DefaultAzureCredential`'s failure text).
- Output from commands that talk to Azure appears only where the docs show it.
- A behaviour claim needs a sentence on Microsoft Learn (or GitHub's docs for GitHub features); if
  none is found, the lesson leaves it out.

## Where volatile facts live

| Fact | Lessons |
|---|---|
| Free account terms; mandatory MFA dates (portal Oct 2024, CLI/IaC 1 Oct 2025) | 2.2, 2.3, 13.2 |
| Unpaired regions; no charge between zones; TCO calculator retired | 3.1, 3.2, 5.1 |
| `az storage account create` default SKU; `az appservice plan create` defaults to P0V3 | 5.3, 7.2 |
| B-series v1 restricted for new subscriptions (use `Standard_B2ats_v2`) | 6.2, 6.3, 6.4 |
| App Service Node.js runtimes (`NODE:26`); Flex Consumption, Linux Consumption retirement | 7.2, 8.2, 8.3 |
| PostgreSQL flexible server tiers and CLI defaults; Azure SQL free offer | 10.2, 10.3 |
| Private-by-default subnets; Basic Load Balancer and App Gateway v1 retirements | 11.1, 12.1 |
| `DefaultAzureCredential` chain (`@azure/identity` 4.14) | 13.4 |
| Key Vault: RBAC default, soft delete, purge protection, 24-hour reference refresh | 14.1 |
| GitHub push protection defaults | 14.2 |
| AKS kubenet retirement (31 March 2028) | 15.5 |
| Sentinel's move to the Defender portal | 20.3 |
| Cloud Adoption Framework foundation areas and scenarios (page dated 2026-12-01) | 23.2 |
| AZ-900 skills (as of 20 July 2026) | README |
