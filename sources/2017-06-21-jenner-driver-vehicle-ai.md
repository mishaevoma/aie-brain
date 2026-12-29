---
type: source
title: "Fast Cars, Big City: The AI of Driver San Francisco"
author: "Chris Jenner, Sergio Ocio Barriales"
publisher: "Game AI Pro 3, chapter 17, CRC Press"
url: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter17_The_AI_of_Driver_San_Francisco.pdf
published: 2017-06-21
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing]
---

# Fast Cars, Big City: The AI of Driver San Francisco

**In one line:** Give every car, human or AI, a short predicted path; draft several rough ones, drive each in a cheap copy of the real physics, and keep the best.

## What it says

- **Setting** [shipped]. An open-world driving game for Xbox 360, PS3 and PC that ran at 60 FPS. AI cars used the player's vehicle simulation without extra power or grip and had to corner close to the limits of friction.
- **One shared form.** Every vehicle owns a path for its next couple of seconds. Physics and dead reckoning produce it for the player, looping splines for traffic, and planning for active AI cars. When the player jumps to another car, AI takes over the one left behind.
- **Rolling updates.** New segments are added about once per second, before the old ones run out, so heavy planning can run in parallel over several frames.
- **Tier 1, route.** A* on the road network, split into three areas joined by bridges.
- **Tier 2, rough path.** About 100 m ahead, one node per lane. The five best candidates survive. Costs cover the predicted positions of other cars, turning and driver personality. Corner speed limits are passed backwards along the path.
- **Tier 3, drivable path.** A simplified 2D simulation, steered by the same path-following code as the game, drives each candidate. The run is scored on direction, speed and collisions against a potential field for walls and moving cars, then adjusted and tried again. Three or four rounds are enough, because momentum dominates over a few seconds.
- **Detail levels.** The cheapest cars follow only the route, the next add the rough path, and cars in view near the player get all three tiers. Distant cars can leave the physics engine and are placed on their path. The authors report thousands of vehicles.

## What to do with it

- Store "where this body will be next" in one structure for people and bots, so that prediction, avoidance and takeover read the same thing.
- Keep a small simulator that shares engine and tyre parameters with the real one, and reject plans the vehicle cannot follow.
- Plan in the background and always hold enough path to keep driving while you wait.
- Start the optimiser from several different drafts, because each run finds only a local best.
- Express personality as costs, not as separate logic.

## Terms

- **dead reckoning** — predicting a position by extending the current motion.
- **potential field** — a map whose slope leads towards the goal and away from obstacles.

## Caveats

- No milliseconds and no car count per detail level are given, and the consoles are old.
- The method leans on roads and lanes. Open terrain needs another way to draft candidates.
- This brain's reading: it is close to sampling-based model predictive control, a name the authors do not use. A 2013 chapter in the same series calls predictive control probably overkill for games.
- Dated by the publisher's page for the book. Crossref gives 12 July 2017 for the e-book.
