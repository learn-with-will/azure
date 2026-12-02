---
slug: deployment-workflows
title: "Deployment workflows"
topic: ci-cd
kind: task
summary: "A GitHub Actions workflow that tests the café API, deploys the Bicep files and then the API to dev, and to production only after a reviewer approves."
goal: "Build a workflow that deploys Bicep and then the app per environment, with GitHub environments, required reviewers and matching federated credentials."
requires: [workload-identity-federation, bicep-modules]
api: ["environment:", "workflow_call", "az webapp deploy"]
aliases: [github-actions-azure-deployment-workflow, deployment-environments-and-manual-approvals]
tags: [ci-cd, github-actions, environments, approvals, bicep]
related: [workload-identity-federation, delivery-pipelines-on-azure, bicep-deployments, deployment-slots]
---
## Why you need it

> **Key idea:** one push to `main` should reach development **automatically** and production **after a person says yes**.

Lesson 19.2 signed a workflow in to Azure. Now the café wants the whole route: test the API, deploy
the infrastructure and the API to development, then wait for the owner's approval before doing the
same in production.

## GitHub environments

> **Key idea:** an **environment** groups a deployment target's **secrets** and **protection rules**.

A job that says `environment: production` must pass that environment's **deployment protection
rules** before it runs or reads its secrets. The café uses:

- **Required reviewers.** Up to six people or teams; one approval lets the job continue.
- **Prevent self-review.** The person who pushed can't approve their own deployment.
- **Deployment branches.** Only `main` may deploy to production.

GitHub's plans matter here. Environments in private repositories need GitHub Pro, Team or
Enterprise, and on the Free, Pro and Team plans, required reviewers and wait timers work only in
**public** repositories. Check the café's plan before relying on approvals.

Environments also change the token's **subject**. When a job references an environment, GitHub
puts the environment in the subject instead of the branch:

```text
repo:cornercafe/cafe:environment:production
```

So each environment needs a matching federated credential.

## Try it

You need the repository and the `id-cafe-github-dev` identity from lesson 19.2, the `cafe-infra`
folder from lesson 18.4 with both `.bicepparam` files, and `cafe-api` with its `package-lock.json`.

**Step 1. Environments.** In the repository's **Settings**, open **Environments** and create `dev`
and `production`. On `production`, select **Required reviewers** and add the owner, select
**Prevent self-review**, and limit deployment branches to `main`.

**Step 2. Identities and credentials per environment.** Trust `dev` with the existing identity, and
create a production identity with the same two roles on `rg-cafe-prod` (lesson 19.2, step 3):

```bash
# Cloud Shell
az identity federated-credential create --name github-env-dev \
  --identity-name id-cafe-github-dev --resource-group rg-cafe-ops \
  --issuer https://token.actions.githubusercontent.com \
  --subject repo:cornercafe/cafe:environment:dev --audiences api://AzureADTokenExchange
az identity create --name id-cafe-github-prod --resource-group rg-cafe-ops
az identity federated-credential create --name github-env-production \
  --identity-name id-cafe-github-prod --resource-group rg-cafe-ops \
  --issuer https://token.actions.githubusercontent.com \
  --subject repo:cornercafe/cafe:environment:production --audiences api://AzureADTokenExchange
```

**Step 3. Environment secrets.** Each environment gets its own identity's client ID. GitHub gives an
environment secret precedence over a repository secret with the same name:

```bash
# cafe (Bash)
DEV_ID=$(az identity show --name id-cafe-github-dev --resource-group rg-cafe-ops \
  --query clientId --output tsv)
PROD_ID=$(az identity show --name id-cafe-github-prod --resource-group rg-cafe-ops \
  --query clientId --output tsv)
gh secret set AZURE_CLIENT_ID --env dev --body "$DEV_ID"
gh secret set AZURE_CLIENT_ID --env production --body "$PROD_ID"
```

**Step 4. A reusable deployment workflow.** One file deploys one environment, Bicep first:

```yaml
# cafe/.github/workflows/deploy.yml (part 1 of 2)
name: Deploy to one environment
on:
  workflow_call:
    inputs:
      environment: { type: string, required: true }
      resource-group: { type: string, required: true }
      params: { type: string, required: true }
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    env:
      RG: ${{ inputs.resource-group }}
      PARAMS: cafe-infra/${{ inputs.params }}
```

```yaml
# cafe/.github/workflows/deploy.yml (part 2 of 2)
    steps:
      - uses: actions/checkout@v7
      - uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy the Bicep files
        run: az deployment group create --resource-group "$RG" --name cafe-infra --parameters "$PARAMS"
      - name: Deploy the API
        run: |
          APP=$(az webapp list --resource-group "$RG" --query "[0].name" --output tsv)
          (cd cafe-api && zip -r ../cafe-api.zip . -x "node_modules/*")
          az webapp deploy --resource-group "$RG" --name "$APP" --src-path cafe-api.zip --type zip
```

GitHub's rule for reusable workflows: the `environment` goes on the job **inside** the reusable
workflow; the calling job can't use it.

**Step 5. The main workflow.** Test, then dev, then production:

```yaml
# cafe/.github/workflows/cafe.yml (part 1 of 2)
name: Build and deploy the café
on:
  push:
    branches: [main]
permissions:
  id-token: write
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - run: npm ci && npm test --if-present
        working-directory: cafe-api
```

```yaml
# cafe/.github/workflows/cafe.yml (part 2 of 2)
  dev:
    needs: test
    uses: ./.github/workflows/deploy.yml
    with: { environment: dev, resource-group: rg-cafe-dev, params: main.dev.bicepparam }
    secrets: inherit
  production:
    needs: dev
    uses: ./.github/workflows/deploy.yml
    with: { environment: production, resource-group: rg-cafe-prod, params: main.prod.bicepparam }
    secrets: inherit
```

`needs` orders the jobs. `secrets: inherit` passes the repository's secrets on; the job inside
`deploy.yml` then reads its environment's own `AZURE_CLIENT_ID`.

**Step 6. Push to `main`.** The run tests the API and deploys to `rg-cafe-dev`. The `production` job
then waits with a **Review deployments** prompt; once the owner approves, it deploys to
`rg-cafe-prod`. A failed test stops everything before Azure is touched.

> **You might think:** "The approval is enough protection for production."
>
> **Actually:** the approval controls the **workflow**; the federated credential and roles control
> **Azure**. Even a workflow from another branch can't get production's token, because the subject
> must say `environment:production`, and only `main` may deploy there.

## Common mistakes

- **Keeping the branch subject.** Jobs with an environment present an environment subject.
- **One identity for every environment.** A dev workflow could then change production.
- **`environment` on the calling job.** It belongs inside the reusable workflow.
- **Deploying the API before the Bicep.** A new app setting must exist first.
- **Assuming approvals in a private repository.** Check what the GitHub plan includes.

## Recap

- GitHub environments hold per-environment secrets and protection rules such as required reviewers.
- With an environment, the token's subject is `repo:<owner>/<repo>:environment:<name>`.
- Each environment gets its own identity, federated credential and roles.
- A reusable workflow deploys the Bicep files, then the API, to one environment.
- `needs` chains test, dev and production; production waits for an approval.

**You now know how the café's code reaches Azure on its own.** Next, chapter 20 looks at security
across everything the café has built.
