---
slug: private-endpoints
title: "Private endpoints"
topic: virtual-networks
kind: task
summary: "Take the café's database off the internet: a private endpoint gives it an address in the VNet, a private DNS zone makes its name point there."
goal: "Explain Private Link, create a private endpoint for the PostgreSQL server with its private DNS zone, turn off public access, and compare service endpoints."
requires: [network-security-groups, azure-database-for-postgresql, storage-access]
api: ["az network private-endpoint create", "az network private-dns zone create", "dns-zone-group create"]
aliases: [private-endpoints-and-private-link]
tags: [networking, private-endpoint, private-link, private-dns, service-endpoints]
related: [virtual-networks, network-security-groups, azure-database-for-postgresql, storage-access]
---
## Why you need it

> **Key idea:** if only the API needs the database, the database shouldn't be **on the internet** at all.

In lesson 10.2, the café's PostgreSQL server got a public address, guarded by firewall rules. That
works, but the server is still reachable from the internet, and every new client means another
rule. The café's network from this chapter offers something better: give the database an address
**inside** the VNet, and close the public one.

## Private Link and private endpoints

> **Key idea:** a **private endpoint** is a network interface in **your** subnet that leads to **one** Azure resource.

**Azure Private Link** lets you reach Azure services over a private connection. You use it by
creating a **private endpoint**: a network interface in one of your subnets, with a private IP
address from that subnet, connected to one specific resource, such as the café's PostgreSQL server
or one storage account.

- Traffic from the VNet to that resource uses the private address.
- The private address stays the same for the life of the endpoint.
- Each kind of resource has **sub-resources**, called group IDs: `postgresqlServer` for a PostgreSQL
  flexible server, `blob`, `file`, `queue` and others for a storage account.

> **You might think:** "Once I add a private endpoint, the public address is gone."
>
> **Actually:** Microsoft notes that private endpoints don't necessarily restrict public access.
> Turning that off is a separate step, and the most important one.

## The DNS part

> **Key idea:** the app keeps using the **same name**; **private DNS** makes that name resolve to the **private** address.

The API connects to the server by name, and it should keep doing so. With Private Link, that name
is answered through a **private DNS zone** that holds the private address:

```text
# The server's name, as the API uses it
psql-cafe-1234.postgres.database.azure.com
# The private DNS zone that answers for it inside the VNet
privatelink.postgres.database.azure.com
```

Linked to the VNet, the zone answers lookups from inside the VNet with the private IP. From outside,
the name still resolves to the public address, which is closed.

```sequence
@steps
actor a: API VM | snet-app @neutral
actor d: Private DNS | privatelink zone @blue
actor p: Private endpoint | 10.10.3.4 in snet-data @primary
a -> d: look up the server name
d --> a: 10.10.3.4
= Inside the VNet, the name resolves to the private address.
a -> p: TCP 5432
= Then through the endpoint to the server.
```

The address `10.10.3.4` is an example; Azure assigns one from the subnet.

## Try it

You need the PostgreSQL server from lesson 10.2 (in `rg-cafe-dev`, name in `$PG`) and the network
from lessons 11.1 and 11.2 (in `rg-cafe-net`). Microsoft supports private endpoints only on servers
created with **public access**, which yours was.

**Step 1. IDs of the two things to connect.**

```bash
# cafe-network (Bash)
NET=rg-cafe-net
PGID=$(az postgres flexible-server show --resource-group rg-cafe-dev --name $PG \
  --query id --output tsv)
```

**Step 2. The private endpoint, in the data subnet.**

```bash
# cafe-network (Bash)
az network private-endpoint create --resource-group $NET --name pe-cafe-pg \
  --vnet-name vnet-cafe-dev --subnet snet-data \
  --private-connection-resource-id $PGID --group-id postgresqlServer \
  --connection-name pg-connection
```

**Step 3. The private DNS zone, linked to the VNet, and filled automatically.**

```bash
# cafe-network (Bash)
ZONE=privatelink.postgres.database.azure.com
az network private-dns zone create --resource-group $NET --name $ZONE
az network private-dns link vnet create --resource-group $NET --zone-name $ZONE \
  --name link-cafe --virtual-network vnet-cafe-dev --registration-enabled false
az network private-endpoint dns-zone-group create --resource-group $NET \
  --endpoint-name pe-cafe-pg --name pg-zone-group \
  --private-dns-zone $ZONE --zone-name postgres
```

The **zone group** keeps the zone's record in step with the endpoint, so you never type the IP
address yourself.

**Step 4. Close the public door.**

```bash
# cafe-network (Bash)
az postgres flexible-server update --resource-group rg-cafe-dev --name $PG \
  --public-access Disabled
```

From now on, `psql` from your own computer fails, and that's the point. Inside the VNet, the API
reaches the server by its usual name.

**Step 5. Let the subnet's NSG apply to the endpoint.** Microsoft notes that network policies are
disabled by default for private endpoints, which means NSG rules **don't** filter traffic to them.
Turn them on, so lesson 11.2's rules on `nsg-cafe-data` count:

```bash
# cafe-network (Bash)
az network vnet subnet update --resource-group $NET --vnet-name vnet-cafe-dev \
  --name snet-data --private-endpoint-network-policies NetworkSecurityGroupEnabled
```

**Step 6. Check.** From a VM in `snet-app`, `nslookup $PG.postgres.database.azure.com` should
return an address in `10.10.3.0/24`.

The same steps work for storage: group ID `blob`, zone `privatelink.blob.core.windows.net`, then
`az storage account update --public-network-access Disabled`.

## Service endpoints, compared

> **Key idea:** a **service endpoint** keeps the service **public** but lets it **recognise** your subnet.

Before Private Link, Azure offered **virtual network service endpoints**, and they still exist. A
service endpoint, turned on for a subnet, sends traffic to a service such as Storage with the
subnet's identity, so the service's firewall can allow "this subnet" instead of IP addresses.

| Service endpoint | Private endpoint |
|---|---|
| Service keeps its public address | Resource gets a private address |
| Covers a whole service type | Connects to one resource |
| DNS unchanged | Private DNS zone needed |
| No extra charge | A resource you pay for |

Microsoft states there's no extra charge for service endpoints, but they can't be used for traffic
from on-premises networks. Private endpoints can, over VPN or ExpressRoute, and from peered networks.
The café uses private endpoints for its database and storage.

## Common mistakes

- **Forgetting to disable public access.** The endpoint adds a private door; it doesn't close the
  public one.
- **Skipping the DNS zone.** Without it, the name still resolves to the public address.
- **Using a zone name other than `privatelink.…`.** Microsoft's automatic setup expects it.
- **Assuming NSGs protect the endpoint.** They don't until the subnet's private endpoint network
  policies are enabled.
- **Changing the connection string to an IP address.** Keep the name; DNS does the work.

## Recap

- A private endpoint is a network interface in your subnet connected to one Azure resource through
  Private Link.
- A private DNS zone, named `privatelink.` plus the service's domain, makes the usual name resolve
  to the private address inside the VNet.
- Disable public access separately, with `--public-access Disabled` or `--public-network-access
  Disabled`.
- Service endpoints keep the service public but let it allow your subnet; private endpoints give one
  resource a private address.

**You now know how to keep the café's data off the internet.** Next, chapter 12 spreads traffic
across several servers with load balancing.
