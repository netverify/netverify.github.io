---
layout: post
title: "When network verification meets non-deterministic convergence"
authors: [xingfang, fangdan, yifei, qiaoxiang]
categories: [research, industry experience, network verification]
image: assets/images/tianyan/hero.png
tags: []
comments: false
---

In [an earlier article on this site](https://netverify.fun/the-practice-of-network-verification-in-alibaba-global-wan/), Harry Liu shared Alibaba's experience deploying network verification on its global WAN. One of the challenges he discussed was accuracy: operators need to trust the results of a verifier before relying on it in their daily work.

As our WAN has grown to thousands of routers and millions of prefixes, a production incident exposed a problem with our simulation-based verifier. Even when the routing protocols are faithfully modeled, the data plane obtained through simulation may differ from the one in the running network.

## When one configuration leads to different data planes

Simulation-based verifiers compute a data plane from network configurations and input routes, and then check properties such as reachability and link utilization. But what if the same configuration can lead to different data planes?

Consider the example below, simplified from an incident in our WAN. Routers in group A prefer routes from group B to make use of its high-capacity backbone, while routers in B prefer routes from A because of their shorter AS paths. Depending on the order in which routes are received, the network may converge to either of two data planes.

<p align="center">
<img src="/assets/images/tianyan/two-data-planes.svg" alt="Two stable forwarding outcomes over the same four router groups" />
<br/><small>Arrows show the selected forwarding directions toward prefix P. Each node represents a router group.</small>
</p>

Our verifier computed the first data plane and found no violation of the reachability or traffic load requirements. After routers in group D rebooted, however, the network converged to the second data plane. Traffic was detoured through group C, causing link congestion and service degradation. The configuration had not changed.

This phenomenon, known as **non-deterministic convergence**, has long been studied in routing theory (e.g., [BGP wedgies](https://www.rfc-editor.org/rfc/rfc4264)). A verifier that checks only one converged data plane may overlook violations in other possible outcomes.

## Can we detect non-deterministic convergence at scale?

An early version of our production verifier, [Hoyan](https://netverify.fun/the-practice-of-network-verification-in-alibaba-global-wan/), already included a component for detecting non-deterministic convergence. It enumerated permitted routing paths and checked whether multiple stable outcomes existed. As the WAN grew, the number of paths became too large and the component was eventually disabled. Exploring different orders of routing updates through simulation faces a similar challenge: state-space explosion.

To address this problem, we developed [TianYan](https://doi.org/10.1145/3789240.3829180). The idea comes from the way operators design large production networks. For fault tolerance, routers that serve the same role at a location are often organized into groups and configured using similar templates. They are expected to select next hops from the same neighboring group, although the individual next hops may differ. We call this property **routing similarity**.

<p align="center">
<img src="/assets/images/tianyan/routing-similarity.svg" alt="Routers A1 and A2 choose distinct next hops in group B and follow the same group path" />
</p>

For example, A1 may forward traffic to B1, while A2 forwards it to B2. Their paths are different at the router level, but both traverse the same sequence of groups.

Rather than merging routers within a group, we use routing similarity to prune redundant paths. For example, when two candidate paths from A1 traverse the same groups, we can retain the more preferred path under the routing similarity assumption.

<p align="center">
<img src="/assets/images/tianyan/path-pruning.svg" alt="One router A1 has two candidate paths via B1 and B2; the more preferred path is retained." />
</p>

For a network with *n* groups of *m* routers each, under this assumption, the path exploration complexity drops from *O*((*mn*)!) to *O*(*n*!). In our WAN, each group typically contains around ten routers.

TianYan uses the reduced set of paths to detect non-deterministic convergence and identify the routing policies responsible for it. Operators can then fix these policies or use TianYan to align the simulated data plane with the running network for more accurate daily audits.

## What did we find in production?

We have been running TianYan daily on Alibaba Cloud's global WAN for over a year. The figure below shows what we found among millions of prefixes.

<p align="center">
<img src="/assets/images/tianyan/deployment-results.svg" alt="About 40,000 prefixes exhibit non-deterministic convergence; for about 30,000 prefixes the simulated data plane differs from the live network without alignment." />
</p>

Most of the affected prefixes carry business traffic. Different outcomes can change the egress ISP or even lead to traffic loss. We traced the findings to around 100 distinct sets of circular routing preferences and validated them in the production network. TianYan takes about 14 hours to perform its daily analysis on a single 96-core server.

We also identified three recurring causes: missing route preference settings, unconditional preferences for routes from a neighboring group, and mutual preferences introduced as the network evolves. Two of these patterns had not previously been recognized.

## Lessons from the deployment

**Prevent non-deterministic convergence before deployment.** Operators did not always fix the issues we found: the risk of changing existing policies sometimes outweighed the cost of taking a longer path. Once introduced, non-determinism can persist.

To prevent such problems, operators should use fine-grained routing policies, explicitly record intended path preferences, and check that configurations implement those intentions. For verification researchers, two practical challenges remain: detecting problems within minutes of a configuration update and detecting problems that only arise under different routing inputs.
