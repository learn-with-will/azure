---
slug: traffic-that-doesnt-arrive
title: "Traffic that doesn't arrive"
topic: virtual-networks
kind: troubleshoot
summary: "The web server can't reach the API, though the subnet rule allows it. Find the blocking rule with IP flow verify and effective rules, then fix the usual causes."
goal: "Diagnose blocked traffic in a VNet using IP flow verify and effective security rules, and fix priority, layering and range mistakes in NSG rules."
requires: [network-security-groups, virtual-machines]
api: ["az network watcher test-ip-flow", "az network nic list-effective-nsg", "az vm open-port"]
aliases: [nsg-troubleshooting-and-effective-security-rules]
tags: [networking, nsg, troubleshooting, network-watcher]
related: [network-security-groups, virtual-networks, private-endpoints, virtual-machines]
---
## What you see

> **Key idea:** the request **times out**: no error, no answer, just waiting.

The café puts its API on a VM in `snet-app` and its web front end on a VM in `snet-web`, created
with `az vm create` as in lesson 6.2. From the web VM, a call to the API hangs:

```bash
# On vm-cafe-web (Bash)
curl --max-time 10 http://10.10.2.4:3000/health
```

After ten seconds, curl gives up with a timeout. On the API VM itself, `curl localhost:3000/health`
answers `{"status":"ok"}`, so the API is running. Yet lesson 11.2's rule on `nsg-cafe-app` allows
port 3000 from `10.10.1.0/24`.

A **timeout**, rather than "connection refused", is the typical sign of traffic being dropped on
the way: an NSG denies silently, while a machine with nothing listening refuses at once.

## Why it happens

> **Key idea:** traffic must pass **every** NSG on its path: the **subnet's** and the **network interface's**.

Lesson 11.2 put NSGs on subnets. But `az vm create` also creates an NSG on each VM's **network
interface**, and on Linux its only rule allows SSH. For inbound traffic, Microsoft describes the
order: first the subnet's NSG, then the network interface's. Both must allow it.

```sequence
@steps
actor w: vm-cafe-web | 10.10.1.4 @neutral
actor s: nsg-cafe-app | subnet @blue
actor n: NIC's NSG | from az vm create @amber
w -> s: TCP 3000
= allow-api-from-web (100) matches: allowed.
s -> n: TCP 3000
= Only SSH is allowed here.
note n: DenyAllInBound | priority 65500 @amber
= The packet is dropped; the caller waits.
```

The same symptom has a few other common causes:

- **Rule order.** A deny with a lower number than your allow matches first, and processing stops.
- **The wrong range.** The rule allows `10.10.1.0/24`, but the caller is in another subnet.
- **The wrong port or protocol.** The rule says 3000 but the app listens on 8080, or UDP instead of
  TCP.
- **Not the network at all.** A database's own firewall (lesson 10.2), or an app that listens only
  on `localhost`, gives the same timeout or a refusal.

## How to fix it

> **Key idea:** ask Azure **which rule** decides, instead of guessing.

**Step 1. Test the flow with IP flow verify.** It's part of **Azure Network Watcher**. It checks a
packet against every NSG applied to a VM's network interface and returns **allow** or **deny** with
the rule that decided:

```bash
# cafe-network (Bash)
az network watcher test-ip-flow --resource-group rg-cafe-net --vm vm-cafe-api \
  --direction Inbound --protocol TCP \
  --local 10.10.2.4:3000 --remote 10.10.1.4:60000 --output table
```

`--local` is the VM being tested, `--remote` the other side. Microsoft's documentation shows the
result as a table of `Access` and `RuleName`; in this case the answer is **Deny**, from the default
rule `DenyAllInBound`. That tells you the subnet's allow wasn't the last word. IP flow verify tests
TCP and UDP only, and needs Network Watcher in the VM's region.

**Step 2. See all the rules together.** **Effective security rules** combine the subnet's and the
network interface's NSGs into one list:

```bash
# cafe-network (Bash)
NIC=$(az vm show --resource-group rg-cafe-net --name vm-cafe-api \
  --query "networkProfile.networkInterfaces[0].id" --output tsv)
az network nic list-effective-nsg --ids $NIC
```

The JSON lists each NSG and its rules: the subnet's allows 3000 from the web subnet; the network
interface's allows SSH and nothing for 3000.

**Step 3. Fix it, one of two ways.**

- Allow the port on the network interface's NSG too. `az vm open-port` adds the rule there:

  ```bash
  # cafe-network (Bash)
  az vm open-port --resource-group rg-cafe-net --name vm-cafe-api --port 3000 --priority 100
  ```

  This rule allows any source, but traffic still passes the subnet NSG first, which allows only the
  web subnet.

- Or remove the network interface's NSG, so the subnet's rules are the only ones. One place for
  rules is easier to reason about:

  ```bash
  # cafe-network (Bash)
  az network nic update --ids $NIC --remove networkSecurityGroup
  ```

**Step 4. Test again.** Run IP flow verify, then the `curl` from the web VM.

For the other causes: compare priorities in `az network nsg rule list`, check the caller's address
against the rule's range with `az vm list-ip-addresses`, and check the app's port on the VM.

## Recap

- A timeout usually means a network rule dropped the traffic; a refusal means nothing is listening.
- Inbound traffic passes the subnet's NSG, then the network interface's; both must allow it.
- `az vm create` adds a network interface NSG that only allows SSH or RDP.
- IP flow verify names the rule that allows or denies a packet; effective security rules show all
  rules on a network interface together.
- Fix by allowing the port on both NSGs, or by keeping rules in one place.

**You now know how to find a blocking rule.** Next, lesson 11.4 takes the database and storage off
the internet with private endpoints.
