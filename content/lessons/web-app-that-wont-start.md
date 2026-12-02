---
slug: web-app-that-wont-start
title: "A web app that won't start"
topic: app-service
kind: troubleshoot
summary: "The café API answers with an Application Error page. Read the log stream and the deployment log, then fix the four usual causes: port, setting, version, start."
goal: "Diagnose a web app that won't start using az webapp log tail, the deployment log and the app's configuration, and fix the four usual causes."
requires: [web-apps, deployment-slots]
api: ["az webapp log tail", "az webapp log deployment show", "az webapp config show"]
tags: [app-service, troubleshooting, logs, nodejs, port]
related: [web-apps, app-service, deployment-slots, application-insights]
---
## What you see

A developer deploys a change to the café API. The deployment command finishes without an error,
but the API doesn't answer:

```bash
# cafe-api (Bash)
curl -i https://$HOST/menu
```

Instead of the menu, you get an error. In a browser, App Service
shows its own error page with the words **Application Error**. Nothing in the page says what went
wrong; that information is in the logs.

> **Key idea:** "Application Error" means App Service **couldn't get a response** from your app. It
> says nothing about why.

## Why it happens

> **Key idea:** App Service starts the app, then **pings** it on the port it chose; no answer, no site.

On Linux, App Service runs a Node.js app in a container. Microsoft describes the check it makes: the
app counts as started when its container starts **and answers an HTTP request** on the expected
port. If it never answers, App Service writes an event to the log and the site doesn't start.

```flow
start: Container starts | runs npm start @primary
app: Your code | listens on a port @amber
ping: App Service pings | on the PORT it set @blue
start -> app
app -> ping: answer?
```

So anything that stops the code answering on the right port breaks the site. Four causes cover most
cases.

### 1. The app listens on the wrong port

App Service sets the environment variable `PORT` and forwards requests to that port. Code that
always listens on 3000 starts fine, logs "listening on port 3000", and never receives the ping. The
café's code avoids this with `process.env.PORT || 3000`; a "tidy-up" that removes `process.env.PORT`
brings the problem back.

### 2. A required app setting is missing

If the code needs a setting to start, and the setting isn't there, it crashes. For example, a later
version of the API refuses to start without a database address:

```javascript
// cafe-api/server.js (version 3, first lines)
const dbUrl = process.env.DATABASE_URL;
if (!dbUrl) {
  console.error("DATABASE_URL is not set");
  process.exit(1);
}
```

Set on your laptop, missing in Azure, or left in a slot that didn't swap (lesson 7.3): the log shows
the message, then the container exits.

### 3. The wrong Node.js version

The app's runtime (for example `NODE:26`) decides which Node.js runs it. Code that uses a feature
from a newer Node.js than the runtime crashes on start. Microsoft recommends stating the version
in `package.json` too, with `"engines"`, so the deployment engine uses the same one.

### 4. The wrong start command

App Service starts a Node.js app with `npm start` when `package.json` has a `start` script, or with
a **startup command** you set. Common slips: no `start` script; a zip with `package.json` inside a
folder instead of at the top (lesson 7.2); a startup command that names a file that doesn't exist.

## How to fix it

Work through it in order:

1. **Stream the log and restart the app**, so you see the start-up from the beginning:

   ```bash
   # cafe-api (Bash): second terminal for the restart
   az webapp log tail --name $APP --resource-group $RG
   az webapp restart --name $APP --resource-group $RG
   ```

   Look for your app's own start-up line, a stack trace or error message, and App Service's message
   that the container didn't answer on its port. Lesson 7.2 turned on the logging this needs.

2. **Check the last deployment**, if the log shows nothing from your code:

   ```bash
   # cafe-api (Bash)
   az webapp log deployment show --name $APP --resource-group $RG
   ```

   It shows the log of the latest deployment; Microsoft notes that deployment logging is automatic.
   Failures here, such as a broken zip, mean the new code never arrived.

3. **Compare the configuration with what the code expects:**

   ```bash
   # cafe-api (Bash)
   az webapp config show --name $APP --resource-group $RG \
     --query "{runtime:linuxFxVersion, startup:appCommandLine}"
   az webapp config appsettings list --name $APP --resource-group $RG \
     --query "[].name" --output tsv
   ```

   The first shows the runtime and any startup command; the second lists setting **names** without
   their values.

4. **Fix the cause**, one change at a time:

   | Cause | Fix |
   |---|---|
   | Fixed port | Listen on `process.env.PORT` |
   | Missing setting | `az webapp config appsettings set` |
   | Wrong Node.js | `az webapp config set --runtime` |
   | Wrong start | Add a `start` script, or `--startup-file` |

   For the runtime, `az webapp config set --name $APP --resource-group $RG --runtime "NODE:26"`; for
   the start, `--startup-file "node server.js"` on the same command. Each change restarts the app.

5. **Prevent the next one.** Run the app locally with `PORT` set to an unusual value, as App Service
   does, and deploy to a staging slot first (lesson 7.3): a swap only completes after the new version
   answers its warm-up request.

The portal's **Diagnose and solve problems** page runs similar checks for you and is worth a look
when the logs aren't enough.

## Recap

- "Application Error" means App Service got no response from the app; the cause is in the logs.
- App Service pings the app on the port in `PORT`; the code must listen there.
- The four usual causes: wrong port, missing app setting, wrong Node.js version, wrong start command.
- `az webapp log tail` shows start-up; `az webapp log deployment show` shows the last deployment.
- Deploying to a staging slot first catches a broken start before customers see it.

**You can now find out why a web app won't start.** Next, lesson 7.5 gives the café API its own
domain name and a certificate.
