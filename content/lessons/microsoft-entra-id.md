---
slug: microsoft-entra-id
title: "Microsoft Entra ID"
topic: identity-and-access
kind: concept
summary: "The directory behind every Azure sign-in: users, groups and applications in a tenant, single sign-on, guests from other organizations, Domain Services."
goal: "Describe what Entra ID holds (users, groups, applications), explain single sign-on and B2B guests, and say when Domain Services is needed."
requires: [accounts-tenants-and-subscriptions, azure-portal-and-cloud-shell]
api: ["az ad user list", "az ad group create", "az ad group member add"]
aliases: [microsoft-entra-id-fundamentals]
tags: [identity, entra-id, users, groups, sso, b2b]
related: [sign-in-security, azure-rbac, managed-identities, accounts-tenants-and-subscriptions]
---
## Why you need it

> **Key idea:** before Azure decides what someone may **do**, Entra ID establishes **who** they are.

Lesson 2.2 introduced the café's **tenant**, the directory that holds its accounts. Since then, the
owner has done everything alone. Now there are more people: a manager who checks costs, two
developers, an outside accountant. Each needs a sign-in and different permissions.

**Microsoft Entra ID** is Microsoft's cloud identity and access management service. It provides
authentication, policy enforcement and protection for users, devices, apps and resources. Every
Azure, Microsoft 365 or Dynamics 365 customer already has an Entra tenant. This chapter uses it:
who someone is (this lesson and 13.2), what they may do (13.3), and identities for apps (13.4).

## What a tenant holds

> **Key idea:** a tenant holds **users**, **groups** and **applications**, and each can be given access.

- **Users** are people's accounts, such as `ana@cornercafe.onmicrosoft.com`. Each signs in with its
  own credentials.
- **Groups** collect users so you can give access once, to the group, instead of to each person.
  A **security group** can contain users, devices and service principals and is used for access; a
  **Microsoft 365 group** contains users and adds a shared mailbox, calendar and files.
- **Applications** that sign people in, or call other services, are registered in the tenant. Each
  gets a **service principal**, its identity in the tenant, which can be given access like a user.

> **You might think:** "Entra ID is just Active Directory in the cloud."
>
> **Actually:** they share a family name, but Entra ID works with web protocols and cloud apps.
> Classic Active Directory's domain features, such as Kerberos and group policy, need **Microsoft
> Entra Domain Services**, described below.

## Groups for the café

> **Key idea:** give access to **groups**, so a new developer only needs **one** membership.

The café creates two security groups. With the CLI:

```bash
# Cloud Shell
az ad group create --display-name "Cafe Developers" --mail-nickname cafe-developers
az ad group create --display-name "Cafe Managers" --mail-nickname cafe-managers
az ad group member add --group "Cafe Developers" \
  --member-id $(az ad user show --id ana@cornercafe.onmicrosoft.com --query id --output tsv)
```

Lesson 13.3 gives each group a role in Azure. When a developer leaves, removing them from the group
removes their access everywhere the group had it.

Membership can be **assigned**, as above, or **dynamic**: a rule such as "department equals
Kitchen" adds and removes members automatically. Dynamic membership requires a Microsoft Entra ID
P1 licence.

## Single sign-on

> **Key idea:** **single sign-on** means one sign-in opens **every** app you're assigned.

With **single sign-on (SSO)**, users sign in once with one set of credentials and can open every
assigned application without signing in again. Entra ID verifies the user and confirms their
identity to each app, so the apps don't keep their own passwords.

For the café, staff sign in once in the morning and reach the Azure portal, Microsoft 365 and the
café's own back-office app, if it's registered with Entra ID. When someone leaves, disabling one
account closes every door.

## Guests from other organizations

> **Key idea:** **B2B collaboration** lets outsiders sign in with **their own** organization's account.

The café's accountant works for another firm and has a work account there. Rather than creating a
new café account for them, the café **invites** them as a **guest**. This is **B2B collaboration**,
part of **Microsoft Entra External ID**. The guest signs in with their own organization's
credentials; Microsoft describes how they authenticate at home and are then returned to the café's
tenant. The café gives the guest only the access they need, and can remove it at any time.

By default, all users in a tenant, guests included, can invite guests. The café's owner may want to
restrict that in the external collaboration settings.

## Microsoft Entra Domain Services in one line

> **Key idea:** for **old apps** that need a classic Windows domain, Azure can run one **for you**.

**Microsoft Entra Domain Services** provides managed domain services, such as group policy, LDAP and
Kerberos or NTLM authentication, for legacy applications that can't use modern authentication.
Microsoft deploys and maintains the domain; the café, with only modern apps, doesn't need it.

## Licences in brief

> **Key idea:** the **free** tier covers the basics; some features need **P1** or **P2**.

Every tenant includes Entra ID's free features, such as users and groups, and External ID's core
features are free for the first 50,000 monthly active users. Some features need paid licences, for
example **Microsoft Entra ID P1** for dynamic groups and Conditional Access (lesson 13.2), and **P2**
for risk-based policies. Microsoft 365 Business Premium also includes Conditional Access.

## Common mistakes

- **Giving access to individuals.** Use groups; people come and go.
- **Creating accounts for outsiders.** Invite them as B2B guests with their own credentials.
- **Expecting Kerberos or group policy from Entra ID.** That's Domain Services.
- **Planning on dynamic groups without P1.** Check licences before you rely on a feature.

## Recap

- Microsoft Entra ID is the cloud identity service behind every Azure sign-in.
- A tenant holds users, groups and applications; applications get service principals.
- Security groups carry access; membership can be assigned or dynamic (P1).
- SSO: one sign-in, every assigned app. B2B guests sign in with their own organization's account.
- Microsoft Entra Domain Services provides classic domain features for legacy apps.

**You now know who's who in the café's tenant.** Next, lesson 13.2 makes sure each sign-in is really
them.
