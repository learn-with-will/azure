---
slug: azure-cli
title: "The Azure CLI"
topic: azure
kind: task
summary: "Install or open the Azure CLI, sign in and pick a subscription, read the shape of an az command, and shape its output with --output and --query."
goal: "Sign in with az login, choose the active subscription, find commands with --help or az find, and shape results with --output and --query."
requires: [azure-portal-and-cloud-shell]
api: ["az login", "az account set", "az find"]
aliases: [azure-cli-authentication-and-commands]
tags: [azure-cli, az-login, jmespath, output, bash, powershell]
related: [azure-portal-and-cloud-shell, resource-groups, azure-resource-manager]
---
## Why you need it

> **Key idea:** almost every step in this course is an **`az` command**.

In lesson 2.3 you ran `az account show` in Cloud Shell. That was the **Azure CLI**: Microsoft's
cross-platform command-line tool for managing Azure. This course uses it for nearly everything,
because a command can be copied, repeated and checked, and a click can't.

This lesson covers where to run it, signing in, how commands are built, finding the one you need,
and getting just the answer you want out of its output.

## Where to run it

> **Key idea:** use **Cloud Shell** to start; install it locally when you want your own editor.

**Cloud Shell** has the latest Azure CLI installed and already signed in. Nothing to set up.

**On your own computer**, install it with your system's package manager:

```bash
# Windows (PowerShell or Command Prompt)
winget install --exact --id Microsoft.AzureCLI
# macOS (Homebrew)
brew update && brew install azure-cli
```

For Linux, follow Microsoft's install page for your distribution. Then check the version:

```bash
# any terminal
az version --query '"azure-cli"' --output tsv
```

```text
2.94.0
```

That is the version this course was checked with; a newer one is fine. Run `az upgrade` later to
update.

## Signing in

> **Key idea:** `az login` opens a **browser** sign-in, then asks which **subscription** to use.

On your own computer, run:

```bash
# local terminal
az login
```

The CLI opens your browser for the sign-in, including the MFA step from lesson 2.3. On Windows it
uses the system's sign-in window instead. If no browser can open, for example over a remote
connection, use `az login --use-device-code`: it prints a code to enter at a Microsoft web page.

If you can reach more than one subscription, `az login` then lists them and asks you to pick one by
number. Commands run against that **active subscription** until you change it:

```bash
# local terminal or Cloud Shell
az account list --output table
az account set --subscription "<subscription name or ID>"
az account show --output table
```

Before you sign in, `az account list` prints a warning to run `az login`, and an empty list (`[]`).

## The shape of a command

> **Key idea:** every command reads as **group, command, parameters**.

```bash
# the shape of an az command
az group create --name rg-cafe-dev --location westeurope
```

- The **group** (`group`) names an area of Azure: `group` (resource groups), `vm`, `webapp`, `storage`.
  Groups can have subgroups, such as `az storage account`.
- The **command** (`create`) is the action: `create`, `list`, `show`, `update`, `delete`.
- **Parameters** (`--name rg-cafe-dev`, `--location westeurope`) start with `--`. Many have a short form: `-n` for `--name`, `-g` for
  `--resource-group`, `-l` for `--location`.

Don't run that `create` yet; lesson 4.2 does it properly.

## Finding commands

> **Key idea:** **`--help`** works on every group and command.

Add `--help` (or `-h`) anywhere to see what comes next:

```bash
# any terminal
az group --help
```

```text
Group
    az group : Manage resource groups and template deployments.

Subgroups:
    lock   : Manage Azure resource group locks.

Commands:
    create : Create a new resource group.
    delete : Delete a resource group.
    exists : Check if a resource group exists.
    export : Captures a resource group as a template.
```

That is the start of the real output. On a single command, such as `az group create --help`, it
lists every parameter and ends with examples.

When you don't know the group, `az find` searches by topic, for example `az find "storage account"`.
It is an AI helper based on Microsoft Learn and on how people use the CLI, so treat its suggestions
as hints and confirm them with `--help`.

## Shaping the output

> **Key idea:** `--output` changes the **format**; `--query` picks **which** values.

Commands return **JSON** by default. The `--output` parameter (short: `-o`) changes the format:

| Value | Use it for |
|---|---|
| `json` | The default; full detail |
| `table` | Reading results yourself |
| `tsv` | Plain values to use in a script |
| `yaml` | A more readable view of the detail |
| `none` | Nothing but errors, for example around secrets |

The `--query` parameter takes a **JMESPath** query, a small language for picking parts of JSON. The
CLI runs it on your computer, on the result, before formatting. Compare:

```bash
# any terminal
az version --output table
az version --query '"azure-cli"'
```

```text
Azure-cli    Azure-cli-core    Azure-cli-telemetry
-----------  ----------------  ---------------------
2.94.0       2.94.0            1.1.0
"2.94.0"
```

The first command shows every top-level value as a table; the second picks one value, still as
JSON (hence the quotes). Add `--output tsv` to get the bare text, as in the version check above.
Two queries you'll use often once you have resources:

```bash
# local terminal or Cloud Shell
az group list --query "[].name" --output tsv
az account show --query id --output tsv
```

`[].name` takes the `name` of every item in a list; `id` takes one value from a single result.

## Bash and PowerShell

> **Key idea:** long commands break lines with **`\`** in Bash and **`` ` ``** in PowerShell.

This course writes commands for **Bash**, as in Cloud Shell. If you run them in PowerShell, change
the line breaks:

```bash
# Bash: a backslash at the end of a line continues the command
az group create --name rg-cafe-dev \
  --location westeurope
```

```powershell
# PowerShell: a backtick at the end of a line continues the command
az group create --name rg-cafe-dev `
  --location westeurope
```

Quoting differs too, mostly inside `--query`. When a query fails only in PowerShell, quoting is the
first suspect. Microsoft recommends running queries in Cloud Shell when in doubt.

## Try it

Open Cloud Shell (lesson 2.3) and run these four commands, one at a time:

```bash
# Cloud Shell (Bash)
az version --output table
az group --help
az account show --query name --output tsv
az account list --output table
```

Check each answer: the CLI's version; the commands for resource groups; your active subscription's
name on its own; and every subscription you can reach, with `True` in the `IsDefault` column of the
active one.

## Common mistakes

- **Running commands in the wrong subscription.** Check with `az account show` before creating
  anything.
- **Copying a Bash command into PowerShell unchanged.** The `\` line breaks fail; use backticks.
- **Printing secrets to the screen.** Use `--output none` or a variable when a command returns keys.
- **Guessing parameters.** `--help` is faster and matches your version.

## Recap

- The Azure CLI (`az`) runs in Cloud Shell or on your own computer (winget, Homebrew, Linux
  packages).
- `az login` signs you in through a browser; `az account set` changes the active subscription.
- A command is group, command, parameters: `az group create --name ...`.
- `--help` and `az find` help you find commands.
- `--output` sets the format (json, table, tsv, yaml, none); `--query` picks values with JMESPath.
- Bash continues lines with `\`, PowerShell with a backtick.

**You now know how to drive Azure from the command line.** Next, chapter 3 looks at where Azure
actually runs: regions and availability zones.
