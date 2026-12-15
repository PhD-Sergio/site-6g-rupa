---
title: "Satellites that find the way by arithmetic"
description: "In a constellation like Starlink, every satellite needs to know how to reach every other, and they never stop moving. If a satellite's address says where it sits in the pattern, it can work out the next hop and skip the table."
date: 2026-12-15T00:10:00+01:00
categories:
    - "Article"
tags:
    - "6G-RUPA"
    - "LEO"
    - "NTN"
    - "Routing"
    - "Topological addressing"
---

A satellite in low Earth orbit travels at about 28,000 km/h. From the ground, each one stays in view for somewhere between two and eight minutes before another has to take over. In the newer constellations the satellites also talk to each other by laser, so together they make a network of hundreds or thousands of routers, all of them moving.

Internet routing grew up with routers that stay put. Each one keeps a table with a route to every other, and when something changes they tell each other and update their tables. In orbit something is always changing. Our paper in *Computer Networks* tries another way.

## The pattern holds still

The satellites race around the planet, but the pattern they form barely changes. They fly in rings, called orbital planes, evenly spaced around the Earth. In the most common wiring, each satellite has laser links to four neighbours: the one ahead and the one behind in its own plane, and one in the plane on each side. An hour later every satellite is somewhere else and still has the same four neighbours.

So we give each satellite an address that says where it sits in the pattern: which shell, which plane, and which slot in that plane. Plane 12, slot 40 is always beside plane 13, slot 40, wherever the two of them happen to be flying.

## Getting closer at every hop

With addresses like that, a satellite doesn't have to look up a route. It compares the destination's address with those of its four neighbours and passes the packet to whichever one is closest. The next satellite does the same.

{{< diagram src="images/grid.svg" alt="A grid of satellites with five orbital planes across and five slots down. A packet at plane 1, slot 3 is going to plane 4, slot 1. Its neighbours at plane 1 slot 2 and plane 2 slot 3 are four hops away from the destination, the other two are six hops away. The path goes up to slot 1 and then across three planes." caption="Part of a constellation drawn flat. The numbers are hops left to the destination from each neighbour. Both neighbours marked 4 are good moves; the packet goes up first because the planes are closer together near the poles." >}}

It works like finding an address in a city laid out on a grid. You're at 3rd and 10th, you want 7th and 12th, and you don't need a map to know which way to walk. The rings close on themselves, so the arithmetic has to wrap around: in a plane with 72 slots, slot 70 is four steps from slot 2, and not 68.

Counting hops isn't quite enough, though. Planes are far apart over the equator and bunch up towards the poles, so two routes with the same number of hops can differ by a lot of kilometres. The satellite therefore estimates the remaining distance, which it can do with seven numbers that describe the shell, plus a clock. No satellite has to be told where the others are.

## What happens when a satellite breaks

If a link or a satellite fails, "go to the closest neighbour" can walk a packet into a dead end. The satellites near the failure then hold a few exceptions, entries that say "for these destinations, go this way instead". A second rule stops packets from going round in circles.

At realistic failure rates the busiest satellite ends up with between 25 and 474 exceptions, and those can be grouped into 3 to 8 address regions.

## What we found

We tested this in [LEOPath](https://github.com/Fundacio-i2CAT/LEOPath), our open-source simulator, with four constellations (Starlink, OneWeb, Kuiper and Telesat), eleven shells taken from their public filings, and fifteen failure conditions. The comparison is with link-state routing, the family that OSPF belongs to.

| | Link-state routing | Routing by position |
| --- | --- | --- |
| Routes stored per satellite | 351 to 1,584 | one per neighbour, up to four |
| Routes rewritten per satellite, per minute, with nothing broken | 12 to 65 | 0 |
| Path length with nothing broken | the shortest there is | the same on average |
| Path length with failures | the shortest there is | up to 13 % longer |

Both columns use the same addresses for ground stations. With failures, both deliver the same packets.

## Where the cost goes

A ground station takes its address from the satellite above it, so every few minutes it gets a new one. The station has to tell the other end of each of its conversations, and update a directory. The satellites don't take part.

There's also some extra delay, between 7 and 22 ms. At any moment a station can see satellites heading north and others heading south, and in the pattern those two groups are far apart even when they cross overhead. If the two ends of a conversation hang from different groups, the packet goes the long way round. Giving each station a second address, one per group, cuts the extra delay roughly in half.

I think that's a good trade. Ground stations have mains power and someone can drive out to fix them. A satellite runs on batteries every time it passes through the Earth's shadow.

## What we didn't test

The simulator works on geometry. It has no traffic in it, so it says nothing about congestion, and every delay above is the time light takes to cover the distance. Smaller tables should also save power on board, but that needs real hardware to check, and we haven't done it.

In 6G-RUPA all of this is a policy of one layer. The constellation runs it inside its own layer, and the operator's network on the ground routes in its own way. The last experiment with [our prototype](/learn/gupf-under-a-real-5g-core/) puts the two together, with a phone that moves from a mobile operator to one constellation and then to another.

The [evaluation data](https://doi.org/10.5281/zenodo.20744445) is public, and the LEOPath [live demo](https://fundacio-i2cat.github.io/LEOPath/cesium/) runs in the browser.
