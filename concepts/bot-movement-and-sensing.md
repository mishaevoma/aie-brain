---
type: concept
title: "Bot movement and sensing"
updated: 2026-12-29
reviewed: 2026-12-29
status: settled
---

# Bot movement and sensing

**Definition:** The layer of ordinary code that turns a chosen goal into motion on every tick, and that limits what a bot may notice. It sits below every planner and every model.

## Why it matters

The classic split has three layers: choose an action, steer, move the body. [Steering behaviors, Mar 1999](../sources/1999-03-19-reynolds-steering-behaviors.md) This brain's reading: only the last two need every tick. A language model can pick a destination, but it is too slow to steer around something that moves.

Moving is the cheap part. On a small game server built with Colyseus, 50 walking bots took 0.3 to 0.4 ms per tick. About 45 bots that fought 66 monsters used up the whole *tick budget* of 50 ms, on monster AI and hit resolution. [Colyseus load test, Jul 2026](../sources/2026-07-25-costanzo-colyseus-load-test.md)

## What to do

**Find a way**

- Search on a navigation mesh. Try a straight line first, refuse goals that lie in an unconnected part, and aim again inside the found corridor on every tick. [Navigation practices, Mar 2026](../sources/2026-03-12-havok-character-navigation.md)
- When the world changes, rebuild only the tiles that were touched, with a cap per frame. In the developers' benchmark for the game engine GDevelop, with ten moving boxes, the slowest frame fell from 480–490 ms to 3.6–4.0 ms. [Navmesh tiles, Nov 2026](../sources/2026-11-23-gdevelop-navmesh-tiles.md)
- In a block world that players rebuild, treat path search as the scarce resource. Hytale keeps it off as much as possible, and at the start of early access its characters did not jump gaps in a chase. [Hytale, Feb 2026](../sources/2026-02-11-hytale-npc-rundown.md)
- Put danger and control into one coarse shared map, and let every bot's position query read it. [Paragon bots, Jun 2017](../sources/2017-06-21-zielinski-paragon-bots.md)

**Get past each other**

- Start with plain velocity avoidance, a few neighbours per update, and a rank that decides who gives way. In Horizon Zero Dawn this cost about 60 µs per robot in dense scenes on a PlayStation 4. [Horizon, Dec 2021](../sources/2021-12-16-ros-horizon-obstacle-avoidance.md)
- Define what happens when no free direction exists: stop, then push through. [Horizon, Dec 2021](../sources/2021-12-16-ros-horizon-obstacle-avoidance.md) Detect a jam by lack of progress, and shrink the character's radius until it clears. [Navigation practices, Mar 2026](../sources/2026-03-12-havok-character-navigation.md)
- For fast vehicles, draft several paths for the next seconds, drive each in a cheap copy of the real physics, and keep the best. [Driver San Francisco, Jun 2017](../sources/2017-06-21-jenner-driver-vehicle-ai.md)

**Limit the senses**

- Let evidence fill a meter instead of flipping a switch, and show the meter. A hidden delay looks like a fault. [Blacklist, Apr 2015](../sources/2015-04-17-walsh-blacklist-perception.md)
- Measure sound along doors and openings, not through walls, and weaken the hearing of distant characters that the player cannot see. [Blacklist, Apr 2015](../sources/2015-04-17-walsh-blacklist-perception.md)

**Set the budget first**

- Cap the number of fully simulated characters and rank all others below it, with a margin against flicker. Kingdom Come: Deliverance 2 shows up to 70 characters close by, runs the full AI for up to 400 more at a middle level, and keeps the rest as positions on a path. By the studio's own figure a city of 1,400 runs at 60 FPS; the hardware is not stated. [Thousands of NPCs, Mar 2026](../sources/2026-03-10-warhorse-thousands-of-npcs.md)
- Count bots by what they do. Set player and bot limits per map from a load test that includes the expensive behaviour. [Colyseus load test, Jul 2026](../sources/2026-07-25-costanzo-colyseus-load-test.md)
- Report the slowest frame, not the median. One engine's median looked fine while the game froze once per second. [Navmesh tiles, Nov 2026](../sources/2026-11-23-gdevelop-navmesh-tiles.md)

## Where sources disagree

- **Adding up steering forces.** The original paper combines rules by weight and warns that they can cancel each other. [Steering behaviors, Mar 1999](../sources/1999-03-19-reynolds-steering-behaviors.md) A navigation vendor's talk now recommends sums for flocks and swarms, and scored candidate directions for single characters. [Navigation practices, Mar 2026](../sources/2026-03-12-havok-character-navigation.md)
- **Avoidance for people.** Velocity methods are still the standard. [Navigation practices, Mar 2026](../sources/2026-03-12-havok-character-navigation.md) The team that shipped them for robots found that human crowds looked wrong with the same method, and was researching machine learning that imitates real people. [Horizon, Dec 2021](../sources/2021-12-16-ros-horizon-obstacle-avoidance.md)

This brain's reading for worlds with many players: distance to "the player" becomes distance to the nearest one, and one crowded spot can hold everybody. Set the cap on fully simulated bots for the whole world, not per person.

## Related

[Classical game AI](classical-game-ai.md) · [Embodied control](embodied-control.md) · [Agents in real time](real-time-agents.md) · [Worlds open to agents](worlds-open-to-agents.md)
