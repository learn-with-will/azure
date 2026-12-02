---
slug: azure-kubernetes-service
title: "Azure Kubernetes Service"
topic: containers
kind: concept
summary: "What AKS runs for you and what stays yours: the managed control plane, node pools, upgrades, pricing tiers, Automatic mode, and Azure CNI Overlay."
goal: "Explain the split between AKS's managed control plane and your node pools, compare AKS Automatic and Standard, and choose a network model for a new cluster."
requires: [containers-on-azure, azure-container-apps, virtual-networks]
api: ["az aks create", "az aks get-credentials", "--network-plugin-mode overlay"]
aliases: [azure-kubernetes-service-aks-architecture, aks-cluster-networking-and-ingress]
tags: [containers, aks, kubernetes, networking, node-pools]
related: [containers-on-azure, azure-container-apps, virtual-machine-scale-sets, virtual-networks]
---
## Why you need it

> **Key idea:** **AKS** is real **Kubernetes**, with Azure running the hardest part for you.

Container Apps (lesson 15.4) hides Kubernetes. Some teams need it in full: many services, custom
networking rules between them, tools from the Kubernetes ecosystem, a platform team that already
knows it. **Azure Kubernetes Service (AKS)** is Azure's managed Kubernetes. If the café ever grows
into a chain with a dozen services and its own platform team, this is where they'd run. The
Kubernetes course on this site teaches Kubernetes itself; this lesson covers what Azure adds.

## The control plane is Azure's

> **Key idea:** Azure runs the **control plane**; you never see or patch its machines.

A Kubernetes cluster has two halves. The **control plane** decides what runs where: the API server
(`kube-apiserver`), the `etcd` database that stores the cluster's state, the scheduler and the
controllers. In AKS, Microsoft states that Azure operates these components, in both of AKS's modes.

The **nodes** are the VMs that run your containers, and they're in your subscription.

```flow
cp: Control plane | API server, etcd, scheduler @primary
sys: System node pool | CoreDNS and other system pods @blue
usr: User node pool | the café's services @green
cp -> sys: manages
cp -> usr: manages
```

## Node pools are yours

> **Key idea:** nodes come in **pools** of identical VMs; their **size**, **count** and **upgrades** are your decisions.

- A **node pool** is a group of nodes with the same VM size and settings. By default, AKS builds it
  on a **Virtual Machine Scale Set** (lesson 22.3).
- Every cluster has a **system node pool** for critical system pods such as CoreDNS. **User node
  pools** hold your applications, so they can have different sizes, for example one with GPUs.
- **Upgrades** of Kubernetes versions and node images are yours to schedule, manually or through
  automatic upgrade channels. Kubernetes versions have a limited support window, so a cluster that
  is never upgraded falls out of support.

AKS's cluster management comes in three **pricing tiers**: **Free**, with no financially backed
uptime SLA; **Standard**, with an uptime SLA, for production; and **Premium**, which adds long-term
support for older Kubernetes versions. Either way, you pay for the nodes' VMs.

> **You might think:** "AKS is managed, so Azure keeps my cluster up to date and right-sized."
>
> **Actually:** Azure manages the **control plane**. The node pools, their sizes, scaling and
> upgrade schedule are yours, unless you choose AKS Automatic.

## AKS Automatic and Standard

> **Key idea:** **Automatic** sets up and runs the nodes for you; **Standard** gives you every choice.

| Mode | Suits |
|---|---|
| AKS Automatic | Teams wanting less operational work |
| AKS Standard | Teams wanting full control |

Microsoft describes **AKS Automatic** as preconfigured for node management, scaling, security
guardrails and upgrades, while still exposing the Kubernetes API. **AKS Standard** expects you to
design node pools and their lifecycle. (The *Standard pricing tier* is a separate thing from AKS
Standard mode.)

## Networking

> **Key idea:** for most clusters, **Azure CNI Overlay**: pods get addresses from a **separate** range, not the VNet.

Pods need IP addresses. AKS offers several models:

- **Azure CNI Overlay** gives pods addresses from a private range separate from the VNet; traffic
  leaving the cluster uses the node's address. Microsoft recommends it for most scenarios, and the
  Azure CLI uses it by default.
- **Azure CNI Pod Subnet** gives pods addresses from a VNet subnet, so other resources see them
  directly; it's the recommended flat model.
- **Kubenet** is legacy and **retires on 31 March 2028**; Microsoft advises migrating to Azure CNI
  Overlay before then.

Overlay saves VNet addresses (lesson 11.1): thousands of pods don't use up the subnet. The
**Azure CNI Powered by Cilium** data plane can be combined with these and adds Kubernetes network
policies.

## What creating one looks like

> **Key idea:** one command creates the cluster; **`kubectl`** does the rest, as in the Kubernetes course.

For reference only (nodes are billed while the cluster exists):

```bash
# Cloud Shell
az aks create --resource-group rg-cafe-dev --name aks-cafe \
  --node-count 2 --network-plugin azure --network-plugin-mode overlay \
  --attach-acr $ACR --generate-ssh-keys
az aks get-credentials --resource-group rg-cafe-dev --name aks-cafe
kubectl get nodes
```

`--attach-acr` grants the cluster's identity AcrPull on the registry from lesson 15.2. From there,
deployments, services and ingress are plain Kubernetes.

## Common mistakes

- **Choosing AKS for one small app.** Container Apps runs it with far less work.
- **Never upgrading.** Old Kubernetes versions fall out of support.
- **Apps on the system node pool.** Give workloads their own user node pools.
- **New clusters on kubenet.** It retires in 2028; use Azure CNI Overlay.
- **Production on the Free tier.** It has no financially backed uptime SLA.

## Recap

- AKS is managed Kubernetes: Azure operates the control plane, you own the node pools.
- Node pools run on scale sets; system pools host system pods, user pools host your apps.
- Pricing tiers: Free (no SLA), Standard (uptime SLA), Premium (long-term support).
- AKS Automatic manages nodes, scaling and upgrades for you; AKS Standard leaves them to you.
- Azure CNI Overlay is the recommended default; kubenet retires on 31 March 2028.

**You now know what AKS takes off your hands and what it doesn't.** Next, chapter 16 stores the
café's loyalty data in Azure Cosmos DB.
