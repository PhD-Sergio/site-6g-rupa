---
title: "GUPF: 6G-RUPA running under a real 5G core"
description: "We built the 6G-RUPA user plane in the Linux kernel and plugged it into two open-source 5G cores without changing a line of their code. What worked, how fast it goes, and what's still missing."
date: 2026-12-15T00:30:00+01:00
categories:
    - "Article"
tags:
    - "6G-RUPA"
    - "GUPF"
    - "5G"
    - "Prototype"
    - "Linux"
    - "IRATI"
---

Our papers so far have made their case with models and simulators. Those can tell you how many entries a table needs. They can't tell you whether a TCP connection survives a handover, or how many gigabits get through. For that you need something that forwards packets.

GUPF, short for Generalized User Plane Function, is that something. It runs in the Linux kernel, on top of [IRATI](https://github.com/IRATI/stack), an open-source RINA implementation, and it takes the place of the 5G gateway called the UPF.

## Plugging it into a 5G core

A 5G core tells its UPFs what to do over an interface called N4, using a protocol called PFCP. If GUPF understands those messages, the core doesn't need to know that anything has changed.

We took the UPF from free5GC, kept the part that talks to the core, and replaced the part that moves packets. The core still asks for a session, and our driver turns the request into a 6G-RUPA flow.

{{< diagram src="images/architecture.svg" alt="An unmodified 5G core, free5GC or Open5GS, sends PFCP messages over N4 to the egress gateway. Traffic goes from the phone to a base station, an interior GUPF, the egress GUPF and the internet. The interior GUPF holds two routes, one per base station." caption="The boxes in teal run GUPF. The 5G core above is the stock software." >}}

This works with free5GC and Open5GS, with no changes to either. Sessions are set up, modified, handed over and released with live traffic running.

The phone and the base station do change. Both have to run GUPF too, since the flow goes all the way from the phone to the gateway and there's no tunnel in between.

## The middle of the network forgets about phones

Each base station owns a block of addresses and gives one to every phone that attaches. The GUPF in the middle has a route per block. In our test it held 3 entries with no phones attached, and 3 entries with 116. A free5GC UPF in the same position had 384 rules with 48 phones.

When a phone moves, it takes an address from the new base station and tells the gateway at the far end. The tables in the core got no writes in any of the moves we checked.

The gateway at the edge still keeps a record for each session, as it does in 5G.

## What a move costs

| Move to another | GUPF | 5G |
| --- | --- | --- |
| base station | 5.2 kB | 4.3 kB (direct handover), 10.7 kB (through the core) |
| intermediate gateway | 5.2 kB | at least 4.2 kB |
| anchor gateway | 5.2 kB | at least 77 kB, with a new IP address |
| operator | 9.1 kB | 32.6 kB (local breakout), 44.2 kB (home routed) |

On the shortest move, 5G's direct handover sends slightly less than we do. GUPF costs the same whichever gateway you leave, so the gap opens on the longer ones. Most of those 5.2 kB also stay between the phone and the new base station, and only 1.6 kB go through the core.

## Do connections survive?

With two radios, so that the phone reaches the new base station before it leaves the old one, we sent 72 million test packets across moves and lost none.

Most phones have one radio and go silent for a moment in between. There the old base station holds the packets and forwards them once the phone shows up on the other side. Over 160 runs on our Intel servers that lost 0 packets out of 66.6 million. On an AMD server, 7 runs out of 18 lost a single packet each. Over a real 5G radio stack pushed close to its limit, hundreds were still lost, because the held packets have to squeeze through the same air as the new ones.

## How fast it goes

On four virtual machines in a row, with the network card's batching features off, one upload stream on Intel reached:

| | Gb/s |
| --- | --- |
| GUPF | 6.77 |
| Plain Linux forwarding, no tunnel | 4.62 |
| Software GTP-U, three implementations | 4.15 to 4.44 |

Across all our direct comparisons with software GTP-U, GUPF won 35 of 36 and tied one.

Some of that speed is bought. GUPF spreads the work over two processor cores and keeps about 1.8 of them busy, where plain Linux uses 1.3. With eight streams plain Linux is ahead. With the batching features on it reaches 26.6 Gb/s and GUPF stays at 6.8, because it doesn't support them yet.

## Networks on top of networks

The last experiment stacks the layers three high. A phone starts in a private venue inside a mobile operator, walks out to the operator's own cells, switches to a satellite constellation, changes satellite, and then moves to a second constellation. The satellites are virtual machines with the delay added artificially.

The phone kept one session through all five moves. The moves inside a network sent nothing to the layers above it. In the ten runs that completed, every one of the 4,350 pings was answered. One more run failed: the phone took longer than the 8 seconds we allow to join the second constellation.

## What it isn't yet

GUPF is a research prototype, tested in virtual machines in our lab, and these results haven't been peer reviewed. Several things a real UPF does are incomplete: it records rate limits without enforcing them, it doesn't buffer packets for a phone that's asleep, and its usage reports cover only part of the standard. A phone that joins is checked against the core's list of active sessions, where a real network would also need cryptographic proof.

The [GUPF site](https://gupf.6grupa.com) has the [longer explanation](https://gupf.6grupa.com/how-it-works/) and a page for [each experiment](https://gupf.6grupa.com/experiments/).
