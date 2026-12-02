---
slug: deployment-slots
title: "Deployment slots"
topic: app-service
kind: task
summary: "Deploy the café API's next version to a staging slot, test it at its own address, swap it into production with no downtime, and swap back if it's wrong."
goal: "Create a staging slot, deploy to it, keep slot-specific settings in place, swap into production, and roll back with a second swap."
requires: [web-apps, app-service]
api: ["az webapp deployment slot create", "az webapp deployment slot swap", "az webapp deploy"]
aliases: [deployment-slots-and-zero-downtime]
tags: [app-service, deployment-slots, staging, swap, zero-downtime]
related: [web-apps, app-service, deployment-workflows, web-app-that-wont-start]
---
## Why you need it

> **Key idea:** test the new version **in Azure**, then switch customers to it **without downtime**.

In lesson 7.2, every `az webapp deploy` went straight to the app customers use, and restarted it.
If the new version had a bug, customers found it first. The café wants to add a flat white to the
menu without that risk.

A **deployment slot** is a second live copy of the app, with its own address, running on the same
App Service plan. You deploy to the slot, check it, and then **swap** it with production. If the new
version misbehaves, you swap again and the old one is back.

## How a swap works

> **Key idea:** a swap **warms up** the new version first, then switches the **routing**.

Microsoft describes a swap from a source slot (here `staging`) into a target slot (`production`):

```sequence
@steps
actor you: You | swap command @neutral
actor stg: staging slot | new version @amber
actor prod: production slot | old version @primary
you -> stg: start the swap
= App Service applies production's slot-specific settings to staging and restarts it.
note stg: Warm up | a request to each instance @amber
= App Service waits until every instance returns any HTTP response.
note stg..prod: Routing switches | no requests dropped @green
= Customers now reach the warmed-up new version.
prod --> stg: old version moves here
= The previous production app sits in staging, ready to swap back.
```

All the preparation happens on the source slot; production keeps serving customers throughout, even
if the swap fails. That's why production should always be the **target**.

> **You might think:** "A swap copies the new files over the production app."
>
> **Actually:** nothing is copied. The two slots exchange places: the new version becomes production
> and the old one becomes staging. That's what makes swapping back instant.

## What moves and what stays

> **Key idea:** **code** and most settings move with a swap; some settings **stick** to their slot.

Microsoft's list of what's swapped includes the language version, app settings and connection
strings. What stays in its slot includes custom domains, certificates and TLS settings, scale
settings, managed identities and diagnostic log settings.

App settings swap by default, but you can mark one as a **deployment slot setting** so it stays
with its slot. For the café, `SHOP_NAME` should stick: the staging slot says "(staging)" so nobody
mistakes it for the real shop, and production keeps its own name after every swap.

## Try it

You need the web app from lesson 7.2, with `RG` and `APP` set as there. Slots need the **Standard**
tier or higher, so step 1 moves the plan off Free; it then costs money until step 7.

**Step 1. Scale the plan up.**

```bash
# cafe-api (Bash)
az appservice plan update --name asp-cafe --resource-group $RG --sku S1
```

**Step 2. Create the slot.** `--configuration-source` clones production's settings into it:

```bash
# cafe-api (Bash)
az webapp deployment slot create --name $APP --resource-group $RG \
  --slot staging --configuration-source $APP
```

A new slot has settings but **no content**; the next steps deploy to it.

**Step 3. Make `SHOP_NAME` stick.** `--slot-settings` adds the setting and marks it as a slot
setting. Do it for both slots:

```bash
# cafe-api (Bash)
az webapp config appsettings set --name $APP --resource-group $RG \
  --slot staging --slot-settings SHOP_NAME="Corner Café (staging)"
az webapp config appsettings set --name $APP --resource-group $RG \
  --slot-settings SHOP_NAME="Corner Café – Station Road"
```

**Step 4. Deploy the new version to staging.** Add the flat white to `menu` in `server.js`:

```javascript
// cafe-api/server.js (the menu, version 2)
const menu = [
  { id: "latte", name: "Latte", price: 3.5 },
  { id: "scone", name: "Scone", price: 2.8 },
  { id: "tea", name: "Tea", price: 2.2 },
  { id: "flat-white", name: "Flat white", price: 3.3 },
];
```

Then zip and deploy with `--slot staging`:

```bash
# cafe-api (Bash): run in the folder above cafe-api
(cd cafe-api && zip -r ../cafe-api.zip .)
az webapp deploy --name $APP --resource-group $RG --slot staging \
  --src-path cafe-api.zip --type zip
```

**Step 5. Test staging.** The slot has its own host name:

```bash
# cafe-api (Bash)
STAGING=$(az webapp show --name $APP --resource-group $RG --slot staging \
  --query defaultHostName --output tsv)
curl https://$STAGING/menu
```

```text
{"shop":"Corner Café (staging)","items":[{"id":"latte","name":"Latte","price":3.5},{"id":"scone","name":"Scone","price":2.8},{"id":"tea","name":"Tea","price":2.2},{"id":"flat-white","name":"Flat white","price":3.3}]}
```

Production, at `https://$HOST/menu` from lesson 7.2, still shows three items.

**Step 6. Swap, then check production.**

```bash
# cafe-api (Bash)
az webapp deployment slot swap --name $APP --resource-group $RG \
  --slot staging --target-slot production
curl https://$HOST/menu
```

Production now lists the flat white, and `"shop"` still says `Corner Café – Station Road`, because
that setting stuck to its slot. To roll back, run the same swap command again.

**Step 7. Back to Free.** The Free tier has no slots, so delete the slot first:

```bash
# cafe-api (Bash)
az webapp deployment slot delete --name $APP --resource-group $RG --slot staging
az appservice plan update --name asp-cafe --resource-group $RG --sku F1
```

If you go on to lesson 7.5, which needs a paid tier too, you can stay on `S1` until then.

## Swap with preview

> **Key idea:** **preview** pauses the swap so you can test staging with **production's** settings.

The `--action` option splits a swap into phases. `--action preview` applies production's settings
to staging and stops; you test; then `--action swap` completes it, or `--action reset` cancels it.
Use it when production settings, such as a database address, differ from staging's. Microsoft notes
that preview isn't available when App Service authentication is turned on in either slot.

## Slots share the plan

> **Key idea:** a slot is another app on the **same instances** as production.

Slots don't get machines of their own. They run on the App Service plan's instances, and Microsoft
counts an active slot as an active app competing for the same resources. A heavy load test against
staging slows production down too.

Each slot has its own host name. To keep names within DNS limits, Microsoft allows up to 40
characters for the app name and 19 for the slot name.

When a slot needs no manual check, **auto swap** (`az webapp deployment slot auto-swap`) swaps it
into production automatically after each deployment to it, still with the warm-up first.

## Common mistakes

- **Swapping with staging as the target.** Production should always be the target, so all the
  restarts happen on the other slot.
- **Forgetting slot settings.** Without them, a staging database address would swap into production.
- **Expecting the Free or Basic tier to have slots.** Slots need Standard, Premium or Isolated.
- **Leaving the slot running.** Slots cost nothing extra, but they use the plan's resources, and a
  plan on S1 costs more than F1.
- **Long-running jobs during a swap.** The old production instances are recycled at the end of a
  swap; unfinished work is abandoned.

## Recap

- A deployment slot is a live copy of the app with its own address, on the same plan.
- Deploy to staging, test it, then swap with production as the target; swap again to roll back.
- A swap warms up the source slot, then switches routing, so no requests are dropped.
- App settings swap unless marked as slot settings (`--slot-settings`).
- Slots need the Standard tier or higher; Standard supports five.

**You now know how to release a new version with no downtime.** Next, lesson 7.4 investigates a web
app that won't start.
