---
slug: encryption
title: "Encryption"
topic: security
kind: concept
summary: "Encryption at rest is on by default with platform-managed keys; customer-managed keys live in Key Vault. In transit: TLS 1.2 or later."
goal: "Explain encryption at rest with platform- and customer-managed keys, encryption in transit with TLS and MACsec, and check the café's TLS minimums."
requires: [azure-key-vault, storage-accounts, azure-database-for-postgresql]
api: ["--min-tls-version", "customer-managed keys", "az webapp config show"]
aliases: [azure-data-encryption-at-rest-and-in-transit]
tags: [security, encryption, tls, key-vault, data-protection]
related: [zero-trust, azure-key-vault, storage-access, microsoft-defender-for-cloud]
---
## Why you need it

> **Key idea:** encryption keeps data **unreadable** to anyone without the **key**, on disk and on the wire.

The café's orders sit on a database disk, its photos in a storage account, and requests travel
between phones, the API and the database. If a disk were stolen from a datacenter, or traffic were
intercepted, the data should be useless to whoever has it. That's the last layer of defense in
depth from lesson 20.1: the data layer.

There are two halves: data **at rest**, stored on disks, and data **in transit**, moving across a
network.

## Encryption at rest

> **Key idea:** Azure encrypts stored data **by default**, with keys it **manages for you**.

Microsoft states that Azure encrypts data at rest by default using **platform-managed keys**. For
the services the café uses:

| Service | At rest |
|---|---|
| Azure Storage | Always on, 256-bit AES |
| Managed disks | On by default |
| Azure SQL Database | TDE, on for new databases |
| Cosmos DB | On by default |

**Transparent Data Encryption (TDE)** is Azure SQL's name for encrypting database files as they're
written. The café's PostgreSQL server also stores its data encrypted, with no setting to turn on.

> **You might think:** "I must turn on encryption for every new storage account."
>
> **Actually:** it's always on and can't be turned off. Microsoft states that all Azure Storage
> services enable server-side encryption by default, transparently to your app.

## Who holds the key

> **Key idea:** **platform-managed** keys need nothing from you; **customer-managed** keys give control, and work.

| Option | Who manages the key |
|---|---|
| Platform-managed (default) | Azure: creation, rotation, backup |
| Customer-managed | You, in Key Vault or Managed HSM |

Behind the scenes, Azure uses **envelope encryption**. Each block of data is encrypted with a
**data encryption key (DEK)**. With customer-managed keys, the DEKs are themselves encrypted by a
**key encryption key (KEK)** that stays in your Key Vault.

That gives you a powerful switch: disable the KEK, and the service can no longer decrypt the data.
Microsoft notes that this makes services such as storage accounts with customer-managed keys
inaccessible, which is the point for some regulations and a risk for everyone else. Lose the key,
and the data is lost with it; that's why lesson 14.1 recommended **purge protection** on vaults
that hold encryption keys.

Microsoft's advice is that most organizations can rely on platform-managed keys. The café has no
regulation that demands its own keys, so it keeps the default.

## Encryption in transit

> **Key idea:** **TLS** protects traffic to and from Azure; Microsoft encrypts its own links between datacenters.

**Transport Layer Security (TLS)** is the protocol behind `https://`. It encrypts traffic between a
client and a service and proves the service's identity with a certificate.

- **Between your users and Azure**, TLS. Microsoft states that Azure is moving to require **TLS 1.2
  or later** for all connections, and most services completed that by 31 August 2025.
- **Inside Microsoft's network**, traffic between datacenters outside Microsoft's physical control
  is encrypted at the network hardware with **MACsec** (IEEE 802.1AE), on by default.

For the café's own resources:

| Resource | TLS |
|---|---|
| App Service | Minimum 1.2 by default; 1.3 supported |
| PostgreSQL | TLS required; 1.2 and 1.3 only |
| Storage account | Set the minimum yourself |

The storage account is the one to watch. Microsoft documents that the portal sets the minimum to
TLS 1.2, but an account created with the CLI or a template doesn't set the property until you do.

## Try the check

> **Key idea:** **check** the TLS minimums once, and set them **explicitly** in scripts.

With the variables from lesson 14.3 (`RG`, `APP`, `ST`):

```bash
# Cloud Shell
az webapp config show --name $APP --resource-group $RG --query minTlsVersion
az storage account show --name $ST --resource-group $RG --query minimumTlsVersion
```

If the storage account shows nothing, set it:

```bash
# Cloud Shell
az storage account update --name $ST --resource-group $RG --min-tls-version TLS1_2
```

From now on, the café's scripts pass `--min-tls-version TLS1_2` when they create a storage
account. Lesson 21.1 shows how Azure Policy can insist on it for everyone.

## Common mistakes

- **Turning on customer-managed keys without a reason.** They add work and a way to lose data.
- **Deleting or disabling a key encryption key.** Every service using it stops reading its data.
- **Assuming the CLI sets a TLS minimum on storage.** Set `--min-tls-version TLS1_2` explicitly.
- **Old clients that only speak TLS 1.0 or 1.1.** Azure is closing those doors; update them.
- **Thinking encryption replaces access control.** A user with a data role reads decrypted data.

## Recap

- Azure encrypts data at rest by default with platform-managed keys; Storage uses 256-bit AES.
- Customer-managed keys live in Key Vault or Managed HSM and wrap the data keys (envelope
  encryption); disabling them makes the data unreadable.
- TLS 1.2 or later protects traffic to Azure; MACsec encrypts traffic between Microsoft's
  datacenters.
- App Service defaults to TLS 1.2, PostgreSQL requires TLS, and storage accounts made with the CLI
  need `--min-tls-version TLS1_2`.

**You now know how the café's data stays encrypted.** Next, lesson 20.3 watches for threats with
Microsoft Defender for Cloud.
