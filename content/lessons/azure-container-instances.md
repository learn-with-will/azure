---
slug: azure-container-instances
title: "Azure Container Instances"
topic: containers
kind: task
summary: "Run the café's API image with one command: a container group, a DNS name, environment variables, restart policies, and when ACI is enough and when it isn't."
goal: "Run a private image in Azure Container Instances with a user-assigned identity, reach it by DNS name, read its logs, and choose a restart policy."
requires: [azure-container-registry, managed-identities]
api: ["az container create", "az container logs", "--restart-policy"]
aliases: [deploying-single-containers-with-aci]
tags: [containers, aci, serverless, managed-identity]
related: [azure-container-registry, azure-container-apps, containers-on-azure, managed-identities]
---
## Why you need it

> **Key idea:** **Container Instances** runs a container in Azure with **no** VM, cluster or plan to set up.

The café's image is in its registry (lesson 15.2). Before choosing a home for every day, the
developers want to see it run in Azure. **Azure Container Instances (ACI)** is the quickest way:
one command creates a **container group**, one or more containers that share a host, a network
and a lifecycle. Azure starts it in seconds and bills by the second for the CPU and memory you ask
for.

## Try it

You need the registry from lesson 15.2 (`RG`, `ACR`) with `cafe-api:1.0` in it.

**Step 1. An identity that may pull.** ACI pulls from ACR with a **user-assigned** identity;
Microsoft states that system-assigned identities aren't supported for ACI image pulls:

```bash
# cafe-api (Bash)
az identity create --name id-cafe-pull --resource-group $RG
IDID=$(az identity show --name id-cafe-pull --resource-group $RG --query id --output tsv)
IDPRINCIPAL=$(az identity show --name id-cafe-pull --resource-group $RG \
  --query principalId --output tsv)
az role assignment create --assignee-object-id $IDPRINCIPAL \
  --assignee-principal-type ServicePrincipal --role AcrPull \
  --scope $(az acr show --name $ACR --query id --output tsv)
```

**Step 2. Run the container.** The API reads its port from `PORT` (Docker course, lesson 5.4).
Set it, open the same port (the CLI's default is 80), and give the group a DNS name label:

```bash
# cafe-api (Bash)
az container create --resource-group $RG --name aci-cafe-api \
  --image $ACR.azurecr.io/cafe-api:1.0 \
  --acr-identity $IDID --assign-identity $IDID \
  --os-type Linux --cpu 1 --memory 1.5 \
  --ports 8080 --ip-address Public --dns-name-label cafe-api-$RANDOM \
  --environment-variables PORT=8080
```

**Step 3. Call it.** The name has the form `<label>.<region>.azurecontainer.io`:

```bash
# cafe-api (Bash)
FQDN=$(az container show --resource-group $RG --name aci-cafe-api \
  --query ipAddress.fqdn --output tsv)
curl http://$FQDN:8080/health
curl http://$FQDN:8080/menu
```

`/health` answers `ok`, and `/menu` lists the three menu items. Note the plain `http`: ACI
gives the container an address, not a certificate.

**Step 4. Read the logs.**

```bash
# cafe-api (Bash)
az container logs --resource-group $RG --name aci-cafe-api
```

It shows what the API printed at start, `Order API listening on port 8080`, as `docker logs` did on
the laptop.

**Step 5. Delete it.** A running group is billed every second:

```bash
# cafe-api (Bash)
az container delete --resource-group $RG --name aci-cafe-api --yes
```

## Restart policies

> **Key idea:** the **restart policy** decides what happens when the container's process **exits**.

| Policy | When the process exits |
|---|---|
| Always (default) | Restart it |
| OnFailure | Restart only after an error |
| Never | Don't restart a clean exit |

`Always` suits a server such as the API. For a task that runs and finishes, such as resizing the
day's menu photos, use `OnFailure` or `Never`; when it ends, the container's state is
`Terminated` and billing stops. Microsoft notes that after a **nonzero** exit code the platform
may still restart a container, even with `Never`.

Use `--secure-environment-variables` for values such as passwords: unlike ordinary environment
variables, they aren't shown in the container group's properties. Better still, use the identity to
read them from Key Vault (lesson 14.1).

> **You might think:** "ACI is serverless, so it scales like Functions."
>
> **Actually:** a container group runs the containers you asked for, no more. There's no HTTP
> autoscaling, no revisions and no TLS endpoint in the basic form; that's Container Apps' job.

## When ACI is enough

> **Key idea:** ACI suits **short jobs**, **tests** and **simple** tools; a growing web API needs more.

ACI fits when you need a container quickly and briefly: a test of a new image, a batch job, a
build agent, an internal tool. Other useful facts:

- Only **x64** (AMD64) images are supported, not ARM64.
- Containers can join a VNet subnet; outbound traffic from there must use a **NAT gateway**.
- **Multiple containers** in one group, such as a logging sidecar, are a Linux feature.

For the café's API, every day, lesson 15.4 moves to Container Apps.

## Common mistakes

- **Forgetting `--ports`.** The default is 80; open the port the API listens on.
- **A system-assigned identity for the pull.** ACI needs a user-assigned one.
- **Leaving test groups running.** They're billed until deleted.
- **Secrets in plain environment variables.** Use secure variables or Key Vault.
- **An ARM64 image.** ACI runs x64 images only.

## Recap

- ACI runs a container group in seconds, with no VMs to manage, billed by the second.
- Pull private images with a user-assigned identity that has AcrPull.
- A DNS name label gives an address `<label>.<region>.azurecontainer.io`; there's no built-in TLS.
- Restart policies: Always (default), OnFailure, Never.
- ACI suits tests and jobs; scaling web apps belong on Container Apps.

**You now know how to run an image in Azure with one command.** Next, lesson 15.4 gives the API a
scaling home on Container Apps.
