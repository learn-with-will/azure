---
slug: bicep-deployments
title: "Bicep deployments"
topic: infrastructure-as-code
kind: task
summary: "Deploy the café's Bicep file with a .bicepparam file per environment, preview changes with what-if, redeploy safely, and know incremental from complete mode."
goal: "Deploy a Bicep file with az deployment group create and a .bicepparam file, preview changes with what-if, read outputs, and explain deployment modes and stacks."
requires: [bicep-files, resource-groups]
api: ["az deployment group create", "az deployment group what-if", ".bicepparam"]
aliases: [deploying-bicep-with-azure-cli, what-if-operation-and-idempotency]
tags: [iac, bicep, deployments, what-if]
related: [bicep-files, bicep-modules, infrastructure-as-code, deployment-workflows]
---
## Why you need it

> **Key idea:** a deployment sends the **whole file** to Resource Manager, which makes Azure **match** it.

Lesson 18.2 wrote `main.bicep`. Now it has to reach Azure, once for development and once for
production, with different values. And before each change, the café wants to see what will
happen, not find out afterwards.

## Parameter files

> **Key idea:** one **`.bicepparam`** file per environment keeps the values next to the code.

A **Bicep parameters file** links to a Bicep file with `using` and sets its parameters. Microsoft
suggests one per environment, named like `main.dev.bicepparam` and `main.prod.bicepparam`:

```bicep
// cafe-infra/main.dev.bicepparam
using 'main.bicep'

param environment = 'dev'
```

```bicep
// cafe-infra/main.prod.bicepparam
using 'main.bicep'

param environment = 'prod'
param planSku = 'B1'
```

Development keeps the Free plan, the default; production sets a Basic plan. Both files compile
with `az bicep build-params`, which checks names and types against `main.bicep`.

## Try it

You need the `cafe-infra` folder from lesson 18.2 and permission to deploy to `rg-cafe-dev`.

**Step 1. The resource group.** A deployment goes **into** a resource group, so it must exist:

```bash
# cafe-infra (Bash)
az group create --name rg-cafe-dev --location westeurope \
  --tags environment=dev workload=cafe
```

**Step 2. Preview with what-if.** Because `main.dev.bicepparam` names its Bicep file, you don't pass
`--template-file`; Microsoft notes that passing both gives an error:

```bash
# cafe-infra (Bash)
az deployment group what-if --resource-group rg-cafe-dev \
  --parameters main.dev.bicepparam
```

**What-if** asks Resource Manager to predict the changes without making any. Each resource is
marked with a symbol: `+` create, `~` modify, `-` delete, with property-level detail for
modifications. The first time, all three resources show as **create**.

**Step 3. Deploy.** `--confirm-with-what-if` (`-c`) shows the same preview and asks before going ahead:

```bash
# cafe-infra (Bash)
az deployment group create --resource-group rg-cafe-dev --name cafe-infra \
  --parameters main.dev.bicepparam --confirm-with-what-if
```

`--name` sets the deployment's name in the group's **deployment history**; without it, the name is
the file's name, `main`.

**Step 4. Read the outputs.**

```bash
# cafe-infra (Bash)
az deployment group show --resource-group rg-cafe-dev --name cafe-infra \
  --query properties.outputs.apiHostName.value --output tsv
```

**Step 5. Run it again.** Repeat step 3. This time what-if lists the resources as **no change**, and
the deployment leaves them as they are. That's idempotence (lesson 18.1).

**Step 6. Make a change.** In the portal, turn off **HTTPS only** on the web app. Run what-if again:
it shows `~` modify for the web app, with `httpsOnly` going back to `true`. Deploy, and the file wins.
Microsoft warns that what-if can also list properties that won't really change, such as defaults
set during deployment; it calls this **noise**.

## Deployment modes

> **Key idea:** the default **incremental** mode adds and updates; it never deletes what's **not** in the file.

| Mode | Resources not in the file |
|---|---|
| Incremental (default) | Left alone |
| Complete | Deleted |

**Incremental** is the default and Microsoft's recommendation. **Complete** mode deletes resources
in the group that aren't in the file; Microsoft no longer recommends it and is gradually deprecating
it. To have removed resources deleted, it points to **deployment stacks** (`az stack group create`),
which manage a set of resources as one unit and can delete or detach what's left out.

> **You might think:** "Incremental mode only changes the properties I wrote in the file."
>
> **Actually:** for each resource in the file, **all** properties are reapplied. Microsoft warns that
> properties you leave out are reset to their defaults, so describe each resource completely.

## Common mistakes

- **Deploying without what-if.** Preview every change, especially in production.
- **Passing `--template-file` with a `.bicepparam`.** The `using` line already names the file.
- **Expecting deleted lines to delete resources.** Incremental mode leaves them; use a stack.
- **Partial resource definitions.** Missing properties go back to defaults.
- **The same deployment name in parallel.** Only the last deployment with that name completes.

## Recap

- A `.bicepparam` file per environment sets parameters and names its Bicep file with `using`.
- `az deployment group create --parameters main.dev.bicepparam` deploys into a resource group.
- What-if predicts creates, modifications and deletions without changing anything; `-c` asks first.
- Running the same deployment again changes nothing, and undoes drift made in the portal.
- Incremental mode is the default; to delete removed resources, use deployment stacks.

**You now know how to deploy the café's infrastructure safely.** Next, lesson 18.4 splits the file
into modules.
