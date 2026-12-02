---
slug: microsoft-azure
title: "Microsoft Azure"
topic: azure
kind: concept
summary: "What Azure is, the main groups of services and where each comes up in this course, and how Azure relates to Microsoft 365 and Microsoft Entra ID."
goal: "Describe Azure as Microsoft's public cloud, name its main groups of services with an example each, and tell it apart from Microsoft 365 and Entra ID."
requires: [cloud-computing, cloud-service-models, cloud-deployment-models]
aliases: [what-is-azure]
tags: [azure, services, microsoft-365, entra-id]
related: [accounts-tenants-and-subscriptions, azure-portal-and-cloud-shell, regions]
---
## Why you need it

> **Key idea:** Azure is the **public cloud** the café will rent from.

Chapter 1 explained the cloud in general: renting computing over the internet, in three service
models (IaaS, PaaS, SaaS), mostly from a public cloud. The café has chosen its provider: Microsoft
Azure. Before the owner signs up, they need a map of what Azure is and what it offers, so the many
product names that follow land somewhere.

There is also a naming muddle to clear up early. The café already pays Microsoft for email and Word
(Microsoft 365), and the owner's sign-in page says "Microsoft Entra". Are those Azure too?

## Azure

> **Key idea:** Azure is a large, growing **set of cloud services** run in Microsoft's datacenters.

Microsoft describes Azure as "a continually expanding set of cloud services that help you meet
current and future IT challenges". In chapter 1's terms:

- It is a **public cloud**: Microsoft builds and runs it, and anyone who pays can use it.
- It offers all three **service models**: virtual machines (IaaS), platforms that run your code
  (PaaS) and finished services.
- It runs on a **global network** of datacenters. Chapter 3 shows how they are organized into
  regions and zones.

Microsoft says Azure "provides hundreds of services". Nobody learns them all. You learn the groups
they fall into, and then the handful that solve your problem.

## The main groups of services

> **Key idea:** most of Azure falls into a few **groups**; learn the group first, then the service.

Here are the groups this course uses, with one example service each and the chapter that teaches
it:

| Group | Example service (chapter) |
|---|---|
| Compute | Virtual Machines (6), App Service (7), Azure Functions (8) |
| Storage | Storage accounts and Blob Storage (9) |
| Databases | Azure Database for PostgreSQL (10), Azure Cosmos DB (16) |
| Networking | Virtual networks (11, 12) |
| Identity | Microsoft Entra ID (13) |
| Containers | Container Apps and Container Registry (15) |
| Monitoring | Azure Monitor (17) |
| Management | Azure Resource Manager (4), Bicep (18), Azure Policy (21) |

There are other groups too, such as AI services, analytics and the Internet of Things. Microsoft
mentions Azure AI services and Azure OpenAI Service for adding language, vision, speech and
generative AI to apps. This course stays with the groups above, because they are what every app
needs.

## Starting small, then modernizing

> **Key idea:** most teams start by **moving** what they have, then improve one piece at a time.

Microsoft describes a common path: many teams start by moving their existing apps to virtual
machines in Azure. In their words, "the cloud is much more than a different place to run your VMs".
As skills grow, you "modernize one workload at a time", for example moving from servers you manage
yourself to managed databases, web apps that scale on their own, or code that runs only when
something happens.

The café follows the same path in Track 2. It first runs its order API on a virtual machine
(chapter 6), sees how much looking after that takes, then moves it to App Service (chapter 7) and
its data to a managed database (chapter 10).

## Azure, Microsoft 365 and Microsoft Entra ID

> **Key idea:** Microsoft 365 is **SaaS** you use; Azure is a cloud you **build** on; Entra ID holds the accounts for both.

Microsoft sells several clouds, and they share some parts:

- **Microsoft 365** is software as a service: email, Word, Excel, Teams. You pay per user and use the
  finished apps. You don't build anything on it.
- **Azure** is where you run your own apps and data: servers, databases, networks. You pay for what
  you use.
- **Microsoft Entra ID** is Microsoft's cloud service for accounts and sign-in. Your user accounts
  for Microsoft's cloud offerings are stored in an Entra **tenant**, and Microsoft 365 and Azure can
  use the same one.

> **Microsoft Entra ID:** Microsoft's cloud-based identity and access management service. It signs
> users in and controls what they may reach.

So the café's existing Microsoft 365 sign-ins can also be used for Azure. That is a convenience, not
a sign that the café already has Azure: Microsoft notes that the free Entra tenant that comes with
Microsoft 365 "does not include other Azure services and is not the same as an Azure trial or paid
subscription". Lesson 2.2 covers tenants and subscriptions properly.

> **You might think:** "Azure Active Directory and Microsoft Entra ID are two different products."
>
> **Actually:** they are the same service under a new name. Microsoft renamed Azure Active Directory
> (Azure AD) to Microsoft Entra ID. Older articles, scripts and error messages still say "Azure AD"
> or "AAD"; read them as Entra ID.

## How you work with Azure

> **Key idea:** every way of using Azure **talks to the same** management service.

You will meet three ways to work with Azure in this chapter:

- **The Azure portal**, a website where you click through forms (lesson 2.3).
- **Cloud Shell**, a terminal in the browser, already signed in (lesson 2.3).
- **The Azure CLI**, the `az` command, which this course uses for almost every step (lesson 2.4).

They are different doors into the same place. A resource group created in the portal shows up in
the CLI straight away, and the other way round. Chapter 4 explains why: they all send requests to
Azure Resource Manager.

## Common mistakes

- **Trying to learn every service.** Learn the groups, then pick the few services your app needs.
- **Thinking a Microsoft 365 subscription includes Azure.** It shares the accounts, not the
  services. Azure needs its own subscription.
- **Treating "Azure AD" and "Entra ID" as different things.** It is one service; only the name
  changed.
- **Assuming the cloud means only virtual machines.** Moving VMs is a start; managed services are
  where most of the work you no longer do comes from.

## Recap

- Azure is Microsoft's public cloud: hundreds of services in datacenters around the world.
- Its services fall into groups: compute, storage, databases, networking, identity, containers,
  monitoring and management, plus AI, analytics and more.
- Teams often start by moving VMs and then modernize one workload at a time.
- Microsoft 365 is SaaS; Azure is a cloud to build on; Microsoft Entra ID (formerly Azure AD) holds
  the accounts both can use.
- The portal, Cloud Shell and the CLI all manage the same resources.

**You now know what Azure is and how its services are grouped.** Next, lesson 2.2 sets up the café's
account, its tenant and its first subscription.
