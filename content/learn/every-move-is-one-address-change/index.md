---
title: "Every move is one address change"
description: "In 5G, walking past a base station, crossing a region and roaming abroad are three different procedures. In 6G-RUPA they're the same small one. We simulated both on 27 national topologies to see what that saves."
date: 2026-12-15T00:20:00+01:00
categories:
    - "Article"
tags:
    - "6G-RUPA"
    - "5G"
    - "Mobility"
    - "Handover"
    - "Roaming"
    - "PLMN-GraphSim"
---

You're on a video call on a train. Every few minutes the phone lets go of one base station and takes the next, and the call doesn't drop. 5G is good at this. It manages it by keeping your address fixed and rewriting rules inside the network so that packets sent to that address find you in the new place.

The paper asks what all that rewriting adds up to when a whole country is on the move, and whether letting the address change would be cheaper.

## Four sizes of move

We sort moves by how far they take you, and call that the depth.

| Depth | You leave | In 5G | In 6G-RUPA |
| --- | --- | --- | --- |
| 1 | a base station | Repoint the tunnel to the new base station | Take a new address |
| 2 | the area of an intermediate gateway (I-UPF) | Set up a new gateway, repoint the main one, remove the old one | Take a new address |
| 3 | the region of your main gateway (the anchor) | Keep the old anchor and a longer path, or get a new anchor and lose your IP address | Take a new address |
| 4 | your operator | Usually register again and open a new session, which cuts your connections | Join the new operator's layer and take a new address |

## How an address can change without cutting the call

On today's internet, changing your address in the middle of a call normally ends the call, because the connection is tied to the address. 6G-RUPA keeps the two apart. Connections belong to endpoints with stable names, and the address says only where you're attached, like a postal code.

So when you move you get an address from the new base station's block, tell the far end of each of your connections, and drop the old address once they've confirmed. For a moment you hold both, and traffic keeps arriving on the old one.

{{< diagram src="images/move.svg" alt="A phone moves from base station A to base station B. Its address changes from 1.1.7 to 1.2.4. The router in the core holds two entries, one per base station, which don't change. The phone sends an address update to the gateway at the far end of its flow." caption="A move in 6G-RUPA. The router in the middle has one entry per base station, and those entries were there before the phone arrived. The update is drawn apart to make it visible; it travels along the same path as the traffic." >}}

The routers in between don't find out. Their tables say "everything starting with 1.2 goes to base station B", and that's still true. The paper turns this into a proposition with a proof: if the core forwards on blocks of addresses announced in advance, a move writes nothing per phone in the core, and the number of messages doesn't depend on how far you went.

Protocols such as HIP, ILNP and LISP also separate who you are from where you are. They do it over one worldwide address space, so every move has to reach a global directory or everyone you're talking to. In 6G-RUPA each layer has its own addresses, and a move stays inside the smallest layer that covers it.

## A country on the move

To put numbers on the 5G side we used [PLMN-GraphSim](https://github.com/Fundacio-i2CAT/PLMN-GraphSim), our open-source simulator. We built 27 topologies from the public base-station sites of 19 operators in six countries (Spain, Portugal, France, Canada, the US and Mexico), placed people where the census says they live, and let them move for 20 minutes: 70 % walking, 20 % at city speed and 10 % on the highway.

In 5G, we estimate between 29,000 and one million rule rewrites per second, depending on the topology. The highest is in the US. The busiest single gateway takes up to 181,000 of them every second. In 6G-RUPA the count is zero. That's a consequence of the design, so the simulation didn't discover it.

Most moves are short. Between 1 and 22 % of them also change the intermediate gateway, and the share goes up as each gateway's area gets smaller. Putting gateways closer to users, as edge computing asks for, therefore makes the average 5G move more expensive.

The phone and the network also have to exchange messages. Counting those that core functions send or receive, for a phone with one session:

| Depth | 5G | 6G-RUPA |
| --- | --- | --- |
| 1 | 6 | 4 |
| 2 | 10 | 4 |
| 3 | 10 | 4 |
| 4 | at least 19, and connections break | at least 12, and connections continue |

## Crossing to another operator

Changing operator mostly happens at borders today. If operators pooled their coverage it would happen on the way to work.

We simulated that too, with two federations that grow one operator at a time: Spain, Portugal and France, and the US, Canada and Mexico. Up to three members there's one operator per country and people only switch at borders. When the fourth joins, one country has two operators to choose from, and the number of crossings jumps by two orders of magnitude.

If every crossing means registering again, up to 2.81 billion sessions break in a single North American run. In 6G-RUPA none do, because the operators share a layer above their own networks and a crossing is an address change in that layer. A satellite constellation can join in the same way, as one more member.

## How far to trust this

These are simulations, and some of the inputs are our guesses. The base-station sites and the population are real public data. Operators don't publish where their gateways are, so we placed them with a clustering algorithm. The movement is synthetic, and each simulated person stands for a thousand subscribers.

The low message counts for 6G-RUPA assume that the phone and the base station speak it natively. It can also run behind an unmodified 5G core through an adapter. The core's tables still stay free of per-phone entries that way, but each move then pays for the 5G signalling and for its own.

We didn't model lossy radio or the size of the messages. [GUPF](/learn/gupf-under-a-real-5g-core/), our prototype, is where we measure bytes, and there a short move isn't always cheaper than in 5G.

The [simulation data](https://doi.org/10.5281/zenodo.23393104) has the seeds and commands to run everything again.
