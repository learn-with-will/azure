---
slug: containers-on-azure
title: "Containers on Azure"
topic: containers
kind: concept
summary: "Where the café's API image can run on Azure: Container Instances, Container Apps, AKS or App Service, compared by control and effort."
goal: "Compare Azure Container Instances, Azure Container Apps, AKS and Web App for Containers, and choose one for a workload from its needs and the team's skills."
requires: [compute-options, app-service]
api: ["Azure Container Apps", "Azure Container Instances", "Azure Kubernetes Service"]
aliases: [azure-container-options-decision-guide]
tags: [containers, compute, decision, container-apps, aks]
related: [compute-options, azure-container-registry, azure-container-apps, azure-kubernetes-service]
---
## Why you need it

> **Key idea:** an **image** runs the same anywhere; the question is **who runs the machines** under it.

In the Docker course, the café packaged its order API as an image, `cafe-api:1.0`, built from a
Dockerfile on `node:26-slim` that listens on port 3000. That image runs on a laptop, a VM or any
service that runs containers. Azure has several, and lesson 6.1 placed them on the compute map.
This chapter uses them, and this lesson helps choose.

Every option needs the image somewhere Azure can reach it: a **container registry**, lesson 15.2.

## Four services

> **Key idea:** from **one container, no setup** to **a full Kubernetes cluster**, each step adds control and work.

| Service | In one line |
|---|---|
| Container Instances | One container group, no orchestration |
| Container Apps | Serverless apps on managed Kubernetes |
| AKS | Managed Kubernetes, your node pools |
| Web App for Containers | App Service running your image |

- **Azure Container Instances (ACI)** starts a container in seconds, with no VMs to manage and no
  higher-level service to adopt. You get an IP address and a DNS name, billed by the second. There's
  no autoscaling or rolling update in the basic form.
- **Azure Container Apps** is, in Microsoft's words, an abstraction layer on top of Kubernetes: apps
  scale with HTTP traffic or events, down to zero, with revisions and ingress built in. You never see
  the cluster.
- **Azure Kubernetes Service (AKS)** gives you a real Kubernetes cluster. Azure runs the control
  plane; the worker nodes, their upgrades and what runs on them are yours.
- **Web App for Containers** is App Service (chapter 7) running your image instead of your code,
  with the same slots, scaling and settings.

## Control against effort

> **Key idea:** pick the **simplest** service that meets the requirements; move up only for a reason.

Microsoft's selection guide frames the choice as a trade-off: AKS provides the most
configurability, which needs more operational effort; Container Apps and Web App for Containers
are PaaS, with Azure handling tasks such as OS updates.

```flow
q1: An image to run @neutral
aci: Container Instances | a job, a test @blue
app: Web App for Containers | an App Service team @blue
aca: Container Apps | APIs, events, scale to zero @primary
aks: AKS | many workloads, Kubernetes skills @amber
q1 -> aci: run once, simply
q1 -> app: already on App Service
q1 -> aca: a web API or worker
q1 -> aks: needs the Kubernetes API
```

Some signals from the guide:

- **Kubernetes features you need**, such as network policies between components, point to AKS.
- **One team, one workload** fits a Container Apps environment, which is one security boundary.
- **A team new to Kubernetes** faces a significant learning curve with AKS; the PaaS options avoid it.
- **AKS Automatic** is a mode of AKS that automates node management, scaling and patching, for a
  more PaaS-like experience while keeping the Kubernetes API.

> **You might think:** "Containers mean Kubernetes, so the café needs AKS."
>
> **Actually:** Kubernetes is one way to run containers, not the only one. Container Apps runs on
> Kubernetes without exposing it, and ACI and App Service need none of it.

## The café's choice

> **Key idea:** the café's API is **one small HTTP service** with quiet nights and a lunch rush.

| Need | Service |
|---|---|
| Try the image once | Container Instances (15.3) |
| Run the API every day | Container Apps (15.4) |
| Many teams, many services | AKS (15.5), later |

The API runs well on App Service as code already (chapter 7). Container Apps is the natural home
for the image: HTTP ingress, scaling to zero at night and revisions for each release. AKS would be
worth its effort only if the café grew into many services run by a platform team.

## Common mistakes

- **Starting with AKS for one small API.** You take on a cluster's upgrades and patching.
- **Using ACI for a long-running, scaling web app.** It has no built-in autoscaling.
- **Forgetting the registry.** Every service pulls the image from somewhere Azure can reach.
- **Choosing by fashion.** Write down the requirements, then pick the simplest fit.

## Recap

- Container Instances runs containers quickly, with no VMs and no orchestration.
- Container Apps runs scalable container apps on Kubernetes that Azure hides and manages.
- AKS gives a full Kubernetes cluster; Azure manages the control plane, you manage the nodes.
- Web App for Containers runs an image on App Service.
- More control means more operational effort; the café uses Container Apps for its API.

**You now know which container service fits which job.** Next, lesson 15.2 gives the café's image
a private home in Azure Container Registry.
