---
slug: web-apps
title: "Web apps"
topic: app-service
kind: task
summary: "Run the café's Node.js API on App Service: a free plan, a web app, an app setting, a zip deployment and the log stream."
goal: "Create a Free App Service plan and a Node.js web app with the Azure CLI, deploy the café API as a zip file, set an app setting and read its logs."
requires: [app-service, resource-groups, azure-cli]
api: ["az appservice plan create", "az webapp create", "az webapp deploy"]
aliases: [deploying-apps-to-app-service]
tags: [app-service, web-app, nodejs, deployment, azure-cli]
related: [app-service, deployment-slots, web-app-that-wont-start]
---
## Why you need it

> **Key idea:** a web app lets Azure **run** the café's code, with no server for you to look after.

In lesson 6.2 the café's order API ran on a virtual machine. It worked, but the café now owns that
machine: its operating system updates, its Node.js version, and the service that keeps the API running.
Lesson 7.1 showed the alternative: App Service, where you hand over the code and Azure runs it.

This lesson does exactly that. By the end, the API answers on its own `azurewebsites.net` address,
reads a setting you change without touching the code, and prints its logs to your terminal.

> **Web app:** an app hosted by App Service. It runs on the machines of an **App Service plan**,
> which sets the size, the price tier and the operating system.

## Try it

You need the Azure CLI signed in (lesson 2.4), in Cloud Shell or on your own computer. Everything
here uses the **Free** tier, so it costs nothing.

**Step 1. The café's code.** Make a folder `cafe-api` with two files. Run `node server.js` in it if
you have Node.js, and open `http://localhost:3000/menu` to see the menu. The code reads two
**environment variables**, values the system hands to a program when it starts: `PORT` and
`SHOP_NAME`.

```javascript
// cafe-api/server.js
const http = require("node:http");
const port = process.env.PORT || 3000;
const shop = process.env.SHOP_NAME || "Corner Café";

const menu = [
  { id: "latte", name: "Latte", price: 3.5 },
  { id: "scone", name: "Scone", price: 2.8 },
  { id: "tea", name: "Tea", price: 2.2 },
];

const server = http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/menu") {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ shop, items: menu }));
  } else if (req.method === "GET" && req.url === "/health") {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ status: "ok" }));
  } else {
    res.writeHead(404).end();
  }
});
server.listen(port, () => {
  console.log(`Order API for ${shop} listening on port ${port}`);
});
```

```json
// cafe-api/package.json
{
  "name": "cafe-api",
  "version": "1.0.0",
  "private": true,
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "engines": {
    "node": ">=24"
  }
}
```

**Step 2. Names.** A web app's name becomes part of its web address, so it must be unique across
all of Azure. Adding a random number does that:

```bash
# cafe-api (Bash)
LOCATION=westeurope
RG=rg-cafe-dev
APP=app-cafe-api-$RANDOM
az group create --name $RG --location $LOCATION --tags environment=dev workload=cafe
```

If Cloud Shell restarts, the variables are gone; set them again with the same values (`echo $APP`
shows the name, so note it).

**Step 3. The plan.** A Free Linux plan:

```bash
# cafe-api (Bash)
az appservice plan create \
  --name asp-cafe \
  --resource-group $RG \
  --sku F1 \
  --is-linux
```

Don't leave out `--sku F1`. Without it, the CLI picks `P0V3`, a paid Premium tier.

**Step 4. The web app.** Create it on the plan, with Node.js as its runtime:

```bash
# cafe-api (Bash)
az webapp create \
  --name $APP \
  --resource-group $RG \
  --plan asp-cafe \
  --runtime "NODE:26"
```

`--runtime` takes the form `NODE:<version>`. The versions App Service supports change over time;
`az webapp list-runtimes --os linux` lists today's.

**Step 5. Deploy the code.** Zip the *contents* of `cafe-api` (not the folder itself) and send the
zip to the app:

```bash
# cafe-api (Bash)
cd cafe-api
zip -r ../cafe-api.zip .
cd ..
az webapp deploy \
  --resource-group $RG \
  --name $APP \
  --src-path cafe-api.zip \
  --type zip
```

On Windows without `zip`, use PowerShell's `Compress-Archive -Path cafe-api\* -DestinationPath
cafe-api.zip`. App Service starts a Node.js app with `npm start` when `package.json` has a `start` script; here that runs `node server.js`.

**Step 6. Call it.** Ask Azure for the app's address, then call the API:

```bash
# cafe-api (Bash)
HOST=$(az webapp show --name $APP --resource-group $RG \
  --query defaultHostName --output tsv)
curl https://$HOST/menu
```

```text
{"shop":"Corner Café","items":[{"id":"latte","name":"Latte","price":3.5},{"id":"scone","name":"Scone","price":2.8},{"id":"tea","name":"Tea","price":2.2}]}
```

If the first call is slow or fails, the app may still be starting; try again after a few seconds.

**Step 7. Change a setting.** The café's first shop is on Station Road:

```bash
# cafe-api (Bash)
az webapp config appsettings set \
  --resource-group $RG \
  --name $APP \
  --settings SHOP_NAME="Corner Café – Station Road"
```

Call `/menu` again: `"shop"` now says `Corner Café – Station Road`. You changed what the app does
without deploying anything.

**Step 8. Read the logs.** Turn on logging of what the app prints, then stream it:

```bash
# cafe-api (Bash)
az webapp log config --resource-group $RG --name $APP \
  --docker-container-logging filesystem
az webapp log tail --resource-group $RG --name $APP
```

Call the API in a browser and watch the lines arrive. Among them is the line your code prints at
start-up, with the port App Service chose. Press **Ctrl+C** to stop. If nothing appears, wait half
a minute and try again; Microsoft's quickstart says the same.

**Step 9. Clean up later.** Lessons 7.3 to 7.5 build on this app, so keep it for now; on the Free
tier it costs nothing. When you're done with chapter 7, delete the group and everything in it:

```bash
# cafe-api (Bash)
az group delete --name $RG --yes --no-wait
```

## App settings

> **Key idea:** app settings reach your code as **environment variables**.

In Microsoft's words, "app settings are variables passed as environment variables to the
application code". That is why step 7 worked: the code already read `process.env.SHOP_NAME`.
Settings are how the same code runs differently in different places: a test shop and a real shop,
a test database and the real one.

Two rules from the docs:

- Changing, adding or removing an app setting **restarts the app**, so the new value is read at
  start-up. Don't change settings during the lunch rush.
- Setting names may contain only letters, numbers, periods and underscores.

Passwords are settings too, but they don't belong here as plain text: lesson 14.1 keeps them in Key
Vault and lets the app setting point at them.

## How a request reaches the app

> **Key idea:** App Service picks the **port**; your app must listen on it.

Your app doesn't receive requests from the internet directly. App Service sits in front of it,
accepts the HTTPS request, and forwards it to the port it gave your app in the `PORT` variable:

```sequence
@steps
actor b: Customer | browser @neutral
actor s: App Service | front end @primary
actor a: Café API | your code @amber
b -> s: GET /menu over HTTPS
= HTTPS ends at App Service's load balancers; your code doesn't deal with certificates.
s -> a: forwards it to the port in PORT
= App Service set PORT when it started the app. The code listens on it.
a -> s: the menu as JSON
= Your app answers over plain HTTP inside App Service.
s -> b: the response
= The customer gets the answer over HTTPS.
```

That is why the code says `process.env.PORT || 3000`: the platform's port in Azure, 3000 on your
laptop. An app that always listens on 3000 starts, but App Service can't reach it (lesson 7.4).

## Deployment

> **Key idea:** a zip deploy copies your files and **restarts** the app.

`az webapp deploy --type zip` uploads the zip and puts its contents in the app's folder. By
default, App Service treats the zip as ready to run and doesn't install anything. The café API has
no dependencies yet, so that's fine. When it gets its first one (the PostgreSQL driver, in lesson
10.2), you'll set `SCM_DO_BUILD_DURING_DEPLOYMENT=true`, an app setting that makes App Service run
`npm install` during each deployment.

Zip deploy is one way of several. Others, such as GitHub Actions (chapter 19), end the same way:
new files, then a restart.

## Common mistakes

- **Forgetting `--sku F1`.** The default tier, `P0V3`, is a paid one, and you pay for the plan
  even when nobody visits the app.
- **Listening on a fixed port.** The app must use `process.env.PORT`, or App Service can't reach it.
- **Zipping the folder instead of its contents.** `package.json` must be at the top of the zip,
  not inside a `cafe-api` folder.
- **Using a name that's taken.** Web app names are global; add a random suffix.
- **Putting a password in an app setting.** It works, but anyone who can read the app's settings
  can read it. Use Key Vault (14.1).

## Recap

- A web app runs your code on the machines of an App Service plan; the plan sets tier, size and
  operating system.
- `az appservice plan create --sku F1 --is-linux` makes a free Linux plan; `az webapp create
  --runtime "NODE:26"` makes the app.
- `az webapp deploy --type zip` uploads the code; App Service starts it with `npm start`.
- App settings are environment variables, and changing one restarts the app.
- The app must listen on the port in `PORT`; `az webapp log tail` shows what it prints.

**You now know how to run the café's API on App Service.** Next, lesson 7.3 adds a staging slot,
so a new version can be tested before customers see it.
