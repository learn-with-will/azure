---
slug: connecting-networks
title: "Connecting networks"
topic: connectivity
kind: concept
summary: "Link VNets with peering and hub-and-spoke, and reach the café's shops and office through VPN Gateway or ExpressRoute; Azure DNS in brief."
goal: "Explain VNet peering and hub-and-spoke, compare site-to-site VPN, point-to-site VPN and ExpressRoute, and choose a connection for the café's shops."
requires: [virtual-networks, private-endpoints]
api: ["az network vnet peering create", "VPN Gateway", "ExpressRoute"]
aliases: [vnet-peering-hub-and-spoke-architecture, hybrid-connectivity-vpn-and-expressroute]
tags: [networking, peering, hub-and-spoke, vpn-gateway, expressroute, dns]
related: [virtual-networks, private-endpoints, load-balancing, custom-domains-and-certificates]
---
## Why you need it

> **Key idea:** networks rarely live alone: they connect to **other VNets** and to **offices**.

The café's network from chapter 11 is one VNet in West Europe. Soon there will be more: a separate
VNet for production, perhaps one in another region. And the café's three shops and its office have
their own networks, with tills and a back-office PC that should reach the API privately, not over
the open internet.

Azure offers a few ways to join networks. This lesson covers each, and when the café would use it.

## VNet peering

> **Key idea:** **peering** joins two VNets so their resources talk over **private addresses**, on Microsoft's backbone.

**Virtual network peering** connects two VNets. Once peered, resources in each reach the other's
private addresses as if they were one network, and Microsoft states the traffic stays on its
private backbone, never on the public internet. Peering works within a region and between regions,
which Microsoft calls **global** peering.

Two rules matter:

- **Address ranges can't overlap.** Two VNets that both use `10.0.0.0/16` can't be peered; that's
  why lesson 11.1 chose `10.10.0.0/16`.
- **Peering isn't transitive.** If A is peered with B, and B with C, A can't reach C through B.

Peering is set up from **both** sides. From the café's dev network to a production one:

```bash
# Cloud Shell
az network vnet peering create --resource-group rg-cafe-net --name dev-to-prod \
  --vnet-name vnet-cafe-dev --remote-vnet vnet-cafe-prod --allow-vnet-access
```

A matching `prod-to-dev` peering from the other VNet completes the connection. (Here both VNets are
in the same group; `--remote-vnet` also accepts another VNet's full resource ID.)

## Hub and spoke

> **Key idea:** a **hub** VNet holds the shared parts; **spokes** hold workloads and peer with the hub.

As VNets multiply, peering each with every other gets out of hand. The common design is
**hub-and-spoke**: one **hub** VNet holds what everyone shares, such as the VPN gateway to the
office or a firewall, and each workload gets a **spoke** VNet peered with the hub. Microsoft's
reference architecture places the gateway and the firewall in the hub.

```flow
h: Hub VNet | VPN gateway, firewall @primary
d: Spoke: cafe-dev @blue
p: Spoke: cafe-prod @blue
o: Shops and office | on-premises @neutral
h -> d: peering
h -> p: peering
o -> h: VPN
```

## VPN Gateway

> **Key idea:** a **VPN gateway** sends **encrypted** traffic between Azure and other networks over the **internet**.

**Azure VPN Gateway** sends encrypted traffic between a VNet and other locations across the public
internet. It's a gateway you create in the VNet, sized and priced by its SKU. Two main
connection types:

- **Site-to-site (S2S).** An IPsec/IKE tunnel between the VPN gateway and a VPN device at a site,
  such as the router in a café shop. Every computer at the shop reaches the VNet through it.
- **Point-to-site (P2S).** A connection from **one** computer, such as the owner's laptop at home,
  using a VPN client with OpenVPN, IKEv2 or SSTP. Microsoft describes it as useful for people
  working remotely.

## ExpressRoute

> **Key idea:** **ExpressRoute** is a **private** connection to Microsoft through a **provider**, not over the internet.

**Azure ExpressRoute** connects an on-premises network to Microsoft's cloud through a
**connectivity provider**. Microsoft explains that, because ExpressRoute connections don't go over
the public internet, they offer more reliability, faster speeds, consistent latencies and higher
security than typical internet connections. Large companies use it for data centers; **Global
Reach** can even link their sites to each other through Microsoft's network.

> **You might think:** "ExpressRoute is a faster VPN."
>
> **Actually:** a VPN still runs **over the internet**, encrypted. ExpressRoute is a separate
> **private** circuit from a provider. They can also be used together, a VPN as a backup.

## Which one for the café

> **Key idea:** pick by **who** connects, and **how much** depends on it.

| Need | Choice |
|---|---|
| Dev VNet to prod VNet | VNet peering |
| Each shop to Azure | Site-to-site VPN |
| The owner's laptop at home | Point-to-site VPN |
| A data center with heavy traffic | ExpressRoute |

The café's three shops have ordinary internet lines and modest traffic: a site-to-site VPN from
each shop's router to a gateway in the hub fits. ExpressRoute would be for a much bigger business.

## Azure DNS in brief

> **Key idea:** **Azure DNS** hosts domain names on Azure's infrastructure, **public** or **private**.

Lesson 7.5 used DNS records to point `orders.cornercafe.example` at the web app. **Azure DNS** can host
such a public domain, so the records are managed with the same tools as everything else. Lesson
11.4 used its other half, **private DNS zones**, which answer only inside linked VNets. Together
they let every name in the café's networks resolve to the right address.

## Common mistakes

- **Overlapping address ranges.** Plan them before you need to peer.
- **Expecting peering to pass traffic through.** A-to-B and B-to-C doesn't give A-to-C.
- **Peering from one side only.** Both VNets need a peering.
- **Thinking a VPN is private like ExpressRoute.** It's encrypted, but it travels the internet.
- **A point-to-site VPN for a whole shop.** Use site-to-site with the shop's router.

## Recap

- VNet peering connects VNets privately over Microsoft's backbone, in one region or across regions.
- Peering needs non-overlapping ranges and isn't transitive; hub-and-spoke shares a hub's gateway.
- VPN Gateway sends encrypted traffic over the internet: site-to-site for a site, point-to-site for
  one computer.
- ExpressRoute is a private connection through a provider, not over the internet.
- Azure DNS hosts public domains; private DNS zones answer inside VNets.

**You now know how to connect the café's networks.** Next, chapter 13 decides who may do what in
Azure.
