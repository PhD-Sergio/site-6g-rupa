---
title: "What 6G-RUPA is, and what it changes in a mobile network"
description: "Phones have reached the internet through the same kind of tunnel since 3G. 6G-RUPA swaps the tunnels for one kind of layer that you can repeat at any size, from a campus to a group of operators."
date: 2026-12-15T00:00:00+01:00
categories:
    - "Article"
tags:
    - "6G-RUPA"
    - "RINA"
    - "GTP-U"
    - "User plane"
    - "Network of networks"
---

A mobile network has two halves. The control plane decides who can connect and on what terms. The user plane carries the traffic: your video call, your messages, this page. The control plane was redesigned for 5G. The user plane still runs on GTP-U, a tunnelling protocol that was already there when 3G launched in 2001.

The 2024 position paper asks whether that protocol can do what people expect from 6G, concludes that it can't, and proposes a replacement called 6G-RUPA, the 6G Recursive User Plane Architecture. It's a design paper, so there are arguments and diagrams in it and no measurements. Those came later, and I link to them at the end.

## The trouble with tunnels

When your phone connects, the network builds a tunnel for it between the base station and a gateway in the core, the User Plane Function (UPF). Everything you send goes through that tunnel. The paper finds three problems with the arrangement.

The first is memory. Every tunnel has to be remembered by the boxes at its ends, and a phone may need several, so the tables grow with the number of phones.

The second is movement. A tunnel ends at a particular base station. Walk to the next one and the network has to rebuild it.

The third is that there's only one layer of it. GTP-U is the same everywhere, whether the network covers a country or a factory floor, and the only way to join two networks is roaming. Roaming was designed for national operators that sign contracts with each other. 6G talks about a "network of networks" made of campuses, satellites, vehicles and small private sites that come and go, and a contract for every pair doesn't stretch that far.

## One layer, repeated

6G-RUPA starts from an idea in the Recursive InterNetwork Architecture (RINA): networking is programs talking to each other, and a layer is whatever lets them do it over some distance. A layer over one radio link and a layer over a continent do the same jobs. They address, forward, control errors and keep senders from going too fast. They differ in how far they reach and how they're tuned.

So 6G-RUPA has one kind of layer and lets you stack as many as you need. An operator runs one across its own network. If several operators want to work together, they add another on top that covers all of them.

{{< diagram src="images/layers.svg" alt="Two drawings of a phone roaming from operator B back to its home operator A. In 5G the path is a chain of three tunnels joined end to end. In 6G-RUPA each operator has its own layer and a federation layer runs above both, from the phone to the home gateway." caption="A phone visiting operator B, with its traffic going out through its home operator A. Simplified from Figure 7 of the paper." >}}

The federation layer doesn't need to know what's underneath. Operator B could be a satellite constellation with its own way of routing, and nothing above it would change. Two federations can also run side by side, for example one tuned for extended reality and another for industrial control.

With a single layer in the stack, 6G-RUPA does the same job as today's user plane. That's why the paper calls it a superset of what 3GPP specifies.

## The same protocol with different settings

Every layer runs the same protocol, EFCP (Error and Flow Control Protocol). Its machinery is fixed and its behaviour is set by policies, which each network chooses. A small private network can use 16-bit addresses where IP would spend 32. One layer can retransmit whatever gets lost, and another can let it go because the application would rather have fresh data than complete data.

Virtual circuits, which is what a GTP-U tunnel is, become one of those choices. You can still have one where the traffic needs it. The rest is forwarded like ordinary packets, with nothing stored per phone along the way.

## Names that stay, addresses that move

In 6G-RUPA an application has a name, and the name never changes. A device also has an address, which says where it's attached right now, the way a postal code says where a house is.

Addresses that follow the map can be grouped. A router can hold one entry for "everything behind this base station" and skip the list of phones. And when a phone moves, it takes an address that fits the new place. Its conversations are tied to names, so they carry on.

Most of what we've done since 2024 comes out of those two paragraphs.

## What the paper doesn't show

The title says "energy-efficient", and that deserves a caveat. The argument is that smaller tables need less of the power-hungry memory that fast routers use. It's reasonable, and others have modelled that memory's power draw growing with the number of rows, but we haven't measured a saving in 6G-RUPA.

The paper also sketches how the design would look in a federation and in a satellite network without testing either. Later work picked up most of the threads:

- [How much memory the core saves](/learn/5g-core-grows-with-its-users/), on simulated national networks.
- [Routing inside a satellite constellation](/learn/satellites-that-route-by-arithmetic/).
- [What a move costs](/learn/every-move-is-one-address-change/), from a handover to a change of operator.
- [GUPF](/learn/gupf-under-a-real-5g-core/), the version that runs on real machines.

For the layers themselves, [follow a ping through them](/learn/follow-a-ping-through-the-layers/) one box at a time.
