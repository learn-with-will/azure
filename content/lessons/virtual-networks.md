---
slug: virtual-networks
title: "Virtual networks"
topic: virtual-networks
kind: task
summary: "A private network for the café in Azure: address ranges in plain words, subnets and the five addresses Azure keeps, and a NAT gateway for the way out."
goal: "Read CIDR ranges, plan a VNet with web, app and data subnets, create it with the Azure CLI, and give a private subnet outbound access with a NAT gateway."
requires: [virtual-machines, regions, azure-cli]
api: ["az network vnet create", "az network vnet subnet create", "az network nat gateway create"]
aliases: [virtual-networks-and-subnet-design, creating-vnets-and-subnets-with-azure-cli]
tags: [networking, virtual-network, subnets, cidr, nat-gateway]
related: [network-security-groups, private-endpoints, virtual-machines, traffic-that-doesnt-arrive]
---
## Why you need it

> **Key idea:** a **virtual network** is the café's own private network inside Azure.

So far, every café service has had a public address: the web app, the storage account, the
database behind its firewall. That works, but the database doesn't need to be on the internet at
all. Only the API should talk to it.

An **Azure Virtual Network (VNet)** is a private network in one region. Resources in it, such as
VMs, get **private** IP addresses and can talk to each other securely. You decide what can reach
it from the internet, and what it can reach. This chapter builds the café's network, then adds
security rules (lesson 11.2) and moves the database into it (lesson 11.4).

## Address ranges in plain words

> **Key idea:** `10.10.0.0/16` means "the addresses that start with **the first 16 bits** of 10.10.0.0".

Networks describe their addresses in **CIDR** notation: an address, a slash and a number. The
number says how many of the 32 bits of an IPv4 address are fixed. The rest are free, and every
combination of them is an address in the range.

| Range | Addresses |
|---|---|
| 10.10.0.0/16 | 65,536: 10.10.0.0 to 10.10.255.255 |
| 10.10.1.0/24 | 256: 10.10.1.0 to 10.10.1.255 |
| 10.10.2.0/24 | 256: 10.10.2.0 to 10.10.2.255 |

So a **bigger** number after the slash means a **smaller** range: /16 leaves 16 free bits, /24
leaves 8. Python's `ipaddress` module produced these counts and limits; you can check any range
the same way:

```bash
# Cloud Shell
python3 -c "import ipaddress; n=ipaddress.ip_network('10.10.1.0/24'); print(n.num_addresses, n[0], n[-1])"
```

For a VNet, Microsoft recommends the private ranges from RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`
and `192.168.0.0/16`. Pick a range that won't **overlap** other networks you might connect later,
such as the office network; overlapping VNets can't be peered.

## Subnets

> **Key idea:** a **subnet** is a slice of the VNet's range; you group resources by **job**.

A VNet's range is divided into **subnets**. Subnet ranges can't overlap, and each must sit inside
the VNet's range. Grouping by job lets you apply different rules to each, as lesson 11.2 does.

In every subnet, Azure keeps **five addresses** for itself. For `10.10.1.0/24` they are:

- `10.10.1.0`: the network address.
- `10.10.1.1`: the default gateway.
- `10.10.1.2` and `10.10.1.3`: Azure DNS.
- `10.10.1.255`: the broadcast address.

So a /24 gives you 251 usable addresses. The smallest subnet Azure supports is /29: eight addresses,
three usable.

The café's plan:

```flow
v: vnet-cafe-dev | 10.10.0.0/16 @primary
w: snet-web | 10.10.1.0/24, front end @blue
a: snet-app | 10.10.2.0/24, API @blue
d: snet-data | 10.10.3.0/24, database, storage @amber
v -> w
v -> a
v -> d
```

## The way out

> **Key idea:** new subnets are **private**; give them an **explicit** way to the internet when they need one.

Lesson 6.2 explained that, for API versions released after 31 March 2026, subnets in new VNets are
**private** by default: resources in them get no automatic internet access. That's safer, but the
API's VMs still need to download packages.

A **NAT gateway** gives a whole subnet outbound access through public IP addresses you own, and
Microsoft notes it doesn't permit unsolicited inbound connections from the internet. The Standard
SKU operates from a single availability zone; **StandardV2** is zone-redundant and needs StandardV2
public IPs.

## Try it

You need the Azure CLI signed in. Nothing here runs a VM, so only the NAT gateway and its public IP
cost money while they exist.

**Step 1. The VNet and its first subnet.**

```bash
# cafe-network (Bash)
RG=rg-cafe-net
az group create --name $RG --location westeurope --tags environment=dev workload=cafe
az network vnet create --resource-group $RG --name vnet-cafe-dev \
  --address-prefixes 10.10.0.0/16 \
  --subnet-name snet-web --subnet-prefixes 10.10.1.0/24
```

Without `--address-prefixes`, the CLI uses `10.0.0.0/16`, which is exactly what everyone else picks,
so overlaps are likely later.

**Step 2. The other two subnets, explicitly private.**

```bash
# cafe-network (Bash)
az network vnet subnet create --resource-group $RG --vnet-name vnet-cafe-dev \
  --name snet-app --address-prefixes 10.10.2.0/24 --default-outbound false
az network vnet subnet create --resource-group $RG --vnet-name vnet-cafe-dev \
  --name snet-data --address-prefixes 10.10.3.0/24 --default-outbound false
```

`--default-outbound false` makes a subnet private whatever API version the CLI uses. The same flag
works on `az network vnet subnet update`, if you want to be sure about `snet-web` too.

**Step 3. A NAT gateway for the API subnet.**

```bash
# cafe-network (Bash)
az network public-ip create --resource-group $RG --name pip-nat-cafe --sku Standard
az network nat gateway create --resource-group $RG --name ng-cafe \
  --public-ip-addresses pip-nat-cafe
az network vnet subnet update --resource-group $RG --vnet-name vnet-cafe-dev \
  --name snet-app --nat-gateway ng-cafe
```

Anything in `snet-app` now reaches the internet through `pip-nat-cafe`. `snet-data` has no way out
at all, which suits a database.

**Step 4. Check the plan.**

```bash
# cafe-network (Bash)
az network vnet subnet list --resource-group $RG --vnet-name vnet-cafe-dev \
  --query "[].{name:name, prefix:addressPrefix}" --output table
```

You should see the three subnets and their ranges. Keep the group for lessons 11.2 to 11.4.

## Common mistakes

- **Accepting `10.0.0.0/16` everywhere.** Overlapping networks can't be peered or connected later.
- **Forgetting the five reserved addresses.** A /29 has only three usable addresses.
- **Subnets that are too small.** Microsoft allows resizing a subnet only while nothing is deployed
  in it; leave room.
- **Expecting a new private subnet to reach the internet.** Add a NAT gateway or other explicit way
  out.

## Recap

- A VNet is a private network in one region; its resources get private IP addresses.
- CIDR: the number after the slash is the fixed bits; /16 is 65,536 addresses, /24 is 256.
- Subnets divide the range by job; Azure keeps five addresses in each.
- Subnets in new VNets are private by default; a NAT gateway gives a subnet outbound access only.
- `az network vnet create`, `vnet subnet create` and `nat gateway create` build it all.

**You now know how to lay out a network in Azure.** Next, lesson 11.2 decides what traffic may
enter each subnet.
