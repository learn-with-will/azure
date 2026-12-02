---
slug: sign-in-security
title: "Sign-in security"
topic: identity-and-access
kind: concept
summary: "Authentication versus authorization, multifactor and passwordless sign-in, Conditional Access policies and the licence they need, and Azure's mandatory MFA."
goal: "Tell authentication from authorization, explain MFA and passwordless sign-in, describe Conditional Access, and protect a small tenant's sign-ins."
requires: [microsoft-entra-id, azure-portal-and-cloud-shell]
api: ["Conditional Access", "security defaults", "passkeys"]
aliases: [authentication-vs-authorization-in-cloud, mfa-and-conditional-access-policies]
tags: [identity, authentication, mfa, passwordless, conditional-access]
related: [microsoft-entra-id, azure-rbac, zero-trust, azure-portal-and-cloud-shell]
---
## Why you need it

> **Key idea:** a stolen password shouldn't be **enough** to get in.

The café's manager reuses a password from a shopping site, and that site is breached. If the
password alone opens the café's Azure tenant, the attacker can read orders, change settings or run
up a bill. Sign-in security makes sure that the person signing in is really the account's owner.

## Authentication and authorization

> **Key idea:** **authentication** proves **who** you are; **authorization** decides **what** you may do.

- **Authentication (AuthN)**, in Microsoft's words, is the process of proving that you are who you
  say you are. It's what this lesson is about.
- **Authorization (AuthZ)** is granting an authenticated party permission to do something: what
  data it may access and what it may do with it. In Azure, that's role-based access control, in
  lesson 13.3.

The order matters: Azure first authenticates you, then authorizes each action against your roles.

## Multifactor authentication

> **Key idea:** **MFA** asks for a **second kind** of proof, so one stolen factor isn't enough.

Lesson 2.3 met MFA when signing in to the portal. Microsoft describes the factors as:

- **something you know**, typically a password;
- **something you have**, such as a phone or hardware key that isn't easily copied;
- **something you are**, biometrics such as a fingerprint or face scan.

MFA combines two or more. With the leaked password, the attacker still lacks the manager's phone.

## Passwordless sign-in

> **Key idea:** **passwordless** methods remove the password, the factor that's most often stolen.

Entra ID supports sign-in methods that don't use a password at all:

- **Windows Hello for Business**, for people with their own Windows PC: a PIN or face or fingerprint
  unlocks a key stored on the device.
- **Passkeys (FIDO2)**, on a security key or in the Microsoft Authenticator app. Microsoft calls them
  **phishing-resistant**: a fake sign-in page can't capture and reuse them.
- **Microsoft Authenticator** notifications, which users approve on their phone.

Each is itself multifactor: something you have (the device or key) unlocked by something you know or
are (a PIN or biometrics).

> **You might think:** "MFA with a text-message code is as good as it gets."
>
> **Actually:** any MFA beats a password alone, but codes and push approvals can still be phished or
> approved by mistake. Passkeys are phishing-resistant, which is why Microsoft pushes them.

## Conditional Access

> **Key idea:** **Conditional Access** is an **if-then** policy: **if** these signals, **then** this decision.

**Microsoft Entra Conditional Access** combines **signals** about a sign-in and makes a **decision**.
Microsoft describes policies at their simplest as if-then statements: if a user wants to access a
resource, then they must complete an action.

Signals include:

- the **user, group or agent** signing in;
- the **IP location**, such as the café's shops or another country;
- the **device**, and whether it's managed and compliant;
- the **application** being opened;
- **risk** detected for the sign-in or the user.

Decisions range from **block access**, the most restrictive, to **grant access**, possibly with
requirements: complete MFA, use a compliant device, use an approved app, and others.

```flow
s: Sign-in | user, place, device, app @neutral
p: Conditional Access policy @primary
b: Block @amber
g: Grant | after MFA @blue
s -> p
p -> b: risky or unknown place
p -> g: otherwise
```

For the café, two sensible policies: require MFA for everyone, and block sign-ins from countries
where nobody works. Conditional Access applies after the first factor, the password, has been
checked.

**Licences.** Conditional Access requires **Microsoft Entra ID P1** licences, or a plan that
includes them, such as Microsoft 365 Business Premium. Risk-based policies need **P2**. A tenant on
the free edition can turn on **security defaults** instead: a fixed set of protections, including
MFA, that Microsoft manages.

## Azure's mandatory MFA

> **Key idea:** Azure **requires** MFA for people who manage it, whatever your own settings.

As lesson 2.3 explained, Microsoft enforces MFA for Azure in two phases: the Azure portal since
October 2024, then, from 1 October 2025, the Azure CLI, Azure PowerShell, the mobile app and
infrastructure-as-code tools when they create, update or delete resources.

It applies to **user** accounts. Microsoft notes that automation using a **managed identity** or
**service principal** isn't affected, and recommends moving scripts that sign in as a user to such
**workload identities**. Lesson 13.4 does exactly that for the café's API.

## Common mistakes

- **Confusing authentication with authorization.** Who you are versus what you may do.
- **Running automation as a person's account.** Mandatory MFA will break it; use a managed identity.
- **Planning Conditional Access on the free edition.** It needs P1; use security defaults meanwhile.
- **Stopping at SMS codes.** Prefer passkeys or Windows Hello for Business where you can.
- **Blocking every country but one without an exception.** Keep an emergency admin account excluded.

## Recap

- Authentication proves identity; authorization grants permissions.
- MFA combines something you know, have or are; passwordless methods drop the password.
- Passkeys are phishing-resistant; Windows Hello for Business suits people with their own PC.
- Conditional Access turns signals into block or grant decisions; it needs Entra ID P1.
- Azure enforces MFA for users who manage it; automation should use workload identities.

**You now know how the café keeps sign-ins safe.** Next, lesson 13.3 decides what each person may do.
