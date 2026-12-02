---
slug: azure-database-for-postgresql
title: "Azure Database for PostgreSQL"
topic: relational-databases
kind: task
summary: "Create a PostgreSQL flexible server for the café's orders, open its firewall to your address, load a table with psql, and point the API at it."
goal: "Create a PostgreSQL flexible server with the CLI, allow access with firewall rules, connect with psql, and configure the API's connection settings."
requires: [databases-on-azure, web-apps, azure-cli]
api: ["az postgres flexible-server create", "firewall-rule create", "PGSSLMODE=require"]
aliases: [azure-sql-firewall-and-connectivity]
tags: [databases, postgresql, flexible-server, firewall, nodejs]
related: [databases-on-azure, database-backups, private-endpoints, web-apps]
---
## Why you need it

> **Key idea:** a **flexible server** is a PostgreSQL server that Azure runs; you create **databases** in it.

Lesson 10.1 chose **Azure Database for PostgreSQL** for the café's orders. This lesson creates one,
lets your computer reach it, adds an `orders` table, and runs the café API against it. By the end,
an order posted to the API is a row in a database in Azure.

## Compute tiers

> **Key idea:** **Burstable** for development, **General Purpose** for most production work.

Microsoft offers three compute tiers:

| Tier | Use it for |
|---|---|
| Burstable | Development and testing |
| General Purpose | Most production workloads |
| Memory Optimized | High-memory, high-performance work |

Burstable sizes use CPU credits, like the B-series VMs in lesson 6.3. Microsoft warns that if the
CPU runs near its baseline for long periods the credits run out, performance drops sharply, and the
server may become unreachable. It's meant for development, staging and testing. You can change the
vCores later in either direction, and grow storage, but storage never shrinks.

## Public or private access

> **Key idea:** choose **at creation**: a public endpoint behind a **firewall**, or a private address in a **virtual network**.

- **Public access** gives the server an address on the internet, but its firewall blocks everything
  by default. **Firewall rules** list the IP address ranges allowed to try to connect.
- **Private access** places the server in a virtual network with no public endpoint.

Microsoft's quickstart notes you can't switch between them after creation. The café starts with
public access for development; chapter 11 takes the database off the internet.

> **You might think:** "A firewall rule for my address lets me into the database."
>
> **Actually:** Microsoft is explicit that a rule only gives a client the **opportunity** to connect.
> It still needs a valid user name and password.

## The API's database code

> **Key idea:** the connection details come from **environment variables**, never from the code.

The café API gets two new files. `schema.sql` creates an `orders` table with columns `id`, `item`,
`qty`, `table_no` and `placed_at`, and adds two sample orders. `db.js` talks to the database with
the `pg` package:

```javascript
// cafe-api/db.js
const { Pool } = require("pg");

// pg reads PGHOST, PGUSER, PGPASSWORD, PGDATABASE, PGPORT and PGSSLMODE
// from the environment, so no connection details sit in the code.
const pool = new Pool({ max: 5 });

async function listOrders() {
  const { rows } = await pool.query("SELECT id, item, qty, table_no FROM orders ORDER BY id");
  return rows;
}

async function addOrder({ item, qty, table }) {
  const { rows } = await pool.query(
    "INSERT INTO orders (item, qty, table_no) VALUES ($1, $2, $3) RETURNING id",
    [item, qty, table]
  );
  return rows[0].id;
}

module.exports = { listOrders, addOrder };
```

`server.js` gains `GET /orders` and `POST /orders` routes that call these functions. The `$1`,
`$2`, `$3` placeholders pass values separately from the SQL, so an order can't inject SQL.

## Try it

You need the Azure CLI signed in, `psql` (it comes with PostgreSQL), and the café API from lesson
7.2 with `db.js`, `schema.sql` and the new routes added.

**Step 1. Names, your address and a password.**

```bash
# cafe-api (Bash)
RG=rg-cafe-dev
PG=psql-cafe-$RANDOM
MYIP=$(curl -s https://api.ipify.org)   # or look it up on any "what is my IP" site
read -s -p "Admin password: " PGPW; echo
```

The password needs 8 to 128 characters from three of: uppercase, lowercase, digits, symbols.

**Step 2. Create the server.** It takes several minutes:

```bash
# cafe-api (Bash)
az group create --name $RG --location westeurope --tags environment=dev workload=cafe
az postgres flexible-server create --resource-group $RG --name $PG \
  --location westeurope --tier Burstable --sku-name Standard_B1ms \
  --storage-size 32 --version 18 \
  --admin-user cafeadmin --admin-password "$PGPW" \
  --public-access $MYIP --tags environment=dev workload=cafe --yes
```

- `--tier Burstable --sku-name Standard_B1ms`: 1 vCore and 2 GiB, a development size. Without
  `--tier`, the CLI picks General Purpose.
- `--storage-size 32`: the minimum, in GiB. The CLI's default is 128.
- `--public-access $MYIP`: public access, with a firewall rule for your address only.

If your subscription refuses that size, `az postgres flexible-server list-skus --location
westeurope` lists the ones you can use; any Burstable size works here.

**Step 3. Create the café's database.** A new server already has a database called `postgres`; the
café keeps its own separately:

```bash
# cafe-api (Bash)
az postgres flexible-server db create --resource-group $RG \
  --server-name $PG --name cafe
```

**Step 4. Connect with psql and load the table.** The server's name is
`<server>.postgres.database.azure.com`, port 5432:

```bash
# cafe-api (Bash)
export PGHOST=$PG.postgres.database.azure.com PGUSER=cafeadmin PGDATABASE=cafe
export PGPASSWORD="$PGPW" PGSSLMODE=require
psql -f schema.sql
psql -c "SELECT id, item, qty, table_no FROM orders"
```

`psql` reads the same `PG...` environment variables as the café API, so neither needs the details
on its command line. The query should list the two sample orders from `schema.sql`.

**Step 5. Run the API against Azure.** Add the `pg` package, then start the API in the same
terminal, so it inherits the variables:

```bash
# cafe-api (Bash)
npm install pg
npm start
```

In a second terminal, post an order and list them:

```bash
# cafe-api (Bash)
curl -X POST localhost:3000/orders -H "content-type: application/json" \
  -d '{"item":"tea","qty":3,"table":7}'
curl localhost:3000/orders
```

Against a test database loaded from `schema.sql`, the responses were:

```text
{"id":3}
[{"id":1,"item":"latte","qty":2,"table_no":4},{"id":2,"item":"scone","qty":1,"table_no":4},
 {"id":3,"item":"tea","qty":3,"table_no":7}]
```

With `PGSSLMODE=require`, the `pg` package encrypts the connection and checks the server's
certificate. Microsoft states that connection encryption is enforced, so don't turn it off.

## From the web app

> **Key idea:** in Azure, the same variables become **app settings**, and the firewall needs the **app's** addresses.

When the API runs on App Service, set the variables as app settings, as `SHOP_NAME` was in lesson
7.2, plus `SCM_DO_BUILD_DURING_DEPLOYMENT=true` so App Service runs `npm install` for `pg`.

The firewall must also allow the web app. For a web app deployed as in lesson 7.2 (`$APP`),
Microsoft documents how to list every outbound address it might use:

```bash
# cafe-api (Bash)
az webapp show --resource-group $RG --name $APP \
  --query possibleOutboundIpAddresses --output tsv
```

Add a rule for each with `az postgres flexible-server firewall-rule create` and `--start-ip-address`
/ `--end-ip-address`. A rule from `0.0.0.0` to `0.0.0.0` is the shortcut that allows **all** of
Azure, and Microsoft warns that includes other customers' subscriptions. Chapter 14 builds the full
setup, with the password in Key Vault instead of an app setting.

**Step 6. Stop or delete.** Stopping ends compute billing at once; storage is still billed, and the
server starts again by itself after seven days. Keep it for lesson 10.4, then delete the group:

```bash
# cafe-api (Bash)
az postgres flexible-server stop --resource-group $RG --name $PG
```

## Common mistakes

- **Burstable in production.** Credits run out under steady load; use General Purpose.
- **Forgetting `--tier`.** The CLI defaults to General Purpose, a much bigger bill.
- **Opening the firewall to all of Azure.** Allow the app's own outbound addresses instead.
- **Putting the password in code.** Use environment variables, app settings or Key Vault.
- **Expecting a stopped server to stay stopped.** It restarts after seven days.

## Recap

- A flexible server is a managed PostgreSQL server; you create databases inside it.
- Burstable suits development; General Purpose and Memory Optimized suit production.
- Public access uses a firewall that blocks everything until you add rules; private access uses a
  virtual network. You choose at creation.
- `psql` and the `pg` package both read `PGHOST`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` and
  `PGSSLMODE`.
- On App Service, the variables become app settings and the firewall needs the app's outbound IPs.

**You now know how to give the café a database in Azure.** Next, lesson 10.3 looks at the
alternative, Azure SQL Database.
