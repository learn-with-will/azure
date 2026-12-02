---
slug: storage-access
title: "Storage access"
topic: storage
kind: task
summary: "Three ways to authorize storage requests: Entra roles, account keys and SAS. Share one photo for an hour with a user delegation SAS, then turn keys off."
goal: "Compare Entra ID, account keys and shared access signatures, create a user delegation SAS for one blob, and disallow Shared Key authorization."
requires: [blob-storage, access-tiers-and-lifecycle]
api: ["az storage blob generate-sas", "--as-user", "--allow-shared-key-access false"]
aliases: [shared-access-signatures-sas, storage-security-and-entra-id-rbac]
tags: [storage, security, sas, access-keys, entra-id, rbac]
related: [blob-storage, storage-accounts, azure-rbac, azure-key-vault]
---
## Why you need it

> **Key idea:** every request to a storage account must be **authorized**; you choose **how**.

The café's supplier wants the new cake photo to print on a flyer. You don't want to give them an
Azure account, and you certainly don't want to give them the key to the whole storage account. You
want a link that opens **one** photo, for **one hour**, and then stops working.

That's a **shared access signature (SAS)**. This lesson compares the three ways to authorize
storage requests, creates the safest kind of SAS, and then switches off the riskiest way.

## Three ways in

> **Key idea:** **Entra ID** is the recommended way; **keys** open everything; a **SAS** opens a little, for a while.

| Method | What it grants |
|---|---|
| Microsoft Entra ID | What your roles allow |
| Account access key | Everything in the account |
| Shared access signature | Chosen permissions, until it expires |

- **Microsoft Entra ID** is what lesson 9.3 used: `--auth-mode login` and a data role. Access follows
  the person or app's roles, and removing a role removes the access. Microsoft recommends it.
- **Account access keys** authorize requests with **Shared Key**. Each account has two keys, `key1`
  and `key2`, so you can renew one while apps use the other. A key is like a root password: anyone
  who has it can read, change and delete everything in the account. Lesson 5.3 used one through
  `--auth-mode key`.
- **Shared access signatures** are tokens added to a URL. Each one states what it allows, on which
  resource, and until when.

> **You might think:** "If I leave out `--auth-mode`, the CLI uses my sign-in."
>
> **Actually:** Microsoft's documentation says the CLI then tries to fetch the account **key**.
> Always pass `--auth-mode login` for data commands.

## Kinds of SAS

> **Key idea:** a **user delegation SAS** is signed with your **Entra sign-in**, not with an account key.

Azure Storage has three kinds:

- A **user delegation SAS** is signed with a **user delegation key** that you get with your Entra
  credentials. It works for Blob Storage, and Microsoft recommends it whenever a SAS is needed.
- A **service SAS** is signed with an account key and covers one service.
- An **account SAS** is signed with an account key and can cover several services.

A user delegation key lasts at most **7 days**, so a user delegation SAS can't outlive that. You
can also cancel them all at once with `az storage account revoke-delegation-keys`. To create one,
your role needs the `generateUserDelegationKey` action; **Storage Blob Data Contributor**, from
lesson 9.3, includes it.

```sequence
@steps
actor a: You | signed in with Entra ID @primary
actor s: Blob Storage | stcafephotos… @blue
actor p: Supplier | browser @neutral
a -> s: get a user delegation key
= The CLI does this for you with --as-user.
note a: Sign the SAS | read, one blob, 1 hour @amber
a -> p: send the URL with the SAS
p -> s: GET cake.jpg?…sig=…
s --> p: the photo, until it expires
```

## Try it

You need the photos account from lesson 9.3 (`RG`, `ST`) and your Storage Blob Data Contributor
role on it.

**Step 1. Upload the photo to share.**

```bash
# cafe-photos (Bash)
az storage blob upload --account-name $ST --container-name photos \
  --name cake.jpg --file photos/cake.jpg --auth-mode login
```

**Step 2. Pick an expiry time.** The CLI wants UTC in the form `2026-12-02T15:30Z`. On Linux and
Cloud Shell, `date` computes one an hour from now:

```bash
# cafe-photos (Bash)
END=$(date -u -d "1 hour" '+%Y-%m-%dT%H:%MZ')
echo $END
```

In PowerShell:

```powershell
# cafe-photos (PowerShell)
$END = (Get-Date).ToUniversalTime().AddHours(1).ToString("yyyy-MM-ddTHH:mmZ")
```

**Step 3. Create a read-only user delegation SAS for that blob.**

```bash
# cafe-photos (Bash)
az storage blob generate-sas --account-name $ST --container-name photos \
  --name cake.jpg --permissions r --expiry $END --https-only \
  --auth-mode login --as-user --full-uri --output tsv
```

- `--permissions r` allows reading only; no writes, no deletes.
- `--https-only` refuses requests over plain HTTP.
- `--as-user` makes it a user delegation SAS; it requires `--auth-mode login` and `--expiry`.
- `--full-uri` returns the blob's URL with the token already attached.

Microsoft's documentation shows the result's shape. Yours has your account name and real values:

```text
https://<account>.blob.core.windows.net/photos/cake.jpg?se=...&sp=r&...&sr=b&skoid=...&sig=...
```

`sp=r` is the permission, `sr=b` means one blob, and `se` is the expiry. `sig` is the signature: change
any part of the URL and it no longer matches, so the request is refused.

**Step 4. Use it.** Open the URL in a private browser window, or run `curl -o cake-copy.jpg "<url>"`.
No sign-in is needed. After the expiry time, the same URL is refused.

**Step 5. Turn off Shared Key.** Now that you work through Entra ID, the keys are only a risk.
Disallow them:

```bash
# cafe-photos (Bash)
az storage account update --name $ST --resource-group $RG \
  --allow-shared-key-access false
```

From then on, Azure Storage rejects every request signed with an account key, including service
and account SAS tokens. Your user delegation SAS keeps working, because it's authorized through
Entra ID. Microsoft notes that the setting is empty by default, and an empty value **allows** Shared
Key.

**Step 6. Clean up** when you've finished chapter 9: `az group delete --name $RG --yes --no-wait`.

> **You might think:** "Turning off keys is always safe."
>
> **Actually:** anything still using a key or a key-based connection string stops working, such as
> the `AzureWebJobsStorage` setting in chapter 8 or `--auth-mode key` in lesson 5.3. Check what
> uses an account before switching keys off.

## Anonymous access

> **Key idea:** new accounts **don't allow** anonymous reads unless you turn it on.

A container can be configured for anonymous read access, so anyone with the URL can read it with no
token at all. The CLI's `az storage account create` disallows this by default, and lesson 9.3 also
passed `--allow-blob-public-access false` to make it explicit. For one photo for one supplier, a
short-lived SAS is the better tool.

## Common mistakes

- **Sending the account key to a partner.** It grants everything; send a SAS for what they need.
- **Long-lived SAS tokens.** Microsoft advises near-term expiry; a leaked SAS works until it expires.
- **Granting more than read.** Give only the permissions the task needs.
- **Leaving out `--auth-mode login`.** The CLI then reaches for the account key.
- **Disallowing Shared Key before checking.** Apps that use keys or connection strings will fail.

## Recap

- Entra ID with roles is the recommended way to authorize storage requests.
- An account key grants full access; every account has two so you can renew them in turn.
- A SAS grants chosen permissions on chosen resources until it expires.
- A user delegation SAS is signed through Entra ID, lasts at most 7 days, and is Microsoft's
  recommendation for blobs.
- `--allow-shared-key-access false` makes the account reject key-signed requests.

**You now know how to share storage safely.** Next, chapter 10 gives the café's orders a proper home
in a database.
