---
slug: delivery-pipelines-on-azure
title: "Delivery pipelines on Azure"
topic: ci-cd
kind: concept
summary: "Build, test and deploy the café from every change: what a pipeline does, GitHub Actions and Azure Pipelines, and infrastructure and app in one pipeline."
goal: "Describe a delivery pipeline's stages, compare GitHub Actions with Azure Pipelines, and explain why the café deploys its Bicep files and its API together."
requires: [bicep-deployments, web-apps]
api: ["GitHub Actions", "Azure Pipelines", "azure/login"]
aliases: [cicd-fundamentals-github-actions-and-azure-pipelines]
tags: [ci-cd, github-actions, azure-pipelines, delivery]
related: [workload-identity-federation, deployment-workflows, bicep-deployments, deployment-slots]
---
## Why you need it

> **Key idea:** a **pipeline** turns every change into the same tested, repeatable deployment.

So far, someone at the café runs `az deployment group create` and `az webapp deploy` from their own
laptop. That works until two developers deploy different versions, someone forgets a step, or the
only person who knows how is on holiday. A **delivery pipeline** runs the steps for you, the same
way every time, whenever the code changes.

## What a pipeline does

> **Key idea:** **CI** checks every change; **CD** delivers the checked result to its environments.

- **Continuous integration (CI)** builds and tests every change pushed to the repository, so
  mistakes show up within minutes, while the change is fresh.
- **Continuous delivery (CD)** takes a build that passed and deploys it, first to development, then
  to production, often with an approval in between.

```flow
push: Push to main @neutral
ci: Build and test @blue
infra: Deploy Bicep @primary
app: Deploy the API @primary
ok: Approval | production @amber
push -> ci
ci -> infra
infra -> app
app -> ok: then the same for prod
```

The CI/CD Pipelines course covers pipelines in depth; this chapter focuses on the Azure side:
signing in to Azure safely and deploying the café.

## GitHub Actions and Azure Pipelines

> **Key idea:** both run **YAML** pipelines on hosted machines; choose the one where your code lives.

| | GitHub Actions | Azure Pipelines |
|---|---|---|
| Part of | GitHub | Azure DevOps |
| Azure sign-in | `azure/login` | Service connection |

**GitHub Actions** runs **workflows**, YAML files in the repository's `.github/workflows` folder. Microsoft maintains actions such as
`azure/login`, which signs a workflow in to Azure. **Azure Pipelines** is part of **Azure DevOps**,
which also offers boards, repositories and test plans; it reaches Azure through a **service
connection**. For new service connections, Microsoft recommends **workload identity federation**,
which needs no secret.

The café keeps its code on GitHub, so it uses GitHub Actions. The ideas carry over to Azure
Pipelines almost one to one.

## Infrastructure and app together

> **Key idea:** the **Bicep files** and the **API** change together, so they deploy **together**.

A new version of the café API might need a new app setting, which lives in Bicep. If the
infrastructure and the app are deployed separately, by hand, they drift apart. In one pipeline:

1. **Deploy the Bicep files.** Running them is idempotent (lesson 18.1), so an unchanged file
   changes nothing.
2. **Deploy the API** to the web app the Bicep files describe.
3. **Repeat for production**, after an approval.

> **You might think:** "A pipeline needs a password for Azure stored somewhere."
>
> **Actually:** the old way was a service principal's secret stored in GitHub. With **workload
> identity federation**, Azure trusts short-lived tokens that GitHub issues for each run, so there's
> no secret to leak. Lesson 19.2 sets it up.

## Common mistakes

- **Deploying from laptops.** Results depend on who ran what; let the pipeline deploy.
- **Separate, manual infrastructure changes.** Keep Bicep in the same repository and pipeline.
- **No gate before production.** Use an approval, as lesson 19.3 does.
- **Storing a client secret for Azure.** Use workload identity federation.

## Recap

- CI builds and tests every change; CD deploys the tested result to each environment.
- GitHub Actions runs workflows from the repository; Azure Pipelines is part of Azure DevOps.
- `azure/login` signs a GitHub workflow in to Azure; Azure Pipelines uses service connections.
- Deploy infrastructure and app in one pipeline, Bicep first.
- Workload identity federation replaces stored secrets for pipeline sign-ins.

**You now know what the café's pipeline will do.** Next, lesson 19.2 lets GitHub sign in to Azure
without a secret.
