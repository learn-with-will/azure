---
slug: cloud-service-models
title: "Cloud service models"
topic: cloud-computing
kind: concept
summary: "IaaS, PaaS and SaaS explained by who looks after what, with Microsoft's shared responsibility table and what always stays yours."
goal: "Tell IaaS, PaaS and SaaS apart, say which jobs move to Microsoft in each, and name the responsibilities that always stay with you."
requires: [cloud-computing]
aliases: [cloud-service-models-iaas-paas-saas, shared-responsibility-model]
tags: [iaas, paas, saas, shared-responsibility, fundamentals]
related: [cloud-computing, cloud-deployment-models, compute-options]
---
## Why you need it

> **Key idea:** "the cloud" is not one thing: it comes in **three** sizes of help.

Someone has to keep the café's back-office server alive: replace a broken disk, install security
updates, update Node.js, restart the app when it crashes. Today that is the owner's nephew, on
weekends.

The cloud can take some of those jobs away, but how many depends on what you rent: a bare
computer, a platform that runs your code, or a finished app. These three choices are called IaaS,
PaaS and SaaS. Knowing which is which tells you what you still have to do yourself.

## The stack

> **Key idea:** every app sits on a **stack** of layers, and someone looks after each layer.

Picture the café's app from the bottom up:

1. **The building**: the datacenter, its power, cooling and locks.
2. **The hardware**: the physical servers and the network cables between them.
3. **The operating system**: Linux or Windows, with its security updates.
4. **The app**: the café's code, the Node.js it runs on, and its settings.
5. **The data and the people**: the orders, and the accounts of whoever may sign in.

In the back office, the café owns all five layers. Microsoft calls that **on-premises**: on your
own premises, run by you. Each cloud service model hands some of the lower layers to Microsoft.

## Infrastructure as a service (IaaS)

> **Key idea:** with IaaS you rent the **hardware**, and run everything on it yourself.

> **IaaS (infrastructure as a service):** renting computing basics (virtual machines, disks,
> networks) and managing the operating system and everything above it yourself.

Microsoft looks after the building and the physical machines. You get a **virtual machine** (VM):
a computer made in software on Microsoft's hardware, which you use like your own server. You still
choose and update its operating system, install Node.js, copy the café's code onto it and keep it
running.

Microsoft's examples are Azure Virtual Machines, Azure Disk Storage and virtual networks. IaaS is
the closest to the back-office server: lesson 6.2 moves the café's API onto a VM almost unchanged.

## Platform as a service (PaaS)

> **Key idea:** with PaaS you bring the **code**, and Microsoft runs the machine under it.

> **PaaS (platform as a service):** a ready platform that runs your app, where the provider
> manages the virtual machines and operating systems for you.

You hand over the café's code and say "this is a Node.js app". Azure keeps the operating system
patched and Node.js installed, and starts your app. You never sign in to a server. In Microsoft's
words, you "deploy applications without managing VMs or operating systems".

Microsoft lists Azure App Service, Azure Functions, Azure SQL Database and Azure Storage as PaaS.
That last one surprises people: you never see a machine behind a storage account, you just store
files. Lesson 7.2 runs the café's API on App Service.

Functions go one step further: no app kept running, only small pieces of code that run when
something happens. This is often called **serverless** (chapter 8).

## Software as a service (SaaS)

> **Key idea:** with SaaS you just **use** a finished app.

> **SaaS (software as a service):** a complete application that the provider runs, which you use
> through a browser or an app.

Microsoft's examples are Microsoft 365 and Dynamics 365. For the café, SaaS would mean paying for
an online ordering service instead of running its own app: nothing to deploy, only the menu to add
and the sign-ins to manage. If a finished product does the job, there is no code to look after.

## Shared responsibility

> **Key idea:** moving to the cloud **shares** the work; it never hands over all of it.

Microsoft's **shared responsibility model** shows who looks after each layer in each model. Here is
its table, shortened:

| Layer | Who looks after it |
|---|---|
| Data, settings, accounts | You, in every model |
| Applications | You in IaaS; shared in PaaS and SaaS |
| Network controls | You in IaaS; shared in PaaS; Microsoft in SaaS |
| Operating system | You in IaaS; Microsoft in PaaS and SaaS |
| Hardware and datacenter | Microsoft, in every model |

Read it from the bottom: the further you move from IaaS to SaaS, the more of it becomes Microsoft's job.
"Shared" means each side has a part: on App Service, Microsoft runs the platform under the café's
app, but the café is still responsible for its own code, its settings and who can reach it.

The top row never changes. Microsoft's page puts it plainly: "For all cloud deployment types, you
own your data and identities." Whatever you rent, four jobs stay yours:

- **Data**: what you store, how it is protected, and which rules apply to it.
- **Devices**: the laptops and phones people use to reach your services.
- **Accounts**: creating them, and removing them when someone leaves.
- **Access**: who may do what, including sign-in checks such as multifactor authentication.

> **You might think:** "Once we're in the cloud, security is Microsoft's problem."
>
> **Actually:** Microsoft secures the layers it runs. If the café leaves an old employee's account
> active, or puts its order database where anyone can read it, no cloud model prevents that.

## Choosing for the café

> **Key idea:** pick the model with the **least** work that still fits what you need.

Most real systems mix models, and Microsoft says so too. The café's plan for this course:

| Part | Model | Where in the course |
|---|---|---|
| The menu page | PaaS | a storage account, lesson 5.3 |
| The order API | IaaS, then PaaS | a VM in 6.2, App Service in 7.2 |
| The orders database | PaaS | Azure Database for PostgreSQL, 10.2 |
| The nightly sales report | serverless | Azure Functions, chapter 8 |

A simple rule: start from SaaS and move down only when you need more control. Choose a VM when you
must pick the operating system, install unusual software or move an old app unchanged.

## Common mistakes

- **Treating PaaS as "less secure" because you can't see the server.** You lose access to the
  operating system, but you also lose the job of patching it. Microsoft lists delayed patching
  as a common gap in servers that companies run themselves.
- **Forgetting the top row.** Data, devices, accounts and access are always yours, in every model.
- **Picking IaaS by habit.** A VM feels familiar, but you then own its updates, its backups and its
  downtime. Choose it on purpose.

## Recap

- IaaS rents virtual machines, disks and networks; you run the operating system and the app.
- PaaS runs your code on a platform Microsoft manages; you bring the app and its settings.
- SaaS is a finished app you only set up and use.
- The shared responsibility table shows who looks after each layer; more moves to Microsoft as you
  go from IaaS to SaaS.
- Your data, devices, accounts and access always stay your responsibility.

**You now know the three service models and who does what in each.** Next, lesson 1.3 looks at the
other question: whose cloud it is, with public, private, hybrid and multicloud.
