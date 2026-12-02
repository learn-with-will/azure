---
slug: access-denied
title: "Access denied"
topic: identity-and-access
kind: troubleshoot
summary: "AuthorizationFailed and 403 errors: no role, the wrong scope, a management role used for data, or a new assignment that hasn't taken effect yet."
goal: "Read AuthorizationFailed and 403 data errors, list a principal's role assignments, and fix missing roles, wrong scopes and propagation delays."
requires: [azure-rbac, managed-identities]
api: ["az role assignment list", "az role assignment create", "az ad signed-in-user show"]
aliases: []
tags: [identity, rbac, troubleshooting, authorization]
related: [azure-rbac, managed-identities, storage-access, microsoft-entra-id]
---
## What you see

> **Key idea:** you're **signed in** fine, but Azure **refuses** the action.

Three things go wrong in the café's first week with roles.

**A developer can't create a resource.** In a group where they expected access, `az` fails with
**AuthorizationFailed**. Microsoft documents the message in this form:

```text
The client '<client>' with object id '<objectId>' does not have
authorization to perform action '<action>' over scope '<scope>'
or the scope is invalid.
```

**The owner can't list the menu photos.** They have the Owner role on the subscription, yet
`az storage blob list ... --auth-mode login` stops with the CLI's own message:

```text
You do not have the required permissions needed to perform this operation.
Depending on your operation, you may need to be assigned one of the
following roles:
    "Storage Blob Data Owner"
    "Storage Blob Data Contributor"
    "Storage Blob Data Reader"
```

**The API's `/photos` route fails** right after lesson 13.4. The app's log shows a **403** from
Blob Storage with the error code **AuthorizationPermissionMismatch**.

## Why it happens

> **Key idea:** every action needs a role that **includes** it, assigned at a scope that **covers** it, and **in effect**.

The error names the parts to check: **who** (the object ID), **what** (the action) and **where**
(the scope). The usual causes:

| Cause | Typical sign |
|---|---|
| No role at all | AuthorizationFailed |
| Role at the wrong scope | Works in one group, not another |
| Management role, data action | Owner gets a data 403 |
| Assignment too new | Fails now, works later |

**The wrong scope.** The developers have Contributor on `rg-cafe-dev` (lesson 13.3). In
`rg-cafe-prod`, they have nothing, so creating a resource there fails. That's least privilege
working as intended, unless they should have had access.

**A management role used for data.** Owner and Contributor list `actions` but no `dataActions`
(lesson 13.3). They can manage the storage account, change its settings, even read its keys, but
reading blobs with an Entra sign-in needs a **data role**.

> **You might think:** "Owner can do everything, so Owner can read the blobs."
>
> **Actually:** Owner controls **the resource**, not **the data in it**. Reading blobs with
> `--auth-mode login` needs a role such as Storage Blob Data Reader, even for an Owner.

**An assignment that hasn't taken effect.** Microsoft says role changes can take **up to 10
minutes**, because Azure Resource Manager caches them. For managed identities that get a role
through a **group**, it's longer: Microsoft notes the managed identity back end keeps a cache per
resource for **around 24 hours**, so such changes can take hours.

## How to fix it

> **Key idea:** find **who** is calling, list **their** roles, then add the missing one at the **narrowest** scope.

**Step 1. Find the caller's object ID.** For your own sign-in:

```bash
# Cloud Shell
az ad signed-in-user show --query id --output tsv
```

For the web app's identity, it's the `principalId` from lesson 13.4; the error message also gives
it.

**Step 2. List what they have.** `--all` searches every scope in the subscription, and
`--include-inherited` adds assignments made higher up:

```bash
# Cloud Shell
az role assignment list --assignee <object-id> --all --include-inherited \
  --query "[].{role:roleDefinitionName, scope:scope}" --output table
```

Compare the result with the action and scope in the error. A missing row, a row at another scope,
or only Owner or Contributor for a data action, points to the cause.

**Step 3. Add the right role, at the narrowest scope that works.** For the owner and the photos,
a data role on the one storage account:

```bash
# Cloud Shell
az role assignment create --role "Storage Blob Data Reader" \
  --assignee-object-id <object-id> --assignee-principal-type User \
  --scope <storage-account-id>
```

Use `ServicePrincipal` as the type for a managed identity, `Group` for a group.

**Step 4. Give it time, then refresh.** Wait up to 10 minutes. Microsoft's advice for the portal,
the CLI and PowerShell is to **sign out and sign in again** to pick up the change. For the web app,
a restart clears any token the code is still holding in memory:

```bash
# cafe-api (Bash)
az webapp restart --name $APP --resource-group $RG
```

If the fix was adding a managed identity to a group, expect hours, not minutes; assigning the
role directly to the identity avoids that wait.

## Recap

- AuthorizationFailed names the caller, the action and the scope; check all three.
- List effective access with `az role assignment list --assignee ... --all --include-inherited`.
- Owner and Contributor manage resources; reading data with Entra ID needs a data role.
- New assignments take up to 10 minutes; sign out and in, or restart the app.
- Group-based roles for managed identities can take hours; prefer direct assignments.

**You now know how to find and fix a missing permission.** Next, chapter 14 keeps the café's
secrets in Azure Key Vault.
