---
slug: project-menu-page
title: "Project: the café's menu page on Azure"
topic: costs
kind: build
summary: "Track 1 in one project: a tagged resource group, a storage account, the static website feature, the menu page online, its cost, and a clean delete."
goal: "Publish the café's menu page as a static website in Azure Storage with the Azure CLI, check it and its cost, and remove everything with one command."
requires: [budgets-and-cost-alerts, names-and-tags, azure-cli]
aliases: [static-website-hosting-in-blob-storage]
tags: [project, storage, static-website, azure-cli, costs]
related: [resource-groups, names-and-tags, budgets-and-cost-alerts, storage-accounts]
---
## What you'll build

The café's menu page, live on the internet at an Azure address, using what Track 1 taught:

- A **resource group** `rg-menu-page`, tagged, in the café's region (lessons 4.2 and 4.4).
- A **storage account** with a valid, unique name and the cheapest redundancy (lesson 4.4).
- The **static website** feature, which serves files from a storage account over HTTPS, with no
  server to run.
- Two pages: the menu and a "not found" page.
- A look at the cost in **Cost Management** (lesson 5.2), then **one command** that removes it all.

> **Static website:** a feature of Azure Storage that serves the files in a container named `$web`
> as a website. It suits pages that need no server-side code: HTML, CSS, JavaScript and images.

```flow
browser: Visitor's browser | phone or laptop @neutral
web: Static website | web.core.windows.net @primary
files: `$web` container | index.html, 404.html @green
browser -> web: GET /
web -> files: reads index.html
```

Microsoft's documentation states that enabling static website hosting is free; you pay for the
blob storage the site uses and the operations on it. For two small files, that's very little.

## Steps

You need the Azure CLI signed in to the café's development subscription (lesson 2.4). Cloud Shell
works; so does your own computer. The commands are for Bash; PowerShell notes follow each step that
differs.

**Step 1. The two pages.** Create a folder `menu-page` with a subfolder `site`, and these two files
in `site`, either on your computer or with Cloud Shell's built-in editor.

```html
<!-- menu-page/site/index.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Corner Café – Menu</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 30rem; margin: 2rem auto; padding: 0 1rem; }
    li { display: flex; justify-content: space-between; padding: .4rem 0; }
  </style>
</head>
<body>
  <h1>Corner Café</h1>
  <p>Open every day, 8:00–18:00.</p>
  <ul>
    <li><span>Latte</span><span>3.50</span></li>
    <li><span>Tea</span><span>2.20</span></li>
    <li><span>Scone</span><span>2.80</span></li>
  </ul>
</body>
</html>
```

```html
<!-- menu-page/site/404.html -->
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Not found – Corner Café</title></head>
<body>
  <h1>Sorry, that page isn't on the menu.</h1>
  <p><a href="/">Back to the menu</a></p>
</body>
</html>
```

**Step 2. Names.** In the `menu-page` folder, set three variables. `$RANDOM` adds a number so the
storage account name is unique; check it before going on:

```bash
# menu-page (Bash)
rg=rg-menu-page
loc=westeurope
st="stcafemenu$RANDOM"
az storage account check-name --name "$st" --query nameAvailable
```

If the answer is `false`, run the `st=` line again. In PowerShell, set the name with
`$st = "stcafemenu$(Get-Random -Maximum 99999)"`.

**Step 3. The resource group, tagged.**

```bash
# menu-page (Bash)
az group create --name "$rg" --location "$loc" \
  --tags environment=dev owner=yourname workload=cafe
```

**Step 4. The storage account.** `--sku Standard_LRS` keeps three copies in one datacenter, the
cheapest option. Without it, the CLI's default is `Standard_RAGRS`, which also copies everything to
a second region (lesson 9.2) and costs more.

```bash
# menu-page (Bash)
az storage account create --name "$st" --resource-group "$rg" --location "$loc" \
  --sku Standard_LRS --kind StorageV2 \
  --tags environment=dev owner=yourname workload=cafe
```

**Step 5. Turn on the static website.**

```bash
# menu-page (Bash)
az storage blob service-properties update --account-name "$st" --auth-mode key \
  --static-website --index-document index.html --404-document 404.html
```

`--auth-mode key` tells the CLI to look up the account's access key using your Azure sign-in and
use it for this command. Lesson 9.5 shows the safer alternative, signing in with a role instead
of a key. Azure creates the `$web` container for you.

**Step 6. Upload the pages.**

```bash
# menu-page (Bash)
az storage blob upload-batch --account-name "$st" --auth-mode key \
  --source site --destination '$web'
```

Note the **single quotes** around `'$web'`. In double quotes, Bash and PowerShell would both read
`$web` as a variable, which is empty, and the upload would fail. The command prints one entry per
file, each with `"Type": "text/html"`: the CLI sets the content type from the file extension, so
browsers show the pages instead of downloading them.

**Step 7. Open the page.**

```bash
# menu-page (Bash)
az storage account show --name "$st" --resource-group "$rg" \
  --query primaryEndpoints.web --output tsv
```

The address ends in `web.core.windows.net`. Open it in a browser.

## Check your work

**The menu shows.** The address from step 7 shows "Corner Café" and three items.

**The error page works.** Add `/no-such-page` to the address: you see "Sorry, that page isn't on
the menu."

**Both files are there.**

```bash
# menu-page (Bash)
az storage blob list --account-name "$st" --auth-mode key \
  --container-name '$web' --query "[].name" --output tsv
```

It prints `404.html` and `index.html`.

**Everything is tagged.** `az group show --name "$rg" --query tags` shows the three tags. Resources
don't inherit them, which is why step 4 tagged the storage account too.

**The cost is visible.** Leave the site up for a day or two, then open **Cost analysis** for the
subscription (lesson 5.2) and filter by the resource group `rg-menu-page`, or group by the tag
`workload`. Cost data can take up to 72 hours to appear, so an empty chart on the first day is
normal.

**It's gone when you're done.** Delete everything with one command:

```bash
# menu-page (Bash)
az group delete --name "$rg" --yes --no-wait
```

A little later, `az group exists --name rg-menu-page` answers `false`, and the address from step 7
stops working.

**If something fails:** a `StorageAccountAlreadyTaken` or invalid-name error means step 2 needs a new
name; an upload error mentioning the container usually means `$web` lost its single quotes; a page
that downloads instead of showing means its content type wasn't `text/html`.

## Recap

- A resource group per lifecycle, tagged at creation, makes clean-up one command.
- Storage account names are lowercase, 3–24 characters and unique across Azure; `--sku
  Standard_LRS` avoids the costlier default.
- The static website feature serves the `$web` container over HTTPS; enabling it is free.
- Cost analysis shows the project's cost after a delay; tags and resource groups make it easy to
  find.

**You've finished Track 1.** You know what the cloud is, how Azure is organized, where it runs, and
what it costs. Track 2 builds the café's real app: first on a virtual machine, then on managed
services.
