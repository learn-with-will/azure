---
slug: managed-identities
title: "Managed identities"
topic: identity-and-access
kind: task
summary: "The café's API reads menu photos with no key or password: a system-assigned identity, a data role, and DefaultAzureCredential in the code."
goal: "Turn on a web app's managed identity, give it a data role, read blobs with DefaultAzureCredential, and choose system- or user-assigned."
requires: [azure-rbac, blob-storage, web-apps]
api: ["az webapp identity assign", "az identity create", "DefaultAzureCredential"]
aliases: [managed-identities-for-azure-resources]
tags: [identity, managed-identity, rbac, blob-storage, sdk]
related: [azure-rbac, access-denied, storage-access, azure-key-vault]
---
## Why you need it

> **Key idea:** a **managed identity** lets an app sign in to Azure with **no secret** in its code or settings.

The café's API, running as a web app from chapter 7, should show the menu photos from lesson 9.3.
To read them, it has to prove who it is to Blob Storage. The tempting answer is the storage
account's key, pasted into an app setting. But a key is a password: anyone who sees it can read,
change or delete every blob, and it never expires.

A **managed identity** is an identity in Microsoft Entra ID that Azure creates for a resource, such
as a web app, and manages for it. The app asks Azure for a token, and Azure hands one over. There's
no password to store, rotate or leak, and, as lesson 13.2 noted, mandatory MFA doesn't apply to it.

## Two kinds

> **Key idea:** a **system-assigned** identity belongs to **one** resource; a **user-assigned** one is a resource of its **own**.

| | System-assigned | User-assigned |
|---|---|---|
| Created | By turning it on | As its own resource |
| Belongs to | One resource | Any you attach |
| Deleted | With the resource | Separately |

A system-assigned identity's service principal has the **same name** as the resource, so it's easy
to spot in role assignments. A user-assigned identity can be **shared**: three web apps that need
the same access can use one identity, with one set of role assignments. Microsoft calls
user-assigned identities the recommended type for its services; the café starts with the simpler
system-assigned one, and the last section adds a user-assigned one.

## How the app gets a token

> **Key idea:** inside Azure, the platform has a **local endpoint** that hands the app tokens for its identity.

```sequence
@steps
actor a: Web app | app-cafe-api… @green
actor e: Entra ID @primary
actor s: Blob Storage @blue
a -> e: token for storage, please
e -> a: token for the app's identity
a -> s: list photos, with the token
s -> a: blob names
note s: checks the identity's role
```

The app never sees a secret; it gets a short-lived **token** from the platform. Storage then checks,
as for any user, whether the identity has a role that allows the action.

## Try it

You need the web app from lesson 7.2 (`RG`, `APP`) and the photos account from lesson 9.3 (`ST`) in
the same resource group.

**Step 1. Turn on the system-assigned identity.**

```bash
# cafe-api (Bash)
PRINCIPAL=$(az webapp identity assign --name $APP --resource-group $RG \
  --query principalId --output tsv)
echo $PRINCIPAL
```

`principalId` is the identity's object ID in Entra ID.

**Step 2. Give it a data role on the photos account.** Reading is all the API needs:

```bash
# cafe-api (Bash)
SCOPE=$(az storage account show --name $ST --resource-group $RG --query id --output tsv)
az role assignment create --assignee-object-id $PRINCIPAL \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Reader" --scope $SCOPE
```

**Storage Blob Data Reader** on one account, not Contributor on the group: least privilege, from
lesson 13.3. Tell the app which account to use, with a setting that isn't a secret:

```bash
# cafe-api (Bash)
az webapp config appsettings set --name $APP --resource-group $RG \
  --settings PHOTOS_ACCOUNT=$ST
```

## The code

> **Key idea:** `DefaultAzureCredential` finds the **right** identity wherever the code runs.

Add the two Azure SDK packages to the API:

```bash
# cafe-api (Bash)
npm install @azure/identity @azure/storage-blob
```

Then a small module that lists the photos:

```javascript
// cafe-api/photos.js
const { DefaultAzureCredential } = require("@azure/identity");
const { BlobServiceClient } = require("@azure/storage-blob");

const account = process.env.PHOTOS_ACCOUNT;
const service = new BlobServiceClient(
  `https://${account}.blob.core.windows.net`,
  new DefaultAzureCredential()
);
const photos = service.getContainerClient("photos");

async function listPhotos() {
  const names = [];
  for await (const blob of photos.listBlobsFlat()) {
    names.push(blob.name);
  }
  return names;
}

module.exports = { listPhotos };
```

A route such as `GET /photos` in `server.js` can return `await listPhotos()`. Deploy as in lesson
7.2, with `SCM_DO_BUILD_DURING_DEPLOYMENT=true` set (lesson 10.2) so App Service installs the new
packages. There's no key anywhere: not in the code, not in the settings.

**What `DefaultAzureCredential` tries.** It works through a chain of credentials and uses the first
that succeeds. In `@azure/identity` 4.14, it tries the deployed ones first, then developer tools:

- **Deployed:** environment variables, workload identity, then **managed identity**.
- **Developer:** Visual Studio Code, the **Azure CLI**, Azure PowerShell, the Azure Developer CLI.

So the same code uses the web app's managed identity in Azure and your `az login` on your laptop,
if your own account has a data role on the account (lesson 9.3 gave you Contributor). With no
sign-in at all, it fails and lists every attempt; the start of the real message:

```text
AggregateAuthenticationError: ChainedTokenCredential authentication failed.
CredentialUnavailableError: EnvironmentCredential is unavailable. ...
CredentialUnavailableError: ManagedIdentityCredential: Authentication
failed. Message Attempted to use the IMDS endpoint, but it is not available.
```

> **You might think:** "In production I should name the exact credential, not let it guess."
>
> **Actually:** that's reasonable, and supported. Setting the environment variable
> `AZURE_TOKEN_CREDENTIALS` to `prod` limits the chain to the deployed credentials, or you can
> construct `ManagedIdentityCredential` directly.

## A user-assigned identity

> **Key idea:** create it **once**, give it roles **once**, attach it to **several** resources.

If the café later runs a second API that reads the same photos, a shared identity saves duplicating
role assignments:

```bash
# cafe-api (Bash)
ID=$(az identity create --name id-cafe-photos --resource-group $RG --query id --output tsv)
az webapp identity assign --name $APP --resource-group $RG --identities $ID
```

Give `id-cafe-photos` the data role (its `principalId`, as in step 2). In the code, the credential
needs to know which identity to use when an app has more than one; set the app setting
`AZURE_CLIENT_ID` to the identity's `clientId`.

## Common mistakes

- **Storing the account key "just for now".** Keys tend to stay; start with an identity.
- **Giving the identity Contributor.** It can't read blob data, and it can change the account.
- **Testing right after the role assignment.** Allow a few minutes; lesson 13.5.
- **Two identities on one app, no `AZURE_CLIENT_ID`.** The code may pick the wrong one.
- **Expecting local runs to use the managed identity.** Locally, it's your own sign-in.

## Recap

- A managed identity is an Entra identity Azure manages for a resource; there's no secret to store.
- System-assigned identities belong to one resource; user-assigned ones are shared and live on
  their own.
- The identity still needs a role, such as Storage Blob Data Reader, at the narrowest scope.
- `DefaultAzureCredential` uses the managed identity in Azure and your developer sign-in locally.

**You now know how to give the café's API access without a password.** Next, lesson 13.5 fixes the
"access denied" errors that come with it.
