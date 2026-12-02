---
slug: workload-identity-federation
title: "Workload identity federation"
topic: ci-cd
kind: task
summary: "Let GitHub Actions sign in to Azure with no stored secret: a user-assigned identity, a federated credential that trusts one repository, and azure/login."
goal: "Create a user-assigned identity with a federated credential for a GitHub repository, give it roles, and sign a workflow in with azure/login and id-token: write."
requires: [delivery-pipelines-on-azure, managed-identities, azure-rbac]
api: ["az identity federated-credential create", "azure/login@v3", "id-token: write"]
aliases: [oidc-workload-identity-federation]
tags: [ci-cd, github-actions, oidc, workload-identity, managed-identity]
related: [deployment-workflows, managed-identities, a-leaked-secret, azure-rbac]
---
## Why you need it

> **Key idea:** the pipeline needs an Azure identity, but **not** a password that could leak.

The café's workflow must deploy to Azure. The old way was a **service principal** with a client
secret copied into GitHub's secrets: a long-lived password that expires, must be rotated, and is
exactly the kind of thing lesson 14.2 cleaned up after.

**Workload identity federation** removes the secret. Microsoft describes it as configuring an
identity in Entra ID to **trust tokens from an external identity provider**, such as GitHub. Each
workflow run gets a short-lived token from GitHub and exchanges it for an Azure access token.

## How the exchange works

> **Key idea:** Entra ID trusts **one** issuer, audience and subject; nothing else gets in.

```sequence
@steps
actor w: GitHub workflow | a run on main @neutral
actor e: Entra ID @primary
actor a: Azure Resource Manager @blue
note w: asks GitHub for an OIDC token
w -> e: GitHub's token
note e: checks the federated credential
e -> w: Azure access token
w -> a: deploy, with the token
```

A **federated identity credential** on the café's identity says which tokens to trust:

| Field | Value for the café |
|---|---|
| Issuer | GitHub's token service |
| Audience | `api://AzureADTokenExchange` |
| Subject | One repository and branch |

The issuer is GitHub's token service:

```text
https://token.actions.githubusercontent.com
```

The **subject** is the key: GitHub
puts the repository and the branch, or the environment, into each token. A token from any other
repository, or another branch, doesn't match, so it's refused.

## Try it

You need the café's code in a GitHub repository (here `cornercafe/cafe`; use your own owner and
name), permission to assign roles on `rg-cafe-dev`, and the GitHub CLI or the repository's
settings page.

**Step 1. A user-assigned identity for the pipeline.** It lives in its own group, so deleting the
development environment doesn't delete it:

```bash
# Cloud Shell
az group create --name rg-cafe-ops --location westeurope --tags workload=cafe
az identity create --name id-cafe-github-dev --resource-group rg-cafe-ops
CLIENT_ID=$(az identity show --name id-cafe-github-dev --resource-group rg-cafe-ops \
  --query clientId --output tsv)
PRINCIPAL=$(az identity show --name id-cafe-github-dev --resource-group rg-cafe-ops \
  --query principalId --output tsv)
```

**Step 2. Trust the repository's `main` branch.**

```bash
# Cloud Shell
az identity federated-credential create --name github-main \
  --identity-name id-cafe-github-dev --resource-group rg-cafe-ops \
  --issuer https://token.actions.githubusercontent.com \
  --subject repo:cornercafe/cafe:ref:refs/heads/main \
  --audiences api://AzureADTokenExchange
```

**Step 3. Give it roles on the development group.** Contributor deploys resources. Lesson 18.4's
Bicep also creates a role assignment, which Contributor can't do (lesson 13.3), so the identity
also gets **Role Based Access Control Administrator**:

```bash
# Cloud Shell
SCOPE=$(az group show --name rg-cafe-dev --query id --output tsv)
for role in Contributor "Role Based Access Control Administrator"; do
  az role assignment create --assignee-object-id $PRINCIPAL \
    --assignee-principal-type ServicePrincipal --role "$role" --scope $SCOPE
done
```

**Step 4. Tell GitHub the IDs.** These aren't passwords, but the `azure/login` documentation says to
pass them only from secrets:

```bash
# cafe (Bash)
gh secret set AZURE_CLIENT_ID --body "$CLIENT_ID"
gh secret set AZURE_TENANT_ID --body "$(az account show --query tenantId --output tsv)"
gh secret set AZURE_SUBSCRIPTION_ID --body "$(az account show --query id --output tsv)"
```

**Step 5. A workflow that signs in.**

```yaml
# cafe/.github/workflows/azure-sign-in.yml
name: Azure sign-in check
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  id-token: write
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - run: az group show --name rg-cafe-dev --query name --output tsv
```

`id-token: write` lets the job request GitHub's token; GitHub notes it grants nothing else. Push to
`main`, and the run signs in and prints `rg-cafe-dev`.

> **You might think:** "Anyone who copies the three IDs can sign in as the café's pipeline."
>
> **Actually:** the IDs aren't credentials. Signing in needs a token that GitHub issued for **this**
> repository and branch; that's what the federated credential checks.

**If the sign-in fails** with `AADSTS700213` or `AADSTS7002138`, "No matching federated identity
record found", the token's subject didn't match. The `azure/login` documentation explains that
subjects are compared **case-sensitively** and that the run log shows the real subject under
"Federated token details". Copy it exactly into the credential.

## Common mistakes

- **Forgetting `id-token: write`.** Without it, the job can't request the token.
- **A subject that's slightly wrong.** It must match exactly, including case.
- **Owner on the subscription.** Give the narrowest roles on the narrowest scope.
- **One identity for dev and production.** Use one per environment, as lesson 19.3 does.
- **Creating a client secret "as a backup".** It's the very thing this removes.

## Recap

- Workload identity federation lets GitHub workflows sign in to Azure without a stored secret.
- A federated credential trusts one issuer, audience and subject, such as a repository's `main`.
- The identity still needs roles; deploying role assignments needs more than Contributor.
- `azure/login@v3` takes the client, tenant and subscription IDs; the job needs `id-token: write`.
- `AADSTS700213` means the subject didn't match; copy it from the run log, matching case.

**You now know how the café's pipeline signs in to Azure.** Next, lesson 19.3 builds the full
deployment workflow.
