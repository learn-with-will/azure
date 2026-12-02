---
slug: compute-options
title: "Compute options"
topic: virtual-machines
kind: concept
summary: "Where the café's API could run on Azure: virtual machines, App Service, Functions, Container Apps, Container Instances or AKS, and how to choose."
goal: "Name Azure's main compute services, place each on the IaaS–PaaS–FaaS scale, and pick a starting candidate for a workload."
requires: [cloud-service-models, project-menu-page]
aliases: [azure-compute-decision-matrix]
tags: [compute, iaas, paas, faas, containers, decision]
related: [cloud-service-models, virtual-machines, app-service, azure-functions]
---
## Why you need it

> **Key idea:** "compute" is **where your code runs**, and Azure offers several answers.

The menu page from lesson 5.3 needed no code on a server: a storage account served the files. The
café's next step does need code. Its **API** answers requests like "what's on the menu?" and, later,
"place this order". Some computer has to run that code all day.

Microsoft's architecture guide calls this choice **compute**: the hosting model your code runs on.
Azure has many compute services, and they overlap. This lesson gives you a short list and a way to
choose from it, so that the rest of Track 2 makes sense.

## The six you'll meet

> **Key idea:** six general-purpose services cover **most** workloads.

Microsoft's guide "Choose an Azure compute service" starts from these:

- **Azure Virtual Machines**: virtual machines (VMs) that you deploy and manage inside an Azure
  virtual network. You get a whole computer with an operating system you choose.
- **Azure App Service**: a managed service for web apps, APIs and mobile back ends. You bring the
  code; Azure runs the servers.
- **Azure Functions**: small pieces of code, called functions, that run when a **trigger** fires:
  an HTTP request, a timer, a new file, a message.
- **Azure Container Apps**: runs **containers** (lesson 15.1) on a managed platform built on
  Kubernetes, without showing you Kubernetes itself.
- **Azure Container Instances**: runs a single container or a small group of containers, with no
  orchestration and no VMs to set up.
- **Azure Kubernetes Service (AKS)**: a managed Kubernetes cluster, with full access to the
  Kubernetes API.

The guide lists a few more for special cases, such as Azure Batch for large parallel jobs and Azure
VMware Solution for VMware workloads. One more name you'll see in AZ-900: **Azure Virtual Desktop**
runs Windows desktops and apps in Azure for people to use remotely. It's for staff desktops, not for
hosting an API.

## From most control to least work

> **Key idea:** more **control** means more **management**; the services trade one for the other.

Lesson 1.2 introduced IaaS, PaaS and SaaS. Microsoft's guide places compute services on that scale,
plus one more step, **FaaS** (functions as a service):

| Model | Services |
|---|---|
| IaaS | Virtual Machines |
| PaaS | App Service, Container Apps |
| FaaS | Functions |

Container Instances and AKS sit between: you don't manage the machines under Container Instances,
and AKS manages the Kubernetes control plane while you look after your workloads and node settings.

The guide states the trade-off plainly. IaaS gives the most control, flexibility and portability, but
you set up and manage the VMs and network parts yourself. FaaS manages nearly everything for you.
PaaS is in the middle.

> **You might think:** "Only PaaS and serverless services can scale automatically."
>
> **Actually:** Microsoft notes that VMs can scale automatically too, with **virtual machine scale
> sets** (lesson 22.3). What a service can do varies by service, not by category.

## How to choose

> **Key idea:** start from **what you have**, then the **least work** that still fits.

Microsoft's flowchart first asks whether you're **migrating** an existing workload or **building**
a new one, then uses two terms:

- **Lift and shift** (also called rehosting): move a workload to the cloud without redesigning it
  or changing its code. A VM is the usual landing place.
- **Cloud optimized**: change the application, or design a new one, to use cloud features such as
  managed hosting and automatic scaling.

From there, a few questions narrow the list:

| If you need… | Start with |
|---|---|
| A whole server, any OS or software | Virtual Machines |
| A web app or API from code | App Service |
| Code that runs on events or a timer | Functions |
| Containers, little setup | Container Apps |
| One container for a short job | Container Instances |
| Kubernetes itself | AKS |

The answer is a **starting candidate**, not a final verdict. The guide says to check the candidate
against your needs, such as networking, scaling limits and team skills, and that a solution can use
two or more compute services.

## The café's path

> **Key idea:** this track runs the API on a **VM** first, then moves it to **App Service**.

The café's API is a small Node.js web app. Here's how the next chapters use the options:

```flow
vm: Virtual machine | chapter 6, IaaS @amber
app: App Service | chapter 7, PaaS @primary
fn: Functions | chapter 8, nightly report @green
vm -> app: move the API
app -> fn: add a timer job
```

1. **Chapter 6** runs it on a VM. You'll see everything a server needs: a disk, a network, a firewall
   rule, an operating system to patch.
2. **Chapter 7** moves it to **App Service**. Most of that list disappears, and you compare the two.
3. **Chapter 8** adds a **function** that runs each night to total the day's orders.
4. **Chapter 15**, in Track 3, packages the API in a container and runs it on Container Apps.

Starting with a VM is deliberate. Once you've looked after one server, it's clear what a managed
service takes off your hands, and what you'd give up.

```bash
# Cloud Shell: list the VM image aliases the CLI knows (no resources created)
az vm image list --output table
```

That command lists popular operating system images, such as Ubuntu, Azure Linux and Windows Server.
Its `UrnAlias` column holds short names like `Win2022Datacenter` that `az vm create` accepts in
place of the full image name; the next lesson uses one. It creates nothing and costs nothing.

## Common mistakes

- **Choosing by habit.** A VM feels familiar, but it brings patching and backups with it. Ask whether
  a managed service would do.
- **Treating the flowchart as the answer.** It gives a candidate; check limits, networking and
  skills next.
- **Using one service for everything.** A web API and a nightly job often fit different services.
- **Confusing Azure Virtual Desktop with hosting.** It provides desktops for people, not servers for
  apps.

## Recap

- Compute is the hosting model your code runs on.
- The main options: Virtual Machines (IaaS); App Service and Container Apps (PaaS); Functions (FaaS);
  Container Instances and AKS for containers.
- More control means more management; FaaS manages nearly everything.
- Migrating as-is (lift and shift) usually means VMs; cloud-optimized designs use managed services.
- Choose a candidate, then check it against your requirements.

**You now know where code can run on Azure.** Next, lesson 6.2 creates the café's first virtual
machine and runs the API on it.
