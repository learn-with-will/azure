---
slug: virtual-machines
title: "Virtual machines"
topic: virtual-machines
kind: task
summary: "Run the café API on a Linux VM: az vm create with an image, a size and SSH keys, cloud-init to install it, a port opened, and SSH to look inside."
goal: "Create a Linux VM with az vm create, set it up on first boot with cloud-init, open a port, connect with SSH, and name what else the command created."
requires: [compute-options, resource-groups, azure-cli]
api: ["az vm create", "az vm open-port", "az vm show"]
aliases: [deploying-vms-with-azure-cli, connecting-via-ssh-and-bastion]
tags: [virtual-machines, azure-cli, ssh, cloud-init, bastion, linux]
related: [vm-sizes-and-disks, vm-costs, network-security-groups, virtual-networks]
---
## Why you need it

> **Key idea:** a VM is **a whole computer** in Azure, and you look after everything on it.

Lesson 6.1 picked a virtual machine as the café API's first home. A **virtual machine (VM)** is a
computer that runs as software on Azure's hardware. You choose its operating system and size, and
from then on it behaves like a server you own: you install software, apply updates and keep the app
running.

This lesson creates one with a single command, installs the API as the VM starts, and connects to
it. On the way you'll see that one command creates far more than one resource.

## What one command creates

> **Key idea:** `az vm create` builds a VM **and the parts it needs** around it.

A VM can't run on its own. When you don't name existing parts, `az vm create` creates them in the
same resource group:

```flow
vm: Virtual machine | vm-cafe-dev @primary
disk: OS disk | a managed disk @blue
nic: Network interface | the VM's network card @blue
vnet: Virtual network | with one subnet @neutral
nsg: Security group | allows SSH @amber
pip: Public IP address | Standard SKU @green
vm -> disk
vm -> nic
nic -> vnet
nic -> nsg
nic -> pip
```

- The **OS disk** holds the operating system (lesson 6.3).
- The **network interface** connects the VM to a **virtual network** (lesson 11.1).
- A **network security group** filters traffic. On Linux, the CLI's default rule lets SSH in
  (lesson 11.2).
- A **public IP address** lets the internet reach the VM. Its SKU defaults to Standard.

That's six resources, each with its own cost or rules. It's the reason lesson 5.1 warned about
leftovers, and the reason this lesson keeps everything in one resource group.

## SSH keys and the admin user

> **Key idea:** Linux VMs sign you in with an **SSH key pair**, not a password.

**SSH** (Secure Shell) gives you a terminal on a remote computer over an encrypted connection. A
**key pair** is two files: a private key that stays on your computer, and a public key that the VM
stores. With `--generate-ssh-keys`, the CLI uses the key in your `~/.ssh` folder, or creates one
there if it's missing. `--ssh-key-type` chooses `RSA`, the default, or `Ed25519`.

`--admin-username` names the user on the VM. Leave it out and the CLI uses your own login name, or
`azureuser` if that name is reserved. This lesson sets `azureuser` so the steps match.

> **You might think:** "I'll add a password so I can always get in."
>
> **Actually:** a password that the internet can try is exactly what attackers guess. Keep keys for
> Linux, and use Azure Bastion (below) when you don't want SSH open to the internet at all.

## Setup on first boot

> **Key idea:** **cloud-init** reads a file you pass with `--custom-data` and sets up the VM on first boot.

The Ubuntu images in Azure, like many Linux images from Microsoft's partners, include **cloud-init**,
a tool that runs when a VM starts for the first time. You describe the setup in a YAML file starting with `#cloud-config`, and the CLI passes it with
`--custom-data`. This file installs Ubuntu's own Node.js package, writes a small version of the
café API, and starts it as a service that restarts if it stops:

```yaml
#cloud-config
# cafe-vm/cloud-init.yaml
package_update: true
packages:
  - nodejs
write_files:
  - path: /opt/cafe-api/server.js
    content: |
      const http = require("node:http");
      const menu = [{ id: "latte", name: "Latte", price: 3.5 }, { id: "tea", name: "Tea", price: 2.2 }];
      http.createServer((req, res) => {
        const ok = req.method === "GET" && req.url === "/menu";
        res.writeHead(ok ? 200 : 404, { "content-type": "application/json" });
        res.end(ok ? JSON.stringify({ shop: "Corner Café", items: menu }) : "{}");
      }).listen(process.env.PORT || 80);
  - path: /etc/systemd/system/cafe-api.service
    content: |
      [Service]
      ExecStart=/usr/bin/node /opt/cafe-api/server.js
      Restart=always
      [Install]
      WantedBy=multi-user.target
runcmd:
  - systemctl daemon-reload
  - systemctl enable --now cafe-api
```

Microsoft's tutorial notes that cloud-init keeps working after the CLI returns: the VM exists, but
packages may still be installing. Give it a few minutes.

## Try it

You need the Azure CLI signed in to the café's development subscription. Run this in Bash, in a
folder `cafe-vm` that holds `cloud-init.yaml` from above. It creates a paid resource, so step 6
cleans up.

**Step 1. The group and the VM.** `Standard_B2ats_v2` is a small size that the free account
includes for a number of hours each month; lesson 6.3 explains the name.
`--query` keeps only the public IP address from the output and stores it in `ip`:

```bash
# cafe-vm (Bash)
az group create --name rg-cafe-dev --location westeurope --tags environment=dev workload=cafe
ip=$(az vm create --resource-group rg-cafe-dev --name vm-cafe-dev \
  --image Ubuntu2404 --size Standard_B2ats_v2 \
  --admin-username azureuser --generate-ssh-keys \
  --custom-data cloud-init.yaml \
  --tags environment=dev workload=cafe \
  --query publicIpAddress --output tsv)
echo "$ip"
```

Without `--query`, the command prints a JSON summary with fields such as `powerState`,
`publicIpAddress` and `privateIpAddress`.

**Step 2. Open port 80.** The security group only allows SSH so far:

```bash
# cafe-vm (Bash)
az vm open-port --resource-group rg-cafe-dev --name vm-cafe-dev --port 80
```

**Step 3. Call the API.** After a few minutes:

```bash
# cafe-vm (Bash)
curl "http://$ip/menu"
```

It prints the menu as one line of JSON:

```text
{"shop":"Corner Café","items":[{"id":"latte","name":"Latte","price":3.5},{"id":"tea","name":"Tea","price":2.2}]}
```

**Step 4. Look inside.** Connect with SSH, check that cloud-init finished, and look at the service:

```bash
# cafe-vm (Bash): the last three commands run on the VM
ssh azureuser@"$ip"
cloud-init status --wait
systemctl status cafe-api
exit
```

If something's missing, Microsoft's tutorial points to the log at `/var/log/cloud-init.log`; search it
for the module name, such as `runcmd`.

**Step 5. List what was created.**

```bash
# cafe-vm (Bash)
az resource list --resource-group rg-cafe-dev --query "[].{name:name, type:type}" --output table
```

You'll see the VM, its disk, network interface, virtual network, security group and public IP.

**Step 6. Stop paying.** Lesson 6.4 uses this VM. If you go on now, keep it. Otherwise, delete the
group: `az group delete --name rg-cafe-dev --yes --no-wait`.

In PowerShell, set the variable with `$ip = az vm create ...` and use a backtick, not `\`, at line ends.

## Outbound access and Bastion

> **Key idea:** new networks are **private by default**; a VM needs an **explicit** way out.

Microsoft has changed how new networks reach the internet. For API versions released after 31 March
2026, subnets in **new** virtual networks are **private** by default: VMs there can't reach the
internet unless you give them an explicit way out. Existing networks keep working as before.

This VM has its own **public IP address**, which Microsoft counts as an explicit way out. That's why
cloud-init could download Node.js. A VM without one needs a **NAT gateway** (lesson 11.1) to install
packages.

**Azure Bastion** solves the opposite problem: reaching a VM that has **no** public IP. It's a
managed service that connects you over TLS on port 443, from the Azure portal or your own SSH client.
Its **Developer** SKU uses shared infrastructure and suits development and testing; the Basic,
Standard and Premium SKUs add features.

## Common mistakes

- **Opening every port.** `az vm open-port --port '*'` exists; it lets the whole internet in. Open
  only what the app needs.
- **Testing too early.** cloud-init is still installing when the CLI returns. Use
  `cloud-init status --wait` instead of guessing.
- **Deleting only the VM.** Its disk, IP address and network stay behind. Delete the resource group.
- **Losing the private key.** Without it you can't sign in with SSH. Back up `~/.ssh`.

## Recap

- `az vm create` creates the VM plus an OS disk, network interface, virtual network, security group
  and public IP.
- Linux VMs use SSH key pairs; `--generate-ssh-keys` reuses or creates one.
- cloud-init sets up the VM on first boot from the file passed with `--custom-data`.
- `az vm open-port` adds an inbound rule; only SSH is open at first.
- New virtual networks have private subnets; a public IP or NAT gateway gives explicit outbound
  access. Bastion connects you without a public IP.

**You now know how to run the café's API on a VM.** Next, lesson 6.3 explains what `Standard_B2ats_v2`
means and where the VM keeps its data.
