---
slug: load-balancing
title: "Load balancing"
topic: connectivity
kind: concept
summary: "Spread traffic across servers and regions: Load Balancer, Application Gateway with a web application firewall, Front Door, Traffic Manager, and how to choose."
goal: "Explain what a load balancer and health probes do, tell regional from global and network from HTTP load balancing, and pick the right Azure service."
requires: [virtual-networks, network-security-groups, availability-zones]
api: ["Azure Load Balancer", "Azure Application Gateway", "Azure Front Door"]
aliases: [azure-load-balancer-vs-application-gateway, azure-front-door-and-traffic-manager]
tags: [networking, load-balancing, application-gateway, front-door, waf]
related: [virtual-networks, virtual-machine-scale-sets, autoscaling, slas-and-composite-availability]
---
## Why you need it

> **Key idea:** a **load balancer** gives many servers **one address**, and sends each request to a **healthy** one.

One VM running the café API is a single point of failure: if it stops, the API stops. Two VMs are
better, but customers can't be expected to choose between two addresses, and they shouldn't be
sent to a VM that's down.

A **load balancer** solves both. Clients use its single address. It spreads incoming traffic
across a **backend pool** of servers, and uses **health probes**, regular checks such as a request
to `/health`, to send traffic only to servers that answer.

## Two questions to choose by

> **Key idea:** ask whether traffic is **HTTP**, and whether it's **regional** or **global**.

Azure has four main load-balancing services. Two questions separate them:

- **What kind of traffic?** Some services work at the **network** level (OSI layer 4), with TCP or
  UDP connections and ports, and don't look inside. Others work at the **application** level
  (layer 7) and understand HTTP: URLs, host names, headers.
- **Where are the servers?** **Regional** services spread traffic within one region, across VMs and
  zones. **Global** services spread it across regions, and can send users to the nearest or a
  healthy one.

| Service | Kind |
|---|---|
| Load Balancer | Regional, layer 4 |
| Application Gateway | Regional, HTTP |
| Front Door | Global, HTTP |
| Traffic Manager | Global, DNS-based |

```flow
q: Web (HTTP) traffic? @primary
g1: Global? | across regions @neutral
g2: Global? | across regions @neutral
fd: Front Door @blue
ag: Application Gateway @blue
tm: Traffic Manager @amber
lb: Load Balancer @amber
q -> g1: yes
q -> g2: no
g1 -> fd: yes
g1 -> ag: no
g2 -> tm: yes
g2 -> lb: no
```

## Azure Load Balancer

> **Key idea:** **Load Balancer** spreads **TCP and UDP** traffic across VMs in one region.

Azure Load Balancer works at layer 4 and distributes TCP or UDP flows across VMs or virtual machine
scale sets, according to its rules and health probes. A **public** load balancer takes traffic from
the internet; an **internal** one balances traffic inside a VNet, for example from the café's web
tier to its API tier.

The current SKU for general use is **Standard**; Microsoft retired Basic on 30 September 2025.
Standard is **secure by default**: inbound flows are closed unless a network security group allows
them, and it can use zone-redundant frontends.

## Azure Application Gateway

> **Key idea:** **Application Gateway** routes **web requests** by URL or host name, and can add a **web application firewall**.

Application Gateway is a web traffic load balancer in one region. Because it reads HTTP, it can:

- route by **path**: `/menu` to one pool, `/orders` to another;
- host **several sites** on one gateway, by host name;
- **terminate TLS**, so certificates live on the gateway;
- autoscale and run across zones.

Its current generation is the **v2** family (Standard_v2 and WAF_v2); Microsoft retired v1 on 28
April 2026.

A **web application firewall (WAF)** inspects requests and blocks common attacks such as SQL
injection and cross-site scripting, centrally, instead of in each app. Azure's WAF runs on
Application Gateway, Front Door and some other services.

## Azure Front Door

> **Key idea:** **Front Door** is a **global** entry point for web apps, at Microsoft's network **edge**.

Microsoft describes Front Door as an advanced content delivery network. Users connect to the nearest
of Microsoft's edge locations around the world, and Front Door carries the request over Microsoft's
network to the best healthy **origin**, such as a web app in West Europe or North Europe. It can
cache content, terminate TLS at the edge, and apply a WAF. If one region fails its health probes,
traffic goes to another.

## Azure Traffic Manager

> **Key idea:** **Traffic Manager** balances with **DNS**: it answers with the address of a **healthy** endpoint.

Traffic Manager is a DNS-based load balancer for public endpoints across regions, inside or outside
Azure. When a client looks up the name, Traffic Manager answers with the address of an endpoint
chosen by its **routing method**, such as priority or lowest latency, skipping endpoints that fail
health checks. The client then connects **directly** to that endpoint; Traffic Manager never sees
the traffic itself, so it works for any protocol but can't inspect or terminate HTTP.

> **You might think:** "Traffic Manager and Front Door do the same thing."
>
> **Actually:** both route globally, but Front Door sits **in the path** of HTTP traffic and can
> cache, terminate TLS and filter; Traffic Manager only answers DNS queries.

## What the café would use

> **Key idea:** **one region** today; Front Door when it needs **two**.

The café's API runs on App Service, which balances across its own instances, so it needs no load
balancer yet. If it moved to VMs, a Standard Load Balancer or an Application Gateway with WAF would
sit in front. When the café opens in a second country and runs the API in two regions, Front Door
would send each customer to the nearest healthy one.

## Common mistakes

- **Using Traffic Manager when you need a WAF.** It only answers DNS; use Front Door or Application
  Gateway.
- **Load Balancer for URL-based routing.** It doesn't read HTTP; use Application Gateway.
- **No health probe endpoint.** Give the app a `/health` route the probe can call.
- **Expecting a public Standard Load Balancer to be open.** Inbound traffic needs an NSG rule.

## Recap

- A load balancer gives servers one address and sends traffic only to healthy ones, using health
  probes.
- Load Balancer: regional, layer 4 (TCP and UDP). Application Gateway: regional, HTTP, with WAF.
- Front Door: global HTTP entry point at Microsoft's edge. Traffic Manager: global, DNS-based.
- Choose by two questions: HTTP or not, regional or global.
- A web application firewall blocks common web attacks centrally.

**You now know how Azure spreads traffic.** Next, lesson 12.2 connects networks to each other and to
the café's shops.
