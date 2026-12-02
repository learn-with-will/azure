---
slug: a-leaked-secret
title: "A leaked secret"
topic: secrets-and-configuration
kind: troubleshoot
summary: "The database password and a storage key were pushed to GitHub. Rotate them first, then refresh the app, clean up the repository, and stop it happening again."
goal: "Respond to a leaked credential in the right order: rotate it, update Key Vault and the app, decide whether to rewrite history, and turn on secret scanning."
requires: [azure-key-vault, managed-identities]
api: ["az storage account keys renew", "az postgres flexible-server update", "az keyvault secret set"]
aliases: [avoiding-hardcoded-credentials]
tags: [security, secrets, key-vault, github, incident-response]
related: [azure-key-vault, managed-identities, storage-access, azure-database-for-postgresql]
---
## What you see

> **Key idea:** a secret that reached a repository must be treated as **known to others**.

A developer testing locally put the café's settings in a `.env` file, and it ended up in a commit
pushed to the café's GitHub repository:

```text
PGPASSWORD=<the database password>
PHOTOS_CONNECTION=DefaultEndpointsProtocol=https;AccountName=stcafephotos...;
  AccountKey=<the storage account key>;...
```

A teammate spots it in a pull request an hour later. Or GitHub does: on public repositories,
secret scanning runs automatically, and for recognized partner secrets GitHub **notifies the
provider**, which may act on the credential itself.

## Why it happens

> **Key idea:** secrets leak when they live in **files** next to the code.

A `.env` file, a test script, a config file with "just for now" values: anything in the working
folder can be committed with `git add .`. Once pushed, the secret is in the repository's
**history**, in every clone and fork, and possibly in tools that copied it. Deleting the file in a
new commit doesn't remove it from history.

> **You might think:** "I'll rewrite the history to remove it, and then it's gone."
>
> **Actually:** you can't reach other people's clones or forks. GitHub's advice is to **revoke or
> rotate** the secret first; once it no longer works, you generally don't need to rewrite history.

## How to fix it

> **Key idea:** **rotate first**, then update everything that uses the secret, then clean up and prevent.

**Step 1. Rotate the storage key.** Regenerating a key makes the old one stop working at once:

```bash
# Cloud Shell
az storage account keys renew --resource-group $RG --account-name $ST \
  --key primary --output none
```

**Step 2. Change the database password**, and store the new one as a new version of the secret
from lesson 14.1:

```bash
# Cloud Shell
NEWPW=$(openssl rand -base64 24)
az postgres flexible-server update --resource-group $RG --name $PG \
  --admin-password "$NEWPW" --output none
az keyvault secret set --vault-name $KV --name pg-password \
  --value "$NEWPW" --output none
```

**Step 3. Make the web app pick it up now.** Its Key Vault reference has no version, so it uses the
latest, but App Service may keep the old value for up to 24 hours. Microsoft documents a refresh
request:

```bash
# Cloud Shell
APPID=$(az webapp show --name $APP --resource-group $RG --query id --output tsv)
az rest --method post \
  --url "$APPID/config/configreferences/appsettings/refresh?api-version=2022-03-01"
```

**Step 4. Look for misuse.** The subscription's **activity log** records management actions such
as key changes and deletions; check it, and the storage account's and server's logs if you
collect them, for activity you don't recognize.

**Step 5. Clean up the repository.** Remove the file, and add `.env` to `.gitignore` so it isn't
committed again. Rewriting history is only worth it for data that **can't** be rotated, such as
personal data. If you do, GitHub documents `git-filter-repo --sensitive-data-removal`, and every
collaborator must then rebase onto the new history.

**Step 6. Remove the need for the secret.** The storage key shouldn't exist in the app at all:
lesson 13.4 reads photos with a managed identity, and lesson 9.5's
`--allow-shared-key-access false` makes the account reject key-signed requests. The database
password lives in Key Vault. Locally, developers use their own `az login` with
`DefaultAzureCredential`.

**Step 7. Turn on detection.** On GitHub:

- **Secret scanning** finds known secret formats in a repository; it runs automatically, for free,
  on public repositories.
- **Push protection** blocks pushes that contain secrets before they land. For your own account
  it's on by default for public repositories; for a repository, an administrator turns it on.

## Recap

- Treat any pushed secret as compromised, even if the repository is private.
- Rotate first: regenerate the storage key, change the password, store the new value in Key Vault.
- Refresh the app's Key Vault references, then check the logs for misuse.
- Rewrite history only for data that can't be rotated; remove the file and ignore `.env`.
- Prefer managed identities over keys, and turn on secret scanning and push protection.

**You now know what to do when a secret escapes.** Next, lesson 14.3 builds the café's whole
ordering app on Azure.
