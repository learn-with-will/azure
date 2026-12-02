---
slug: blob-storage
title: "Blob storage"
topic: storage
kind: task
summary: "Store the café's menu photos as blobs: a container, upload, list and download with az storage blob, signed in with your own account and a data role."
goal: "Create a container, upload, list and download blobs with the Azure CLI using --auth-mode login and a Storage Blob Data role, and name the three blob types."
requires: [storage-accounts, storage-redundancy, azure-cli]
api: ["az storage container create", "az storage blob upload-batch", "--auth-mode login"]
aliases: [managing-blobs-with-azure-cli]
tags: [storage, blob-storage, containers, azure-cli, rbac]
related: [storage-accounts, access-tiers-and-lifecycle, storage-access, azure-rbac]
---
## Why you need it

> **Key idea:** a **blob** is any file you keep in Azure; a **container** groups blobs.

The café wants photos on its menu: a latte, a scone, a pot of tea. The API from chapter 7 shouldn't
keep them among its own files, which every new deployment replaces. They belong in **Blob
Storage**, where any app, page or person with permission can fetch them by URL.

This lesson creates a container, uploads the photos, lists and downloads them. It signs in with
your own Azure account instead of the account key that lesson 5.3 used, which is the safer habit.

## Containers and blobs

> **Key idea:** account → **container** → **blob**, and each one is part of the URL.

Microsoft's model has three levels:

- The **storage account** (lesson 9.1).
- A **container**, which organizes blobs like a folder. An account can have any number of
  containers, and a container any number of blobs.
- A **blob**: one object, such as `latte.jpg`.

So a photo's address is:

```text
# account, container, blob
https://<account>.blob.core.windows.net/photos/latte.jpg
```

Because the container name is part of a
web address, Microsoft's rules for it are strict: 3 to 63 characters, lowercase letters, digits and
single dashes, starting with a letter or digit.

## Blob types

> **Key idea:** almost everything is a **block blob**; the other two types have special jobs.

Azure Storage has three blob types:

- **Block blobs** hold text and binary data, up to about 190.7 TiB each. Photos, documents and
  backups are block blobs, and the CLI uploads block blobs unless told otherwise.
- **Append blobs** are optimized for adding to the end, for example log data.
- **Page blobs** hold random-access files up to 8 TiB, such as the virtual hard disks behind VMs.

## Signing in for data

> **Key idea:** to read or write **data**, your account needs a **data role**, even as the owner.

Azure separates managing a storage account from using the data in it. With `--auth-mode login`, the
CLI uses your Microsoft Entra sign-in for blob operations. Microsoft's quickstart points out that
even the account's owner needs an explicit data role, such as **Storage Blob Data Contributor**,
for this. Lesson 13.3 explains roles properly; here you give yourself one on this account only.

> **You might think:** "I created the storage account, so I can obviously upload to it."
>
> **Actually:** being Owner lets you manage the account and read its **keys**. Signing in without
> keys needs a data role. Microsoft's guidance is to prefer the sign-in: keys give full access to
> everything in the account (lesson 9.5).

## Try it

You need the Azure CLI signed in (lesson 2.4) and a folder `photos` with a few `.jpg` files.

**Step 1. An account for the photos.**

```bash
# cafe-photos (Bash)
RG=rg-cafe-dev
ST=stcafephotos$RANDOM
az group create --name $RG --location westeurope --tags environment=dev workload=cafe
az storage account create --name $ST --resource-group $RG --location westeurope \
  --sku Standard_LRS --allow-blob-public-access false
```

**Step 2. Give yourself a data role on that account.** Role assignments can take a few minutes to
take effect:

```bash
# cafe-photos (Bash)
ME=$(az ad signed-in-user show --query id --output tsv)
SCOPE=$(az storage account show --name $ST --resource-group $RG --query id --output tsv)
az role assignment create --role "Storage Blob Data Contributor" \
  --assignee $ME --scope $SCOPE
```

**Step 3. Create the container.**

```bash
# cafe-photos (Bash)
az storage container create --account-name $ST --name photos --auth-mode login
```

It prints `"created": true`. If you get an authorization error, the role hasn't arrived yet; wait a
minute and try again.

**Step 4. Upload the photos.** `upload` sends one file; `upload-batch` sends a folder:

```bash
# cafe-photos (Bash)
az storage blob upload --account-name $ST --container-name photos \
  --name latte.jpg --file photos/latte.jpg --auth-mode login
az storage blob upload-batch --account-name $ST --destination photos \
  --source photos --pattern "*.jpg" --overwrite --auth-mode login
```

The CLI sets each blob's content type from the file extension, `image/jpeg` here, so browsers show
the images. `--overwrite` replaces blobs that already exist, such as `latte.jpg` from the first
command; without it, the upload of an existing name fails.

**Step 5. List them.**

```bash
# cafe-photos (Bash)
az storage blob list --account-name $ST --container-name photos --auth-mode login \
  --query "[].{name:name, size:properties.contentLength}" --output table
```

With three small test files, the table looked like this:

```text
Name       Size
---------  ------
latte.jpg  14
scone.jpg  17
tea.jpg    12
```

**Step 6. Download one, and check its type.**

```bash
# cafe-photos (Bash)
az storage blob download --account-name $ST --container-name photos \
  --name latte.jpg --file latte-copy.jpg --auth-mode login
az storage blob show --account-name $ST --container-name photos --name latte.jpg \
  --auth-mode login --query "{type:properties.blobType, tier:properties.blobTier}"
```

The second command shows `"type": "BlockBlob"` and `"tier": "Hot"`; lesson 9.4 explains tiers.

**Step 7.** Keep the account for lessons 9.4 and 9.5, then delete the group:
`az group delete --name $RG --yes --no-wait`.

## Common mistakes

- **Using account keys out of habit.** `--auth-mode login` with a data role is safer.
- **Expecting the Owner role to be enough.** Data access needs a Storage Blob Data role.
- **Uppercase or underscores in container names.** Only lowercase letters, digits and dashes.
- **Keeping photos among the app's files.** A new deployment replaces them; store them as blobs.
- **Forgetting `--overwrite`.** Re-uploading a name that exists fails without it.

## Recap

- A storage account holds containers; containers hold blobs; all three appear in a blob's URL.
- Block blobs hold files; append blobs suit logs; page blobs back VM disks.
- `--auth-mode login` uses your Entra sign-in and needs a role such as Storage Blob Data Contributor.
- `az storage blob upload`, `upload-batch`, `list` and `download` cover everyday work.
- The CLI sets content types from file extensions.

**You now know how to store and fetch the café's files.** Next, lesson 9.4 makes old files cheaper
with access tiers and lifecycle rules.
