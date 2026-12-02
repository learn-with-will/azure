---
slug: azure-container-apps
title: "Azure Container Apps"
topic: containers
kind: task
summary: "Give the café's API image a daily home: an environment, an app with HTTPS ingress, revisions for each release, KEDA scaling to zero, and Dapr in brief."
goal: "Deploy an ACR image to Azure Container Apps with ingress and a managed identity, add an HTTP scale rule, release a new revision, and explain scale to zero."
requires: [azure-container-registry, containers-on-azure]
api: ["az containerapp env create", "az containerapp create", "az containerapp update"]
aliases: [azure-container-apps-serverless-containers, container-apps-dapr-and-keda-integration]
tags: [containers, container-apps, keda, scaling, revisions]
related: [azure-container-instances, azure-container-registry, azure-kubernetes-service, autoscaling]
---
## Why you need it

> **Key idea:** **Container Apps** adds what ACI lacks: **HTTPS ingress**, **autoscaling** and **revisions**.

Lesson 15.3 ran the café's image, but by hand, on plain HTTP, with one fixed container. For every
day the API needs a stable HTTPS address, more copies at lunch, none at 3 a.m., and safe releases.
**Azure Container Apps** is a serverless platform for containers that provides all of that, built
on Kubernetes that Azure manages and hides.

## Environments, apps and revisions

> **Key idea:** an **environment** holds **apps**; every release of an app is a **revision**.

- A **Container Apps environment** is the boundary around a group of apps: they share a network and
  a place for logs. Microsoft describes it as a security boundary; apps inside can call each other.
- A **container app** is one service, such as `ca-cafe-api`, with its image, settings and ingress.
- A **revision** is an immutable snapshot of the app. Changing the image, container settings or
  scale rules creates a new revision; changing app-wide settings, such as ingress, secrets or the
  revision mode, doesn't.
- Each revision runs as one or more **replicas**, copies of the container.

## Try it

You need the registry from lesson 15.2 (`RG`, `ACR`) with `cafe-api:1.0`, and permission to assign
roles on it.

**Step 1. The environment.**

```bash
# cafe-api (Bash)
az containerapp env create --name cae-cafe --resource-group $RG --location westeurope
```

**Step 2. The app.** `--registry-identity system` gives the app a system-assigned identity and,
where it can, assigns it AcrPull on the registry. `--target-port 3000` is where the API listens:

```bash
# cafe-api (Bash)
FQDN=$(az containerapp create --name ca-cafe-api --resource-group $RG \
  --environment cae-cafe --image $ACR.azurecr.io/cafe-api:1.0 \
  --registry-server $ACR.azurecr.io --registry-identity system \
  --ingress external --target-port 3000 \
  --min-replicas 0 --max-replicas 5 \
  --scale-rule-name lunch-rush --scale-rule-type http \
  --scale-rule-http-concurrency 50 \
  --query properties.configuration.ingress.fqdn --output tsv)
curl https://$FQDN/health
```

The address is HTTPS, with a certificate Azure provides. `/health` answers `ok`.

**Step 3. Release a new version.** Build `1.1` as in lesson 15.2, then update the image:

```bash
# cafe-api (Bash)
az containerapp update --name ca-cafe-api --resource-group $RG \
  --image $ACR.azurecr.io/cafe-api:1.1
az containerapp revision list --name ca-cafe-api --resource-group $RG --output table
```

The list shows two revisions. In the default **single revision mode**, Microsoft describes how the
old revision keeps 100% of the traffic until the new one is ready, then is deactivated: a release
without downtime.

**Step 4. Read the logs.**

```bash
# cafe-api (Bash)
az containerapp logs show --name ca-cafe-api --resource-group $RG --tail 20
```

## Scaling with KEDA

> **Key idea:** **scale rules** add and remove replicas; with a minimum of **0**, an idle app costs nothing.

Container Apps scales with **KEDA**, Kubernetes Event-driven Autoscaling, so rules can watch HTTP
requests, TCP connections, CPU, memory or event sources such as queues. Microsoft's defaults:

| Setting | Default |
|---|---|
| Minimum replicas | 0 |
| Maximum replicas | 10 |
| HTTP concurrency per replica | 10 |
| Cool-down before scaling in | 300 seconds |

The café's rule adds a replica for every 50 concurrent requests, up to 5. At night, after the
cool-down, the app **scales to zero**; Microsoft states you aren't billed usage charges then. The
first request afterwards waits while a replica starts. If that wait matters, set
`--min-replicas 1`.

> **You might think:** "Scale to zero is always free and always a good idea."
>
> **Actually:** it trades cost for a slow first request. And an app with **no ingress** and no
> other scale rule would scale to zero with nothing to wake it; Microsoft warns to set a minimum of
> 1 or add a rule.

## Multiple revisions and traffic splitting

> **Key idea:** in **multiple revision mode**, you decide how much traffic each revision gets.

Switching to multiple revision mode lets several revisions run at once. You can send 10% of
traffic to `1.1` and 90% to `1.0`, watch, then move the rest, or give a revision a **label** with
its own URL for testing. The same blue-green idea as App Service's deployment slots (lesson 7.3).

## Dapr in brief

> **Key idea:** **Dapr** gives apps ready-made APIs for calling each other, state and messaging.

Container Apps can run **Dapr**, the Distributed Application Runtime, as a **sidecar** next to your
container. Your code calls Dapr's APIs over HTTP or gRPC for service-to-service calls, state
stores, publish-and-subscribe messaging and more, and Dapr talks to the actual services. It matters
when the café splits into several services; a single API doesn't need it.

## Common mistakes

- **The wrong `--target-port`.** Ingress must point where the container listens.
- **No ingress, minimum 0, no rule.** The app scales to zero and never wakes.
- **Expecting an instant first response after a quiet night.** Scale from zero takes a moment.
- **Assuming every change is a new revision.** Ingress, secrets and Dapr settings are app-wide.
- **Registry passwords in the app.** Use `--registry-identity` with AcrPull.

## Recap

- An environment holds apps; each app runs revisions, each revision runs replicas.
- `az containerapp create` with `--ingress external` gives an HTTPS address.
- `--registry-identity system` pulls from ACR with a managed identity.
- KEDA scale rules add replicas by HTTP load or events; a minimum of 0 scales to zero.
- Single revision mode swaps releases without downtime; multiple mode splits traffic.

**You now know how to run the café's API on Container Apps.** Next, lesson 15.5 looks at AKS, for
when a full Kubernetes cluster is worth it.
