---
slug: cloud-computing
title: "Cloud computing"
topic: cloud-computing
kind: concept
summary: "What cloud computing is, the five traits that make a service a cloud, paying for what you use (OpEx, not CapEx), and scaling up, out and back."
goal: "Explain cloud computing in your own words, name its five essential traits, tell CapEx from OpEx, and tell vertical from horizontal scaling."
requires: []
aliases: [cloud-computing-principles, capex-vs-opex-economics]
tags: [cloud, fundamentals, capex, opex, scaling]
related: [cloud-service-models, cloud-deployment-models, azure-pricing]
---
## Why you need it

> **Key idea:** the café doesn't want a server; it wants its ordering app to **work**.

Corner Café takes orders through a small website and an order system that runs on a computer in
the back office. Three things keep going wrong:

- At lunchtime on a Friday the computer's disk failed, and nobody could order until Monday.
- Before the Christmas market, the owner had to guess how many orders to expect and buy a bigger
  computer months ahead. It sat mostly idle the rest of the year.
- A second shop is opening on Station Road, and the owner has no idea what to buy for it.

None of these problems is about cooking or coffee. They come from owning computers. Cloud computing
is the other way of getting them: you rent what you need, when you need it, over the internet.

## Cloud computing

> **Key idea:** cloud computing means **renting** computing over the internet instead of owning it.

Microsoft's definition is short: "Cloud computing is the delivery of computing services over the
internet." Those services are the same building blocks the back office has: virtual machines
(computers made in software), storage, databases and networks. There are also things a café could
never build itself, like machine learning.

The difference is who owns the hardware. A **cloud provider** such as Microsoft owns huge
datacenters full of servers. You ask for a slice of that capacity, use it, and give it back. Because
nothing has to be bought, delivered or installed, getting more takes minutes, not months.

> **Datacenter:** a building full of servers, with its own power, cooling, network and security.

## The five essential characteristics

> **Key idea:** a service is a cloud only if it has all **five** traits.

The US National Institute of Standards and Technology (NIST) wrote the definition most providers
use. It lists five essential characteristics. Here they are in plain words, with what each means for
the café:

1. **On-demand self-service.** You get computing yourself, with a click or a command, without
   phoning anyone. The owner can create a server at midnight.
2. **Broad network access.** It is reached over the network from ordinary devices: a laptop in the
   shop, a phone at home.
3. **Resource pooling.** The provider's machines serve many customers at once, and you don't know
   or care which machine runs your part.
4. **Rapid elasticity.** Capacity can grow and shrink quickly, in some cases automatically, to
   match demand.
5. **Measured service.** Use is measured, so you see what you used and pay for exactly that.

A server rented by the year in someone else's building lacks most of these. It is hosting, not
cloud.

## Paying for what you use

> **Key idea:** the cloud turns a big **purchase** into a running bill.

Accountants split spending into two kinds:

- **CapEx (capital expenditure):** money spent up front on things you own, such as servers,
  network equipment and space to put them in.
- **OpEx (operational expenditure):** money spent over time on services you use.

The back-office computer was CapEx: paid for in one go, whether it was busy or not. The cloud works
on a **consumption-based model**: in Microsoft's words, "You pay for the IT resources you use, and
nothing more." That makes it OpEx.

| Question | Back office (CapEx) | Cloud (OpEx) |
|---|---|---|
| When do you pay? | Before you use it | While you use it |
| Guessed too high? | Idle hardware you paid for | Remove what you don't need |
| Guessed too low? | Slow app until new hardware arrives | Add more within minutes |

You also stop paying for what surrounds a server. The provider looks after the power, cooling,
hardware and network.

## Scaling

> **Key idea:** **scalability** is adding capacity when demand grows; elasticity is doing it, and undoing it, quickly.

> **Scalability:** the ability to adjust resources to meet demand.

There are two directions:

- **Vertical scaling** ("scaling up"): make one machine bigger, with more processors or memory. If
  the café's order system is slow, give it a larger virtual machine. Scaling down is the reverse.
- **Horizontal scaling** ("scaling out"): add more machines that share the work. At lunchtime, run
  three copies of the order system instead of one. Scaling in removes them again.

Horizontal scaling has no ceiling in the same way: a single machine can only get so big, but you can
keep adding machines. It does need an app built to run as several copies; chapter 22 shows how.

**Elasticity** is NIST's fourth characteristic applied: capacity follows demand up *and* down, often
automatically. Scaling back in after the lunch rush is what saves money.

> **You might think:** "The cloud is always cheaper than our own server."
>
> **Actually:** you pay for what you use, and a resource that is running counts as used, even when
> it sits idle. A cloud server left on all year can cost more than the old box in the back office.
> The savings come from switching things off and sizing them right (chapter 5).

## Common mistakes

- **Calling any rented server "the cloud".** Without self-service, pooling, elasticity and metering,
  it is plain hosting.
- **Forgetting to scale back in.** Elasticity only saves money if capacity goes down again after the
  rush.
- **Assuming cloud means "always up".** The provider's hardware still fails; designing for that is
  your job too (chapter 22).
- **Comparing only the server price.** The back-office box also cost power, repairs and weekends.
  Compare the whole cost.

## Recap

- Cloud computing is the delivery of computing services (servers, storage, databases, networks and
  more) over the internet.
- NIST's five essential characteristics: on-demand self-service, broad network access, resource
  pooling, rapid elasticity, measured service.
- The cloud is consumption-based: you pay for what you use, as OpEx instead of up-front CapEx.
- Vertical scaling makes a machine bigger; horizontal scaling adds machines.
- Elasticity means capacity follows demand both ways, which is where the savings come from.

**You now know what cloud computing is and why the café wants it.** Next, lesson 1.2 shows the three
ways to rent it, IaaS, PaaS and SaaS, and who looks after what in each.
