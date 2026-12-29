---
type: source
title: "Load Testing a Colyseus MMO Server: The 50ms Tick Budget"
author: "Tony Costanzo"
publisher: "Tech Hive Labs"
url: https://www.techhivelabs.net/blog/game-server-scaling
published: 2026-07-25
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing]
---

# Load testing a Colyseus MMO server: the 50 ms tick budget

**In one line:** Fifty bots that walk cost a small browser game's server under half a millisecond per tick; about 45 bots that fight used up the whole budget, so a load test without the expensive behaviour is misleading.

## What it says

- **The set-up.** An online game with Phaser in the browser and Colyseus on Node.js, both in TypeScript. The world steps 20 times a second, so each tick has 50 ms, and all rooms in one process share one processor core.
- **Walking.** 50 bots with random movement: 0.3 to 0.4 ms per tick at the 99th percentile.
- **Fighting.** About 45 bots against 66 monsters: 50 to 65 ms. That is roughly 150 times more per tick. New players could no longer join, and the planned steps to 100 and 200 bots were never reached.
- **Where the time went.** The event loop itself stayed near 7 ms. The cost was monster AI and hit resolution inside the tick, not input and output.
- **A measuring fault.** The first latency probe sampled every 20 ms and so reported about 20 ms on an idle server. It also counts monsters now, so that a fight which silently failed to start cannot look cheap.
- **What the number became.** A default cap of 50 players for any public map with combat, 200 for the social hub, and 10 for mine floors. A new map gets the safe default without anybody thinking about it.
- **The scarce resource** was processor speed per core. By memory the machine could hold about 250 rooms, by processor about ten.

## What to do with it

- Make load bots do the most expensive thing players do, at the density of a bad evening.
- Check that the test itself is awake: count the activity it is meant to cause.
- Turn the measured limit into a default in shared code, and let special maps override it.
- Budget bots by what they are doing, not by how many there are.
- Buy fast cores that nobody else shares. A borrowed core shows up as jerky movement.

## Terms

- **tick budget** — the time one simulation step may take before the world falls behind.

## Caveats

- One developer, one old server processor (a Xeon D-1540), one worst case with everyone at the same spot. The author says real play should allow more.
- Figures for other processors in the post are scaled estimates, not measurements.
- The bots have no model behind them. Language-model calls would add traffic and memory, not tick time, if they run outside the loop. (This note's inference.)
- The game had no players when the post was written.
