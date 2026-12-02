---
slug: azure-key-vault
title: "Azure Key Vault"
topic: secrets-and-configuration
kind: task
summary: "Keep the café's database password in Key Vault: secrets, keys and certificates, RBAC roles, soft delete, purge protection, App Configuration."
goal: "Create a key vault, store a secret, let a web app read it through a Key Vault reference and its managed identity, and explain soft delete and purge protection."
requires: [managed-identities, azure-rbac, azure-database-for-postgresql]
api: ["az keyvault create", "az keyvault secret set", "@Microsoft.KeyVault(...)"]
aliases: [azure-key-vault-secrets-keys-certificates, app-service-key-vault-references, azure-app-configuration-centralized-settings]
tags: [security, key-vault, secrets, managed-identity, app-service]
related: [managed-identities, a-leaked-secret, azure-database-for-postgresql, access-denied]
---
## Why you need it

> **Key idea:** secrets belong in **one guarded place**, not scattered through settings and scripts.

Lesson 10.2 gave the café's API its database password as an app setting, `PGPASSWORD`. That
works, but anyone with Contributor on the web app can read it, it's copied into every environment
by hand, and there's no record of who looked at it.

**Azure Key Vault** is a service for storing and controlling access to secrets. Access is checked
with Entra ID and RBAC, and every request can be logged. The web app still gets `PGPASSWORD`, but
the value lives in the vault.

## What a vault holds

> **Key idea:** a vault stores three kinds of object: **secrets**, **keys** and **certificates**.

| Object | Example |
|---|---|
| Secret | The database password |
| Key | An encryption key |
| Certificate | The café's TLS certificate |

A **secret** is any small value you want to keep private: a password, a connection string, an API
token. **Keys** are cryptographic keys that the vault can use without handing them out.
**Certificates** are TLS certificates, which the vault can also renew. The café needs secrets.

Microsoft recommends **one vault per application per environment**, such as development,
pre-production and production. A vault's name is part of its address,
`https://<name>.vault.azure.net`, so it must be unique across Azure.

## Who may read it

> **Key idea:** vaults use **RBAC**, with **separate** roles for managing the vault and reading its contents.

New vaults use the **Azure role-based access control** permission model by default. The older
model, **vault access policies**, is now called legacy. The roles the café needs:

| Role | Allows |
|---|---|
| Key Vault Secrets Officer | Any action on secrets |
| Key Vault Secrets User | Read secret contents |
| Key Vault Reader | Metadata only |
| Key Vault Contributor | Manage the vault, not its contents |

As with Blob Storage in lesson 13.5, managing the resource and reading the data are separate:
**Key Vault Contributor** and even Owner can't read a secret's value without a data role.

## Try it

You need the web app from lesson 7.2 with its managed identity from lesson 13.4 (`RG`, `APP`,
`PRINCIPAL`), and the database password from lesson 10.2 in `PGPW`.

**Step 1. Create the vault.**

```bash
# cafe-api (Bash)
KV=kv-cafe-dev-$RANDOM
az keyvault create --name $KV --resource-group $RG --location westeurope
```

**Step 2. Give yourself permission to manage secrets.** Even as the vault's creator, you need a
data role:

```bash
# cafe-api (Bash)
KVID=$(az keyvault show --name $KV --query id --output tsv)
az role assignment create --role "Key Vault Secrets Officer" \
  --assignee $(az ad signed-in-user show --query id --output tsv) --scope $KVID
```

**Step 3. Store the password.** Wait a few minutes for the role to apply. `--output none` keeps
the value off your screen, because the command's output includes it:

```bash
# cafe-api (Bash)
az keyvault secret set --vault-name $KV --name pg-password \
  --value "$PGPW" --output none
```

**Step 4. Let the web app read it.** Its managed identity gets **Key Vault Secrets User** on this
vault only:

```bash
# cafe-api (Bash)
az role assignment create --role "Key Vault Secrets User" \
  --assignee-object-id $PRINCIPAL --assignee-principal-type ServicePrincipal \
  --scope $KVID
```

**Step 5. Replace the setting with a reference.**

```bash
# cafe-api (Bash)
az webapp config appsettings set --name $APP --resource-group $RG \
  --settings "PGPASSWORD=@Microsoft.KeyVault(VaultName=$KV;SecretName=pg-password)"
```

## Key Vault references

> **Key idea:** App Service **resolves** the reference with the app's identity; the code sees a normal setting.

A **Key Vault reference** is an app setting whose value has the form
`@Microsoft.KeyVault(...)`. App Service fetches the secret using the app's **system-assigned
identity**, by default, and passes the value to the app as `PGPASSWORD`. The café's code from
lesson 10.2 doesn't change at all.

Microsoft documents two forms:

```text
@Microsoft.KeyVault(SecretUri=https://<vault>.vault.azure.net/secrets/<name>)
@Microsoft.KeyVault(VaultName=<vault>;SecretName=<name>)
```

Without a version, the app uses the latest. App Service caches the values and fetches them again
every **24 hours**; any configuration change restarts the app and fetches them at once. If a
reference can't be resolved, for example because the role is missing, the app gets the reference
text itself as the value, and the database sign-in fails.

## Soft delete and purge protection

> **Key idea:** a deleted secret or vault can be **recovered** for a while; **purge protection** makes sure nobody can skip that.

**Soft delete** is on for every new vault and can't be turned off. A deleted vault, secret, key or
certificate stays recoverable for **7 to 90 days**, 90 by default; the period is set when the vault
is created and can't be changed afterwards. During it, the name stays taken: you can't create a
vault with the same name in that location.

**Purge protection** is optional. Without it, someone with permission can **purge** a deleted
item, removing it for good before the period ends. With it, nobody can; Microsoft recommends it
when keys encrypt data. Enabling it is **irreversible**, so the café turns it on for production
vaults, not for experiments.

> **You might think:** "Deleting the resource group removes the vault, so I can reuse its name."
>
> **Actually:** the vault is soft-deleted and keeps its name until the period ends, or until you
> purge it, if purge protection allows.

## App Configuration for everything else

> **Key idea:** **secrets** go in Key Vault; ordinary **settings** and **feature flags** can go in App Configuration.

**Azure App Configuration** is a service for managing application settings and **feature flags**
centrally, such as the shop name or "show the new menu". Microsoft describes it as complementing Key
Vault, which stores the secrets. The café, with one small API, keeps its few settings as app
settings for now.

## Common mistakes

- **Expecting Owner to read secrets.** Reading values needs a data role such as Secrets User.
- **One vault for everything.** Use a vault per application per environment.
- **Printing secrets in scripts.** Use `--output none` with `secret set`.
- **Expecting a rotated secret at once.** References refresh within 24 hours, or on restart.
- **Turning on purge protection in a test vault.** It can't be undone.

## Recap

- Key Vault stores secrets, keys and certificates, with access through Entra ID and RBAC.
- Key Vault Secrets User reads values; Key Vault Contributor manages the vault but not its contents.
- A Key Vault reference lets App Service fetch a secret with the app's managed identity.
- Soft delete keeps deleted items recoverable for 7 to 90 days; purge protection is irreversible.
- App Configuration holds ordinary settings and feature flags; Key Vault holds the secrets.

**You now know how to keep the café's secrets out of its settings.** Next, lesson 14.2 deals with
the day one gets out anyway.
