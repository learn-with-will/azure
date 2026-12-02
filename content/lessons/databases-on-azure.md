---
slug: databases-on-azure
title: "Databases on Azure"
topic: relational-databases
kind: concept
summary: "Run a database yourself on a VM, or let Azure manage it: the Azure SQL family, Azure Database for PostgreSQL and MySQL, Cosmos DB, and what the café picks."
goal: "Explain what a managed database takes off your hands, tell relational from NoSQL, name Azure's database services, and choose one for a workload."
requires: [cloud-service-models, virtual-machines, storage-accounts]
api: ["Azure SQL Database", "Azure Database for PostgreSQL", "Azure Cosmos DB"]
aliases: [azure-sql-service-tiers-and-deployment-options]
tags: [databases, azure-sql, postgresql, mysql, cosmos-db, paas]
related: [azure-database-for-postgresql, azure-sql-database, database-backups, cloud-service-models]
---
## Why you need it

> **Key idea:** the café's orders need a **database**, and Azure offers to **run it for you**.

So far the café API keeps its menu in code, and orders go into a queue and are gone. The café now
wants to keep every order: to see what sold today, to total the week, to answer "what did table 4
have?". That's a job for a **database**.

You could install a database on a VM from chapter 6. Azure also offers databases as **managed
services**, where Microsoft looks after the server. This lesson maps the choices before lesson 10.2
creates one.

## Managed or your own

> **Key idea:** on a **VM** you run the database; with a **managed** service you just **use** it.

This is the IaaS-or-PaaS choice from lesson 1.2, applied to databases.

| On a VM (IaaS) | Managed service (PaaS) |
|---|---|
| You patch the OS and engine | Azure patches them |
| You set up backups | Backups are automatic |
| You build high availability | Choose it as an option |
| Any version, any setting | Supported versions and settings |

Microsoft's comparison for SQL Server says it plainly: with a VM, it's up to you when to update the
operating system and database software. With the managed services, you still administer your
**databases**, the tables, users and queries, but not the engine, the operating system or the
hardware. For PostgreSQL, Microsoft states that the service patches the hardware, OS and database
engine for you, in a maintenance window you can schedule.

> **You might think:** "A managed database means I don't have to think about it at all."
>
> **Actually:** you still design tables, choose a size, decide who may connect, and check that
> backups meet your needs. Azure runs the server; the data and its design are still yours.

A VM still makes sense when you need full control over the engine or a version the managed service
doesn't offer. For a new app like the café's, managed is the sensible default.

## Relational or NoSQL

> **Key idea:** **relational** databases keep data in **tables** with a fixed shape; **NoSQL** ones are more flexible.

- A **relational** database stores rows in tables with defined columns, links tables by keys, and
  is queried with **SQL**. Orders, customers and menu items fit naturally: every order has an item,
  a quantity and a table number.
- **NoSQL** databases store data in other shapes, such as JSON documents or key-value pairs, often
  without a fixed schema, and are built to scale out across regions.

## Azure's database services

> **Key idea:** pick the **engine** first, then the Azure service that runs it.

| Service | What it runs |
|---|---|
| Azure SQL Database | One SQL Server database, fully managed |
| Azure SQL Managed Instance | A whole managed SQL Server instance |
| SQL Server on Azure VMs | SQL Server on a VM you manage |
| Azure Database for PostgreSQL | Managed PostgreSQL |
| Azure Database for MySQL | Managed MySQL |
| Azure Cosmos DB | Managed NoSQL, many APIs |

- The **Azure SQL** family runs Microsoft's SQL Server engine. **Azure SQL Database** gives you a
  database without a server to manage, on the latest stable SQL Server engine. **SQL Managed
  Instance** offers high compatibility with SQL Server, for moving existing apps with minimal
  changes. **SQL Server on Azure VMs** is the IaaS option, with full control over the engine.
- **Azure Database for PostgreSQL** and **Azure Database for MySQL** run the open-source engines as
  managed services. Microsoft calls the current offering a **flexible server**.
- **Azure Cosmos DB** is Azure's NoSQL service; chapter 16 covers it.

Lesson 10.3 looks more closely at Azure SQL Database.

## What the café picks

> **Key idea:** the café picks **Azure Database for PostgreSQL**: relational data, open-source engine, managed.

The café's reasoning:

- **Relational data.** Orders have a fixed shape and are summed and grouped, which is what SQL is
  for.
- **An open-source engine.** The API is Node.js, and PostgreSQL runs anywhere, including on a laptop
  for development.
- **Managed.** Nobody at the café wants to patch a database server or remember backups.

Azure SQL Database would work just as well; a team that already knows SQL Server would choose it.
Lesson 10.3 explains it, so you can make that call yourself.

## Common mistakes

- **Running a database on a VM by habit.** You take on patching, backups and availability.
- **Choosing NoSQL for data with a fixed shape.** Orders and totals suit a relational database.
- **Thinking managed means no work.** You still design, secure and size the database.
- **Confusing SQL Database with SQL Managed Instance.** One database versus a whole instance.

## Recap

- Managed database services patch, back up and run the server; on a VM, you do it all.
- Relational databases use tables and SQL; NoSQL databases use other shapes and scale out.
- The Azure SQL family runs SQL Server: SQL Database, SQL Managed Instance and SQL Server on VMs.
- Azure Database for PostgreSQL and for MySQL are managed open-source engines; Cosmos DB is NoSQL.
- The café chooses Azure Database for PostgreSQL.

**You now know which database service fits which job.** Next, lesson 10.2 creates the café's
PostgreSQL server and connects the API to it.
