---
slug: azure-functions
title: "Azure Functions"
topic: azure-functions
kind: concept
summary: "Functions run small pieces of code when something happens: a request, a timer, a queue message. Triggers start them; bindings connect them to other services."
goal: "Explain what Azure Functions is, how triggers and input and output bindings work, and which café jobs suit a function."
requires: [compute-options, app-service]
api: ["app.http", "app.timer", "app.storageQueue"]
aliases: [azure-functions-event-driven-serverless, functions-triggers-and-bindings]
tags: [azure-functions, serverless, triggers, bindings, queues, nodejs]
related: [function-apps, functions-hosting-plans, compute-options, blob-storage]
---
## Why you need it

> **Key idea:** some code doesn't need to **wait** for requests all day; it should run **when something happens**.

The café's API on App Service runs all the time, waiting for customers. Two other jobs are
different:

- Every night at closing time, someone should total the day's sales.
- Every time an order comes in, the kitchen needs a notice, but the customer shouldn't have to wait
  for it.

Neither job needs a server running and waiting. Each needs a small piece of code that runs at the
right moment and then stops. That's what **Azure Functions** is for.

## What Azure Functions is

> **Key idea:** you write **functions**; Azure runs them when their **event** happens, and scales them.

**Azure Functions** is Azure's FaaS service (lesson 6.1). You write a **function**: a piece of code
with one job. Azure runs it when its event happens, adds instances when many events arrive, and, on
serverless plans, removes them all when nothing is happening.

Functions run in a **function app**, the unit you create, configure and deploy, much like a web app
in App Service. One function app holds several functions that share settings and are deployed
together. The café will have one function app with a few functions in it.

> **You might think:** "Serverless means there are no servers."
>
> **Actually:** there are servers; you don't manage them, and on serverless plans you pay for what
> runs rather than for machines waiting. Lesson 8.3 compares the plans.

## Languages

> **Key idea:** functions can be written in **many languages**; the café uses **JavaScript** on Node.js.

Microsoft's list of supported languages includes C# (isolated worker model), JavaScript and
TypeScript on Node.js, Python, Java, PowerShell and Go, plus **custom handlers** for others such as
Rust. Most run on Linux and Windows; Python and Go run on Linux only. The café's API is already
JavaScript, so its functions are too, and they can share code and habits with it.

## Triggers

> **Key idea:** a **trigger** decides when a function runs, and every function has **exactly one**.

Microsoft's rule is simple: a function must have exactly one trigger. Common ones:

| Trigger | Runs when… |
|---|---|
| HTTP | A request arrives at its URL |
| Timer | A schedule says so |
| Queue | A message arrives on a queue |
| Blob | A file arrives in a container |
| Event Grid | An Azure event is published |

The trigger can also pass data in: an HTTP trigger passes the request, a queue trigger passes the
message.

## Bindings

> **Key idea:** **bindings** connect a function to other services **without** connection code.

A **binding** declares a connection to another service. An **input binding** passes data into the
function; an **output binding** sends data out. A function can have none, one or several, and the
trigger is a special kind of input binding.

Microsoft's examples combine them:

- A **queue** message triggers a function that writes to **another queue**.
- A **timer** triggers a function that reads **Blob storage** and writes an **Azure Cosmos DB**
  document.

Bindings are optional. Microsoft notes you can always use an Azure SDK client in your code instead,
which the café does for its database in chapter 10.

## The café's order notices

> **Key idea:** a **queue** between two functions lets the customer get an answer **straight away**.

Here's the order flow with two functions and a storage queue:

```sequence
@steps
actor c: Customer | till or phone @neutral
actor p: placeOrder | HTTP trigger @primary
actor k: kitchenNotice | queue trigger @amber
c -> p: POST /api/placeOrder
= The HTTP trigger passes in the request.
note p: Output binding | message on the orders queue @blue
= The function writes the order to the queue and returns at once.
p --> c: 202 accepted
= The customer doesn't wait for the kitchen.
p -> k: new message on orders
= The queue trigger runs kitchenNotice with the message.
```

In Node.js, Microsoft's current **programming model (v4)** registers each function in code. The
HTTP function declares the queue as an extra output:

```javascript
// cafe-report/src/functions/placeOrder.js
const { app, output } = require("@azure/functions");

const ordersQueue = output.storageQueue({ queueName: "orders", connection: "AzureWebJobsStorage" });

app.http("placeOrder", {
  methods: ["POST"],
  authLevel: "anonymous",
  extraOutputs: [ordersQueue],
  handler: async (request, context) => {
    const order = await request.json();
    context.extraOutputs.set(ordersQueue, order); // becomes a queue message
    return { status: 202, jsonBody: { accepted: true } };
  },
});
```

The queue-triggered function receives each message as `order`:

```javascript
// cafe-report/src/functions/kitchenNotice.js
const { app } = require("@azure/functions");

app.storageQueue("kitchenNotice", {
  queueName: "orders",
  connection: "AzureWebJobsStorage",
  handler: async (order, context) => {
    context.log(`Kitchen: ${order.qty} x ${order.item} for table ${order.table}`);
  },
});
```

Run locally with Azure Functions Core Tools and the Azurite storage emulator (lesson 8.2), posting
`{"item":"latte","qty":2,"table":4}` returns `{"accepted":true}`, and the log then shows:

```text
Executing 'Functions.kitchenNotice' (Reason='New queue message detected on 'orders'.', ...)
Kitchen: 2 x latte for table 4
```

`connection: "AzureWebJobsStorage"` names an **app setting** that holds the storage connection, not
the connection itself, so no secret sits in the code.

## When a function fits

> **Key idea:** short, **event-driven** jobs fit; long-running servers don't.

Good fits: work started by an event, a schedule or a message; jobs that are quiet most of the time;
spikes that need many copies briefly. Less good: an app that holds connections open all day, or
needs a full web framework with many routes. The café's API stays on App Service; its nightly
report and kitchen notices become functions.

## Common mistakes

- **Giving a function two triggers.** Exactly one; use two functions.
- **Doing slow work inside an HTTP function.** Put it on a queue and return straight away.
- **Putting a connection string in `connection`.** It names an app setting that holds it.
- **Forgetting that bindings are optional.** An SDK client is fine when a binding doesn't exist.

## Recap

- Azure Functions runs small functions when events happen, and scales them for you.
- A function app holds functions that share settings and deploy together.
- Every function has exactly one trigger: HTTP, timer, queue, blob, Event Grid and more.
- Input and output bindings connect to other services declaratively; they're optional.
- The café uses an HTTP function with a queue output and a queue-triggered kitchen notice.

**You now know what functions are and when to use them.** Next, lesson 8.2 builds the café's
function app, runs it locally and publishes it to Azure.
