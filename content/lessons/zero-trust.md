---
slug: zero-trust
title: "Zero Trust"
topic: security
kind: concept
summary: "Verify explicitly, use least privilege, assume compromise: Zero Trust's principles, and defense in depth layer by layer for the café."
goal: "State the three Zero Trust principles, name the seven defense-in-depth layers, and map each to a control the café's Azure setup already uses."
requires: [azure-rbac, managed-identities, network-security-groups]
api: ["Zero Trust", "defense in depth", "Azure DDoS Protection"]
aliases: [zero-trust-architecture-in-azure]
tags: [security, zero-trust, defense-in-depth, least-privilege]
related: [encryption, microsoft-defender-for-cloud, azure-rbac, private-endpoints]
---
## Why you need it

> **Key idea:** a secure design doesn't **trust** anything just because it's **inside** the network.

The old model of security was a castle: a strong wall around the office network, and anyone inside
was trusted. The café's systems don't fit that picture. Its API runs in Azure, its staff sign in
from shops and home, its accountant from another company. There's no single wall to stand behind.

**Zero Trust** is the security model Microsoft recommends instead. Chapters 11 to 14 already built
most of it for the café; this lesson gives the ideas their names.

## The three principles

> **Key idea:** **verify explicitly**, use **least privilege**, and **assume compromise**.

Microsoft's Zero Trust guidance rests on three principles:

| Principle | In short |
|---|---|
| Verify explicitly | Decide on every request, using all signals |
| Use least privilege access | Only the access needed, only as long as needed |
| Assume compromise | Expect an attacker inside; limit the damage |

- **Verify explicitly.** Make access decisions from identity, device, location and risk signals,
  not from where the request comes from. For the café: MFA and Conditional Access (lesson 13.2).
- **Use least privilege access.** Microsoft's wording adds "for only as long as required". For the
  café: Reader for managers, Contributor only on the development group, a data reader role for the
  API's identity (lessons 13.3 and 13.4).
- **Assume compromise.** Microsoft previously called this **assume breach**. Design as if an
  attacker already has a foothold: segment the network, encrypt data, and watch for unusual
  activity, so one stolen credential doesn't open everything.

> **You might think:** "Zero Trust is a product I can buy and switch on."
>
> **Actually:** it's a way of designing. Azure provides the parts, such as Entra ID, RBAC, NSGs,
> private endpoints and Defender for Cloud, but you apply the principles to each access decision.

## Defense in depth

> **Key idea:** **layers** of protection, so a breach of one layer doesn't expose the data.

**Defense in depth** stacks protections around the data, so each layer slows an attacker and
raises an alert if the one before it fails. Microsoft's AZ-900 training describes seven layers,
from the outside in:

| Layer | The café's control |
|---|---|
| Physical | Microsoft's datacenters |
| Identity and access | Entra ID, MFA, RBAC |
| Perimeter | DDoS protection, firewalls |
| Network | VNets, NSGs, private endpoints |
| Compute | Patched VMs, or none at all |
| Application | Key Vault, managed identities |
| Data | Encryption, data roles |

```flow
p: Perimeter | DDoS, firewall @neutral
n: Network | NSGs, private endpoint @blue
a: Application | identity, Key Vault @primary
d: Data | encrypted orders @green
p -> n
n -> a
a -> d
```

A few layers need a word more:

- **Physical** security is Microsoft's job, part of the shared responsibility from lesson 1.2.
- **Perimeter.** Azure protects its own infrastructure from large **distributed denial of service
  (DDoS)** attacks. **Azure DDoS Protection** adds tuned protection for your own public addresses,
  as a paid tier. **Azure Firewall** is a managed, stateful firewall for whole networks, often
  placed in a hub (lesson 12.2); the café's small setup relies on NSGs (lesson 11.2) instead.
- **Compute.** Every VM is an operating system to patch. The café moved its API from a VM to App
  Service partly for this reason: Microsoft patches the platform.
- **Data.** The last layer: encryption, in lesson 20.2, and roles that separate managing a resource
  from reading its data.

## How the café measures up

> **Key idea:** most of Zero Trust is **habits** the café already follows.

Following the principles through the café's app:

- **Every request is verified.** Staff sign in with MFA; the API calls storage and Key Vault with a
  token for its own identity, not a shared key.
- **No standing broad access.** Developers can't touch production; the API reads photos but can't
  delete them.
- **A compromise stays small.** With the private endpoint from lesson 11.4 and public access
  turned off, the database can't be reached from the internet, so a leaked password alone isn't
  enough.

What's still missing is **detection**: noticing when something goes wrong. Lesson 20.3 adds it with
Microsoft Defender for Cloud.

## Common mistakes

- **Trusting the internal network.** A request from inside the VNet still needs authentication.
- **Granting access "just in case".** Least privilege means only what's needed now.
- **One strong layer instead of several.** A firewall doesn't help once a password leaks.
- **Treating Zero Trust as a product.** It's a design approach across every layer.
- **Forgetting detection.** Assuming compromise means watching for it, too.

## Recap

- Zero Trust has three principles: verify explicitly, use least privilege access, and assume
  compromise (formerly "assume breach").
- Defense in depth layers protections: physical, identity and access, perimeter, network, compute,
  application and data.
- Physical security is Microsoft's; the other layers are shared or yours, depending on the service.
- The café's MFA, RBAC, managed identities, NSGs, private endpoints and Key Vault already apply
  these ideas.

**You now know the ideas behind the café's security setup.** Next, lesson 20.2 looks at how its
data is encrypted.
