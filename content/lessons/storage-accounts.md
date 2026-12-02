---
slug: storage-accounts
title: "Storage accounts"
topic: storage
kind: concept
summary: "One storage account holds four services: Blob, Files, Queue and Table. Account types, endpoints, Azure Files shares, and the tools that move data in and out."
goal: "Name the services in a storage account and their endpoints, pick an account type, explain Azure Files, and choose a tool for moving data into Azure."
requires: [project-menu-page, azure-functions]
aliases: [azure-storage-account-types, azure-files-shares-and-protocols]
tags: [storage, storage-account, blob, azure-files, queues, azcopy]
related: [storage-redundancy, blob-storage, storage-access, project-menu-page]
---
## Why you need it

> **Key idea:** almost everything the café keeps that **isn't** in a database lives in a **storage account**.

You've already used storage accounts twice without looking inside. The menu page in lesson 5.3 was
a static website in one, and the function app in lesson 8.2 needed one of its own. Next come the
café's menu photos and its old receipts.

Microsoft describes a **storage account** as the container for all your Azure Storage data:
blobs, files, queues and tables, under one unique name, reachable over HTTP or HTTPS from anywhere.
Knowing what's inside it, and which kind to create, avoids surprises later.

## Four services in one account

> **Key idea:** **Blob** for files of any kind, **Files** for shares, **Queue** for messages, **Table** for simple records.

A standard account offers four data services:

| Service | Holds |
|---|---|
| Blob Storage | Unstructured data: images, documents, backups |
| Azure Files | File shares you mount like a network drive |
| Queue Storage | Messages to process later |
| Table Storage | Key-and-attribute records, no schema |

- **Blob Storage** is Microsoft's object storage. Microsoft lists serving images and documents to a
  browser, storing files for distributed access, and backups among its uses. The café's photos and
  receipts go here (lessons 9.3 and 9.4).
- **Queue Storage** stores messages of up to 64 KB, millions per queue, to be processed later. The
  kitchen notices in lesson 8.1 used one.
- **Table Storage** stores structured, schema-less records. Microsoft now documents it as part of
  Azure Cosmos DB (chapter 16).
- **Azure Files** is next.

## Azure Files

> **Key idea:** **Azure Files** gives you file shares in the cloud that computers **mount** like a drive.

**Azure Files** provides managed file shares over the standard **SMB** and **NFS** protocols. SMB
works from Windows, Linux and macOS; NFS from Linux. Many computers can mount the same share at
once, in Azure or on-premises.

Microsoft's main reasons to use it: replacing or extending an on-premises file server, moving an
app that expects a shared folder without changing its code, and shared storage for containers. With
**Azure File Sync**, a Windows server in the office keeps a local cache of an Azure file share, so
frequently used files stay fast while the rest live in Azure.

The café has little use for shares today; if the office kept its price lists on a shared drive,
this is where they'd go.

## Account types

> **Key idea:** **Standard general-purpose v2** fits nearly everything; **premium** types trade breadth for speed.

Microsoft recommends these types:

| Type | Use it for |
|---|---|
| Standard general-purpose v2 | Most scenarios; all four services |
| Premium block blobs | Fast, small or frequent blob access |
| Premium file shares | High-performance Azure Files |
| Premium page blobs | Page blobs only |

Premium types use SSDs for low latency, and each serves one kind of data. You **can't change** an
account's type after creating it; you'd create a new account and copy the data. The café uses
standard general-purpose v2, which `az storage account create` gives you as `--kind StorageV2`, its
default.

The name rules from lesson 4.4 apply: 3 to 24 lowercase letters and digits, unique across Azure.

## Endpoints

> **Key idea:** each service has its own **address**, built from the account name.

Every object in Azure Storage has a URL that includes the account name. With the standard
endpoints Microsoft recommends, each service gets its own host:

```text
# Standard endpoints for an account named stcafedev
https://stcafedev.blob.core.windows.net    Blob Storage
https://stcafedev.web.core.windows.net     Static website (lesson 5.3)
https://stcafedev.dfs.core.windows.net     Data Lake Storage
https://stcafedev.file.core.windows.net    Azure Files
https://stcafedev.queue.core.windows.net   Queue Storage
https://stcafedev.table.core.windows.net   Table Storage
```

A blob's URL adds the container and blob name:

```text
# A blob in the photos container
https://stcafedev.blob.core.windows.net/photos/latte.jpg
```

To list an account's endpoints:

```bash
# Cloud Shell
az storage account show --name stcafedev --resource-group rg-cafe-dev --query primaryEndpoints
```

> **You might think:** "Every storage URL is public, so anyone can read my files."
>
> **Actually:** an address isn't permission. Requests need authorization unless you allow
> anonymous reads, and lesson 9.5 shows how to keep it that way.

## Moving data in

> **Key idea:** pick the tool by **how much** data and **how often**.

Microsoft's AZ-900 training names these tools:

- **AzCopy**: a command-line tool that copies blobs or files to, from and between accounts. Its sync
  is one-way, from source to destination.
- **Azure Storage Explorer**: a desktop app for Windows, macOS and Linux to browse and manage
  storage; it uses AzCopy underneath.
- **Azure File Sync**: keeps Windows file servers and Azure Files in step, as above.
- **Azure Migrate**: a hub for assessing and migrating servers, databases and web apps.
- **Azure Data Box**: a physical device Microsoft ships to you for moving very large amounts of data,
  often tens of terabytes, when the network is too slow.

For the café's few hundred photos, the Azure CLI (lesson 9.3) or Storage Explorer is plenty.

## Common mistakes

- **Choosing a premium type for general use.** It supports one data type; start with
  general-purpose v2.
- **Expecting to change the account type later.** You can't; plan it, or copy to a new account.
- **Hard-coding an IP address for a storage account.** Microsoft warns it can change; use the name.
- **Shipping a Data Box for a few gigabytes.** Upload it over the network.

## Recap

- A storage account holds Blob, Files, Queue and Table data under one unique name.
- Standard general-purpose v2 is the right type for most work; premium types are specialised.
- Each service has its own endpoint: `<account>.blob.core.windows.net` and so on.
- Azure Files offers SMB and NFS shares; Azure File Sync caches them on Windows servers.
- AzCopy, Storage Explorer, File Sync, Azure Migrate and Data Box move data into Azure.

**You now know what a storage account holds.** Next, lesson 9.2 decides how many copies of it Azure
keeps, and where.
