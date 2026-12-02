---
slug: cloud-deployment-models
title: "Cloud deployment models"
topic: cloud-computing
kind: concept
summary: "Public, private, hybrid and multicloud: whose hardware runs your services, when each fits, and where Azure Arc comes in."
goal: "Describe public, private, hybrid and multicloud, give a fitting use for each, and say what Azure Arc is for."
requires: [cloud-computing, cloud-service-models]
aliases: []
tags: [public-cloud, private-cloud, hybrid-cloud, multicloud, azure-arc]
related: [cloud-computing, cloud-service-models, microsoft-azure]
---
## Why you need it

> **Key idea:** service models say **what** you rent; deployment models say **whose** cloud it is.

Lesson 1.2 answered "how much do we look after ourselves?" with IaaS, PaaS and SaaS. A second
question comes up as soon as the café talks to anyone about the cloud: whose machines will it run
on, and who else uses them?

The owner's accountant has heard that "a private cloud is safer". A supplier says its stock system
"only runs in our own datacenter". A friend's company uses two providers at once. Each of these is a
different **cloud model**, also called a deployment model. Microsoft names three main ones, public,
private and hybrid, plus a fourth that is now common: multicloud.

## Public cloud

> **Key idea:** a public cloud is run by a provider and open to **anyone** who pays.

> **Public cloud:** cloud services built, controlled and maintained by a third-party provider, that
> anyone can buy and use.

Azure is a public cloud. So are the other big providers. "Public" doesn't mean your data is public:
it means the service is publicly *available*. Many customers share the same datacenters, but each
customer's resources are kept apart.

What Microsoft lists in its favour:

- No capital expenditure to scale up (lesson 1.1).
- Applications can be set up and removed quickly.
- You pay only for what you use.

What you give up: you don't have complete control over the hardware and how it is secured. You
control your own resources and settings, as the shared responsibility table in lesson 1.2 showed.

This is the model the café chooses, and the one this course teaches.

## Private cloud

> **Key idea:** a private cloud is a cloud used by **one** organization only.

> **Private cloud:** a cloud environment used by a single organization, in its own datacenter or in a
> dedicated one run by someone else.

A private cloud brings cloud ways of working (self-service, pooling, automation) to hardware that
serves only one company. Microsoft describes it as having grown out of the traditional datacenter.

What it gives you: complete control over resources and security, data that isn't stored next to
other customers' data, and full say over security, compliance and legal requirements.

What it costs you: hardware must be bought up front and maintained, and you are responsible for its
updates. In Microsoft's words, it "comes with greater cost and fewer of the benefits of a public
cloud". For a café, it makes no sense; for a bank or a government agency with strict rules, it can.

> **You might think:** "A private cloud is automatically safer than the public cloud."
>
> **Actually:** a private cloud gives you more *control*, and with it every job the provider would
> otherwise do: patching, physical security, monitoring. It is only as safe as the team running it.

## Hybrid cloud

> **Key idea:** hybrid **connects** a private environment and a public cloud so they work as one.

> **Hybrid cloud:** an environment that uses both public and private clouds, connected to each other.

Two typical reasons:

- **Extra capacity when needed.** A private cloud handles normal days, and public cloud resources
  are added for a temporary peak. Microsoft calls this letting the private cloud "surge".
- **Choosing per service.** Some systems stay private, for example because of rules about where
  certain data may be kept; others move to the public cloud.

Microsoft calls hybrid the model that "provides the most flexibility": you decide where each
application runs. The price is complexity: two environments, connected securely, to run and secure.

The café's supplier fits here. Its stock system stays in its own datacenter. Its new online shop
runs in a public cloud and reads stock levels over a private connection (chapter 12 shows such
connections).

## Multicloud

> **Key idea:** multicloud means using **two or more** public cloud providers.

> **Multicloud:** using services from more than one public cloud provider.

Companies end up here for different reasons: a feature only one provider offers, a team that
already knew another provider, a company bought by another, or a move from one provider to another
that takes a while. In every case you deal with two sets of services, prices, tools and security
settings.

## Azure Arc

> **Key idea:** Azure Arc lets you manage things **outside** Azure with Azure's tools.

Hybrid and multicloud leave you with servers and services in several places, each managed in its
own way. **Azure Arc** is Microsoft's answer: a set of technologies that helps manage your
environment. According to Microsoft, that works "whether it's a public cloud solely on Azure, a
private cloud in your datacenter, a hybrid configuration, or even a multicloud environment".

You won't use Arc in this course; the café runs only in Azure. Remember the name and its job:
bringing other environments under Azure's management. One related name you may meet: **Azure
VMware Solution** runs VMware workloads, common in company datacenters, inside Azure.

## Choosing

> **Key idea:** start **public**; add private or another provider only for a concrete reason.

| Model | Fits when |
|---|---|
| Public | You want speed and pay-per-use, and have no rule against it |
| Private | Rules or needs demand hardware used only by you |
| Hybrid | Part must stay private, or a private cloud needs extra capacity |
| Multicloud | You need something from a second provider |

## Common mistakes

- **Reading "public" as "visible to the public".** It means anyone can *buy* the service. Your data
  is yours and kept apart.
- **Calling a single server room a private cloud.** Without self-service, pooling and elasticity it
  is a traditional datacenter.
- **Going multicloud "to avoid lock-in" without a plan.** You double the tools and skills you need.
- **Mixing up deployment models and service models.** A public cloud offers IaaS, PaaS and SaaS
  alike; the two questions are separate.

## Recap

- A public cloud is run by a provider and available to anyone who pays; Azure is one.
- A private cloud serves a single organization, with more control and more cost.
- A hybrid cloud connects private and public environments so they work together.
- Multicloud uses more than one public provider.
- Azure Arc brings servers and services outside Azure under Azure's management.

**You now know the cloud models and why the café goes public.** Next, chapter 2 introduces the
public cloud it chose: Microsoft Azure.
