---
slug: azure-portal-and-cloud-shell
title: "The Azure portal and Cloud Shell"
topic: azure
kind: task
summary: "Sign in to the Azure portal with multifactor authentication, find your way around, and open Cloud Shell: a signed-in Bash terminal in the browser."
goal: "Sign in to the Azure portal, find a service with global search, switch directories, open Cloud Shell in Bash, and say when to click and when to script."
requires: [accounts-tenants-and-subscriptions]
api: ["portal.azure.com", "shell.azure.com", "az account show"]
aliases: [azure-management-tools-portal-cli-powershell]
tags: [portal, cloud-shell, mfa, bash, azure-powershell, mobile-app]
related: [azure-cli, accounts-tenants-and-subscriptions, budgets-and-cost-alerts]
---
## Why you need it

> **Key idea:** the portal is where you **look**; Cloud Shell is where you **type**.

The café now has an account and a subscription (lesson 2.2). Next it needs a way in. Azure offers
several, and this lesson covers the two you can use with nothing but a browser:

- **The Azure portal**, a website for creating, changing and checking everything in Azure.
- **Azure Cloud Shell**, a terminal inside that website, with the Azure command-line tools already
  installed and signed in.

You will use the portal to look around and check results, and Cloud Shell (or the CLI on your own
computer, lesson 2.4) to do the work.

## Signing in

> **Key idea:** Azure sign-ins **require** a second check, not just a password.

> **Multifactor authentication (MFA):** signing in with a password plus a second proof, such as a
> code or approval in the Microsoft Authenticator app, or a passkey.

Microsoft now enforces MFA for Azure:

- Since October 2024, accounts that sign in to the **Azure portal** must complete MFA to create,
  read, change or delete anything.
- Since 1 October 2025, enforcement has been rolling out to the **Azure CLI, Azure PowerShell, the
  mobile app and infrastructure-as-code tools** for anything that creates, changes or deletes.

Microsoft's reason: its research shows MFA "can block more than 99.2% of account compromise
attacks". Set it up on the first sign-in when you're asked to, and never share the second factor.

## A tour of the portal

> **Key idea:** **search** is the fastest way to anything in the portal.

Open `https://portal.azure.com` and sign in. You land on **Home**: a **Create a resource** button,
a row of services, and your recently visited resources. The parts you'll use every day:

- **Global search**, the bar at the top. Type a service ("Resource groups"), a resource's name or a
  topic. It is quicker than any menu.
- **Portal menu**, behind the menu icon at the top left: all services and your favourites.
- **The header icons**, top right: **Cloud Shell**, notifications (long operations report here),
  settings, help, and **Copilot**, Microsoft's AI assistant for Azure.
- **Your account**, at the far right: who you're signed in as, and switching directories (tenants).
- **Breadcrumbs** under the header, to step back out of a page.

Two pages worth finding now, because later chapters use them:

- **Resource groups.** Every resource lives in one. Chapter 4 explains them.
- **Cost Management.** Where you see what the subscription costs. Chapter 5 sets a budget here.

## Cloud Shell

> **Key idea:** Cloud Shell is a terminal that's **already signed in**, with the tools installed.

> **Azure Cloud Shell:** a browser-based terminal for managing Azure, in Bash or PowerShell, run by
> Microsoft on a temporary machine for each session.

Cloud Shell comes with the Azure CLI, Azure PowerShell and other common tools, and signs them in as
you. You can open it from the portal's header or at `https://shell.azure.com`. Facts worth knowing:

- The machine it runs on is free. It times out after 20 minutes without any typing.
- You start either **without storage** (an ephemeral session: your files are deleted when the
  session ends) or **with a storage account**, which keeps your `$HOME` folder on a 5 GB file share.
  Regular storage costs apply to that account.
- Your account has the rights of a normal Linux user on the machine.

## Try it

**Step 1. Sign in.** Open `https://portal.azure.com`, sign in and complete the MFA prompt.

**Step 2. Search.** Click the search bar, type `Subscriptions` and open it. You should see the
subscription from lesson 2.2. Open it and note its **Subscription ID**, a long code of letters and
digits.

**Step 3. Open Cloud Shell.** Select the Cloud Shell icon in the header. The first time, choose
**Bash**, then **No storage account required**, pick your subscription and select **Apply**.

If Cloud Shell refuses to start with no storage, the subscription may need the `Microsoft.CloudShell`
resource provider registered. Open the subscription, then **Settings** › **Resource providers**,
search for `cloudshell` and select **Register**.

**Step 4. Ask who you are.** In Cloud Shell, run:

```bash
# Cloud Shell (Bash)
az account show --output table
```

It prints one row: your subscription's name and ID, the same ID you saw in step 2. You didn't sign
in again: Cloud Shell did that for you.

**Step 5. List your resource groups.**

```bash
# Cloud Shell (Bash)
az group list --output table
```

A new subscription may list none, or only groups Azure made for you. Lesson 4.2 creates the café's.

## Azure PowerShell and the mobile app

> **Key idea:** **PowerShell** and the **mobile app** reach the same Azure; pick what suits the job.

- **Azure PowerShell** is a set of PowerShell modules for Azure, with commands such as
  `Get-AzSubscription`. Choose **PowerShell** when Cloud Shell asks, or install the `Az` module
  locally. Most everyday tasks can be done with either tool; this course uses the CLI and notes
  where PowerShell differs.
- **The Azure mobile app** lets you check the health of resources and do common tasks, such as
  starting and stopping virtual machines, from your phone. It even opens Cloud Shell.

## Clicking or scripting

> **Key idea:** click to **explore**; script anything you'll do **twice**.

The portal is ideal for learning what a service offers and for checking results. Its forms show
every option with explanations. But clicks can't be repeated exactly, reviewed or shared. A command
can. That is why this course shows most steps as `az` commands, and why chapter 18 goes further and
describes whole environments in files.

## Common mistakes

- **Working in the wrong directory.** If a subscription is missing, check your account menu: you may
  be in another tenant.
- **Keeping files in an ephemeral session.** They're deleted when it ends. Mount storage if you want
  to keep scripts.
- **Expecting Cloud Shell to keep running.** It stops after 20 minutes idle; long jobs belong
  elsewhere.
- **Approving an MFA prompt you didn't start.** Deny it and change your password.

## Recap

- Azure requires multifactor authentication: for the portal since 2024, and for the CLI, PowerShell,
  the mobile app and IaC tools since October 2025 when they change anything.
- In the portal, global search finds services and resources fastest; the account menu switches
  directories.
- Cloud Shell is a free, signed-in Bash or PowerShell terminal in the browser; ephemeral sessions
  keep no files, mounted storage keeps `$HOME`.
- Azure PowerShell and the mobile app manage the same resources.
- Click to explore; script what you repeat.

**You now know how to get into Azure from a browser.** Next, lesson 2.4 looks closely at the `az`
command you just ran.
