---
slug: azure-container-registry
title: "Azure Container Registry"
topic: containers
kind: task
summary: "A private registry for the café's image: build it in Azure with az acr build, tags and repositories, tiers, pulling with a managed identity, and image scanning."
goal: "Create a registry, build and push an image with az acr build, list its tags, give a managed identity AcrPull, and explain tiers and vulnerability scanning."
requires: [containers-on-azure, managed-identities]
api: ["az acr create", "az acr build", "az acr repository show-tags"]
aliases: [azure-container-registry-acr-basics, container-security-and-acr-vulnerability-scanning]
tags: [containers, acr, registry, managed-identity, security]
related: [containers-on-azure, azure-container-instances, azure-container-apps, managed-identities]
---
## Why you need it

> **Key idea:** Azure services pull images from a **registry**; the café's should be **private**.

In the Docker course the café's image lived only on the developer's laptop. To run it on Azure, it
has to be in a registry that Azure can pull from. A public registry would show the café's code to
everyone. **Azure Container Registry (ACR)** is a private registry in your subscription, with
access controlled by Entra ID and roles, like everything since chapter 13.

## Registries, repositories and tags

> **Key idea:** a **registry** holds **repositories**; each repository holds **tagged** versions of one image.

A registry has a name that becomes its **login server**:

```text
crcafe12345.azurecr.io/cafe-api:1.0
└── registry ──────┘ └ repo ┘ └tag┘
```

The name must be unique across Azure, 5 to 50 letters and digits. Each image is a **repository**,
such as `cafe-api`, and each version a **tag**, such as `1.0`.

## Tiers

> **Key idea:** **Basic** for learning, **Standard** for most production, **Premium** for geo-replication and private endpoints.

| Tier | Suits |
|---|---|
| Basic | Learning and development |
| Standard | Many production uses |
| Premium | High volume, several regions |

All three have the same APIs, Entra authentication and webhooks; they differ in included storage
and throughput. **Premium** adds **geo-replication**, one registry served from several regions, and
**private endpoints** (lesson 11.4). You can change tier later with no downtime.

## Try it

You need the Azure CLI signed in and the `cafe-api` folder with its Dockerfile from the Docker
course. You don't need Docker: the build runs in Azure.

**Step 1. Create the registry.**

```bash
# cafe-api (Bash)
RG=rg-cafe-dev
ACR=crcafe$RANDOM
az acr create --resource-group $RG --name $ACR --sku Basic --location westeurope
```

**Step 2. Build and push in one command.** `az acr build` uploads the folder, builds the
Dockerfile with **ACR Tasks** and pushes the result:

```bash
# cafe-api (Bash)
az acr build --registry $ACR --image cafe-api:1.0 .
```

The output streams the Docker build, then ends by pushing to `<registry>.azurecr.io/cafe-api:1.0`.
The build runs on Linux in Azure, which also avoids a common surprise: an image built on an ARM
laptop won't run on services that need x64 images, such as Container Instances.

Microsoft notes that ACR Tasks runs are **temporarily paused for Azure free credits**. If the build
is refused on a free account, build locally with Docker and push instead:

```bash
# cafe-api (Bash)
az acr login --name $ACR
docker build --platform linux/amd64 -t $ACR.azurecr.io/cafe-api:1.0 .
docker push $ACR.azurecr.io/cafe-api:1.0
```

**Step 3. See what's there.**

```bash
# cafe-api (Bash)
az acr repository list --name $ACR --output table
az acr repository show-tags --name $ACR --repository cafe-api --output table
```

The first lists `cafe-api`; the second, `1.0`.

## Pulling without a password

> **Key idea:** give the **service's identity** the **AcrPull** role; leave the admin account **off**.

Each registry has an **admin account** with a username and password. Microsoft disables it by
default and describes it as meant for a single user, mainly for testing: it has full push and pull
access, and everyone using it looks like the same user.

The better way is a managed identity (lesson 13.4) with the **AcrPull** role on the registry:

```bash
# cafe-api (Bash)
ACRID=$(az acr show --name $ACR --query id --output tsv)
az role assignment create --assignee-object-id <principal-id> \
  --assignee-principal-type ServicePrincipal --role AcrPull --scope $ACRID
```

Lessons 15.3 and 15.4 do this for Container Instances and Container Apps. Registries can also use
a newer permissions mode with **repository-level** roles, such as Container Registry Repository
Reader; `az acr create` uses the classic mode unless you pass `--role-assignment-mode rbac-abac`.

> **You might think:** "A private registry means the images are safe."
>
> **Actually:** private controls **who** can pull. The image can still contain packages with known
> vulnerabilities; that needs scanning.

## Scanning images

> **Key idea:** **Microsoft Defender for Containers** scans registry images for known vulnerabilities.

**Defender for Containers**, a plan of Microsoft Defender for Cloud (lesson 20.3), performs
agentless vulnerability assessment of registry images and running containers, with daily re-scans
and remediation guidance. Findings appear as recommendations; the fix is usually a newer base image
and a rebuild, which `az acr build` makes quick.

## Common mistakes

- **Turning on the admin account for a service.** Use a managed identity with AcrPull.
- **Using only `latest`.** Tag each release, such as `1.0`, `1.1`, so you can roll back.
- **Building on an ARM laptop for an x64 service.** Build in Azure, or set the platform.
- **Premium "just in case".** Choose it for geo-replication or private endpoints, not by default.
- **Never rebuilding.** Base images get security fixes; rebuild and redeploy regularly.

## Recap

- ACR is a private registry; an image's full name is the registry's login server, the
  repository and the tag.
- Basic, Standard and Premium share features; Premium adds geo-replication and private endpoints.
- `az acr build` builds a Dockerfile in Azure and pushes the image, no local Docker needed.
- Services pull with a managed identity that has AcrPull; the admin account stays off.
- Defender for Containers scans registry images for vulnerabilities.

**You now know how to store the café's image privately in Azure.** Next, lesson 15.3 runs it with
one command.
