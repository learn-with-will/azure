---
slug: network-security-groups
title: "Network security groups"
topic: virtual-networks
kind: task
summary: "Decide what traffic may enter each subnet: rules with priority, source, port and allow or deny, default rules, service tags, and the café's three-tier setup."
goal: "Read and write network security group rules, explain the default rules and service tags, and allow only the traffic each café subnet needs."
requires: [virtual-networks]
api: ["az network nsg create", "az network nsg rule create", "--nsg"]
aliases: [network-security-groups-and-security-rules]
tags: [networking, nsg, security-rules, service-tags, asg]
related: [virtual-networks, traffic-that-doesnt-arrive, private-endpoints, zero-trust]
---
## Why you need it

> **Key idea:** a **network security group** is a list of rules that **allows or denies** traffic.

Lesson 11.1 gave the café three subnets. Right now, the web servers can talk to the database
directly, and so could anything else in the network. The café wants three simple rules: the
internet reaches the **web** subnet only; the web subnet reaches the **API**; only the API reaches
the **database**.

A **network security group (NSG)** filters network traffic to and from Azure resources in a VNet.
You attach it to a **subnet**, to a VM's **network interface**, or to both.

## What a rule says

> **Key idea:** a rule matches **who**, **where** and **which port**, then **allows** or **denies**.

Each rule has:

- a **priority**, from 100 to 4096; **lower numbers win**;
- a **source** and **destination**: addresses, ranges or service tags;
- **ports** and a **protocol**: TCP, UDP, ICMP or any;
- a **direction**: inbound or outbound;
- an **action**: allow or deny.

Azure checks rules in priority order, and once traffic matches a rule, **processing stops**. A deny
at 200 beats an allow at 300 for the same traffic.

NSGs are **stateful**: if an inbound rule allows a request in, the reply goes out without needing
an outbound rule, and the other way round.

## The default rules

> **Key idea:** every NSG starts with rules that allow **inside the network**, and deny **inbound from the internet**.

Azure adds these to every NSG. You can't remove them, but rules with lower numbers override them:

| Priority | Inbound default |
|---|---|
| 65000 | Allow from the VNet |
| 65001 | Allow Azure's load balancer |
| 65500 | Deny everything else |

| Priority | Outbound default |
|---|---|
| 65000 | Allow to the VNet |
| 65001 | Allow to the internet |
| 65500 | Deny everything else |

Their names say what they do, such as `AllowVNetInBound`, `AllowInternetOutBound` and
`DenyAllInbound`.

> **You might think:** "With an NSG on the database subnet, nothing reaches the database unless I allow it."
>
> **Actually:** `AllowVNetInBound` lets **everything inside the VNet** in. To keep the web tier away
> from the database, add your own deny for `VirtualNetwork` with a lower number.

## Service tags

> **Key idea:** a **service tag** names a **group of addresses** that Azure keeps up to date.

Instead of writing IP ranges, rules can use tags:

- `Internet`: addresses outside the VNet, reachable on the public internet.
- `VirtualNetwork`: the VNet's ranges, plus connected networks.
- `AzureLoadBalancer`: Azure's infrastructure load balancer.
- Service tags such as `Storage` or `Sql` for Azure services, optionally per region.

Microsoft maintains the addresses behind each tag, so your rules don't go stale.

## Try it

You need the network from lesson 11.1 (`RG=rg-cafe-net`).

**Step 1. One NSG per subnet.**

```bash
# cafe-network (Bash)
RG=rg-cafe-net
for n in web app data; do
  az network nsg create --resource-group $RG --name nsg-cafe-$n
done
```

**Step 2. Web: allow HTTPS from the internet.** `--destination-port-ranges` defaults to `80`, so
always give it:

```bash
# cafe-network (Bash)
az network nsg rule create --resource-group $RG --nsg-name nsg-cafe-web \
  --name allow-https-internet --priority 100 --direction Inbound --access Allow \
  --protocol Tcp --source-address-prefixes Internet --destination-port-ranges 443
```

**Step 3. App: allow the API port from the web subnet only.**

```bash
# cafe-network (Bash)
az network nsg rule create --resource-group $RG --nsg-name nsg-cafe-app \
  --name allow-api-from-web --priority 100 --access Allow --protocol Tcp \
  --source-address-prefixes 10.10.1.0/24 --destination-port-ranges 3000
```

**Step 4. Data: PostgreSQL from the app subnet, nothing else from the VNet.**

```bash
# cafe-network (Bash)
az network nsg rule create --resource-group $RG --nsg-name nsg-cafe-data \
  --name allow-pg-from-app --priority 100 --access Allow --protocol Tcp \
  --source-address-prefixes 10.10.2.0/24 --destination-port-ranges 5432
az network nsg rule create --resource-group $RG --nsg-name nsg-cafe-data \
  --name deny-vnet --priority 4000 --access Deny --protocol '*' \
  --source-address-prefixes VirtualNetwork --destination-port-ranges '*'
```

The deny at 4000 runs before `AllowVNetInBound` at 65000; the allow at 100 runs before both.

**Step 5. Attach them to the subnets.**

```bash
# cafe-network (Bash)
for n in web app data; do
  az network vnet subnet update --resource-group $RG --vnet-name vnet-cafe-dev \
    --name snet-$n --nsg nsg-cafe-$n
done
```

**Step 6. Read the result.**

```bash
# cafe-network (Bash)
az network nsg rule list --resource-group $RG --nsg-name nsg-cafe-data \
  --query "[].{name:name, priority:priority, access:access}" --output table
```

It lists only your two rules; add `--include-default` to see the six defaults too.

```flow
i: Internet @neutral
w: snet-web | 443 allowed @blue
a: snet-app | 3000 from web @blue
d: snet-data | 5432 from app @amber
i -> w: HTTPS
w -> a: API calls
a -> d: PostgreSQL
```

## Application security groups in brief

> **Key idea:** an **application security group** lets rules name **roles**, not addresses.

An **application security group (ASG)** is a label you put on VMs' network interfaces, such as
`asg-api`. A rule can then say "allow from `asg-api`" instead of a subnet range, and new API VMs get
the right access just by joining the group. All members must be in the same VNet.

## Common mistakes

- **Forgetting `AllowVNetInBound`.** Everything inside the VNet is allowed until you deny it.
- **Leaving out `--destination-port-ranges`.** The CLI defaults to port 80.
- **A deny with a higher number than the allow it should block.** Lower numbers win.
- **Opening port 22 or 3389 to `Internet`.** Use Azure Bastion instead (lesson 6.2).
- **Adding outbound rules for replies.** NSGs are stateful; replies are allowed automatically.

## Recap

- An NSG filters traffic to and from a subnet or network interface with prioritized rules.
- Lower priority numbers win, and the first matching rule ends the check.
- Default rules allow traffic inside the VNet and outbound to the internet, and deny other inbound
  traffic.
- Service tags such as `Internet` and `VirtualNetwork` stand for address groups Azure maintains.
- Application security groups let rules refer to roles instead of addresses.

**You now know how to control traffic between the café's subnets.** Next, lesson 11.3 finds out why
traffic you expected doesn't arrive.
