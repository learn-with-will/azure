---
slug: custom-domains-and-certificates
title: "Custom domains and certificates"
topic: app-service
kind: task
summary: "Give the café API the address orders.cornercafe.example: DNS records to point and prove ownership, a free managed certificate, an SNI binding and HTTPS only."
goal: "Map a subdomain to a web app with CNAME and TXT records, add a free App Service managed certificate, bind it, and require HTTPS."
requires: [web-apps, deployment-slots]
api: ["az webapp config hostname add", "az webapp config ssl create", "az webapp config ssl bind"]
aliases: [custom-domains-and-managed-tls]
tags: [app-service, custom-domain, dns, tls, certificates, https]
related: [web-apps, app-service, encryption, deployment-slots]
---
## Why you need it

> **Key idea:** customers should see **the café's name** in the address, with a working padlock.

The café API lives at an address ending in `azurewebsites.net`. It works and it has HTTPS, but it
isn't the café's. The owner wants `orders.cornercafe.example`, under the domain the café already
uses for email.

Two things make that work. **DNS** records point the name at the app and prove the café owns it.
A **certificate** for that name lets browsers connect over HTTPS without a warning. App Service can
create and renew the certificate for free.

This lesson uses `cornercafe.example` as the café's domain. `.example` is reserved for
documentation, so in the Try it section use a domain you own.

## The DNS records

> **Key idea:** a **CNAME** sends the name to the app; a **TXT** record **proves** you own it.

**DNS** (the Domain Name System) turns names into addresses. For a subdomain like `orders`,
Microsoft's tutorial uses two records:

| Record | What it does |
|---|---|
| CNAME `orders` | Points to the app's default host name |
| TXT `asuid.orders` | Holds the app's domain verification ID |

A **CNAME record** says "this name is another name for that one", so `orders.cornercafe.example`
leads to the app's `azurewebsites.net` name, wherever Azure moves it. A **root domain** such as
`cornercafe.example` can't use a CNAME; it takes an **A record** with the app's IP address instead,
and its TXT record is named just `asuid`.

The **TXT record** carries the app's **domain verification ID**, which App Service shows you.
Microsoft calls it optional but highly recommended: it stops another App Service customer from
claiming your subdomain if your DNS still points at a deleted app (a **subdomain takeover**).

> **You might think:** "I need Azure DNS to use a custom domain with App Service."
>
> **Actually:** the records can live with any DNS provider, such as your domain registrar. **Azure
> DNS** is an option: it hosts your domain's DNS zone in Azure, so you manage records with the same
> CLI and permissions. It doesn't sell domains; you point the domain's name servers at it.

## The managed certificate

> **Key idea:** the **free managed certificate** is created and **renewed** by App Service.

An **App Service managed certificate** is a free TLS certificate, issued by DigiCert, that App
Service creates for your custom domain and renews automatically, as long as the domain still meets
the requirements. Microsoft lists its limits:

- No **wildcard** names such as `*.cornercafe.example`.
- It **can't be exported**, so you can't use it anywhere else.
- No private DNS, and not available in App Service Environment.
- Domain names up to 64 characters, using letters, digits, dashes and periods.
- For a subdomain, the CNAME must point **directly** at the app's default host name; a chain of
  CNAMEs blocks issuing and renewal.

If the domain has a **CAA record** listing which authorities may issue certificates, it must allow
DigiCert. Both custom domains and managed certificates need a paid tier: **Basic** or higher for the
certificate. The Free tier can't use custom domains at all.

## Try it

You need the web app from lesson 7.2 (`RG`, `APP`), a domain you own where you can add DNS records,
and the plan on **B1** or higher. If you stayed on `S1` after lesson 7.3, that works.

**Step 1. Scale up, and set the name.** Replace the domain with yours:

```bash
# cafe-api (Bash)
az appservice plan update --name asp-cafe --resource-group $RG --sku B1
DOMAIN=orders.cornercafe.example
```

**Step 2. Get the values for DNS.**

```bash
# cafe-api (Bash)
az webapp show --name $APP --resource-group $RG \
  --query "{host:defaultHostName, verificationId:customDomainVerificationId}"
```

**Step 3. Create the two records** at your DNS provider: a CNAME named `orders` with the `host`
value, and a TXT named `asuid.orders` with the `verificationId` value. If the domain's zone is in
Azure DNS (resource group `rg-dns`), the CLI does it:

```bash
# cafe-api (Bash): only if the zone is in Azure DNS
az network dns record-set cname set-record --resource-group rg-dns \
  --zone-name cornercafe.example --record-set-name orders --cname "<host value>"
az network dns record-set txt add-record --resource-group rg-dns \
  --zone-name cornercafe.example --record-set-name asuid.orders --value "<verificationId value>"
```

New records can take a while to be visible, depending on the provider.

**Step 4. Add the domain to the app.** App Service checks the records before it accepts the name:

```bash
# cafe-api (Bash)
az webapp config hostname add --webapp-name $APP --resource-group $RG --hostname $DOMAIN
```

**Step 5. Create and bind the certificate.** **SNI** binding lets many certificates share one IP
address and costs nothing; IP-based binding is the paid alternative.

```bash
# cafe-api (Bash)
az webapp config ssl create --name $APP --resource-group $RG --hostname $DOMAIN
TP=$(az webapp config ssl list --resource-group $RG \
  --query "[?subjectName=='$DOMAIN'].thumbprint" --output tsv)
az webapp config ssl bind --name $APP --resource-group $RG \
  --hostname $DOMAIN --certificate-thumbprint $TP --ssl-type SNI
```

**Step 6. Require HTTPS, then test.** Microsoft's docs say App Service redirects HTTP to HTTPS by
default; setting it explicitly makes sure:

```bash
# cafe-api (Bash)
az webapp update --name $APP --resource-group $RG --https-only true
curl https://$DOMAIN/menu
```

The menu comes back over HTTPS at the café's own address.

**Step 7. Clean up.** Remove the records you added, then delete the resource group from lesson 7.2
with `az group delete --name $RG --yes --no-wait`, which removes the app and its certificate.
Don't leave the CNAME pointing at a deleted app: that's the takeover risk above.

## What a swap does with domains

> **Key idea:** custom domains and certificates **stay** with their slot.

Lesson 7.3's list of settings that don't swap includes custom domain names and TLS settings. That
is what you want: `orders.cornercafe.example` keeps pointing at production, whichever version is
in it.

## Common mistakes

- **Trying it on the Free tier.** Custom domains need a paid tier; managed certificates need Basic.
- **Skipping the TXT record.** It's what protects the subdomain from takeover.
- **Chaining CNAMEs.** The managed certificate needs the CNAME to point straight at the app.
- **Expecting a wildcard managed certificate.** It covers one name; buy or upload one for wildcards.
- **Deleting the app but not the DNS records.** A dangling CNAME invites takeover.

## Recap

- A subdomain uses a CNAME to the app's default host name and a TXT `asuid.<subdomain>` record.
- A root domain uses an A record and a TXT `asuid` record.
- The free managed certificate is issued by DigiCert, renews itself, and has no wildcard or export.
- Bind it with SNI; require HTTPS with `--https-only true`.
- Custom domains need a paid tier; managed certificates need Basic or higher.

**You've finished chapter 7.** The café's API runs on App Service, deploys without downtime, and
answers at its own address. Next, chapter 8 adds Azure Functions for the nightly sales report.
