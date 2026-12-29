---
type: source
title: "Steering Behaviors For Autonomous Characters"
author: "Craig W. Reynolds"
publisher: "Sony Computer Entertainment America, Game Developers Conference 1999"
url: https://www.red3d.com/cwr/steer/gdc99/
published: 1999-03-19
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-movement-and-sensing]
---

# Steering Behaviors For Autonomous Characters

**In one line:** Put a small reactive steering layer between deciding and moving: each rule returns one force per step, and a few rules combined give pursuit, path following and flocks.

## What it says

- **Three layers.** Action selection sets goals, steering turns them into a direction, locomotion moves the body. Replace the body and the steering stays, apart from tuning.
- **Body model.** A point mass with a maximum force and a maximum speed. Each step the capped force changes the velocity, and the velocity moves the position.
- **Aim ahead.** Pursuit steers to where the target will be if it does not turn. That guess is often wrong, but it is used for only about 1/30 of a second before the next one. The prediction time grows with distance.
- **Act only when needed.** Obstacle avoidance reacts only to obstacles directly ahead. Path following corrects only when the predicted position leaves a tube around the path. Otherwise both return nothing.
- **Details that matter.** Arrival slows down inside a set distance, where plain seeking would overshoot and turn back. Wander nudges the previous direction, because a new random force every frame looks twitchy.
- **Flocking.** Separation, cohesion and alignment, each computed over nearby neighbours. Nine numbers control it: a weight, a distance and an angle for each rule. For better control, normalise the three forces before weighting them.
- **Combining.** A weighted sum often works well, but it computes everything and rules can cancel each other at the wrong moment. Alternatives are a strict priority order, a priority order with random skips, or one rule per frame, blended by momentum.
- **Use.** The techniques come from twelve years of projects at several companies. A system in Dungeon Keeper 2 was partly inspired by an early draft [shipped].

## What to do with it

- Let the slow layer, whether a planner or a language model, choose a behaviour and a target. Let steering run on every tick.
- Use these rules as they are for flocks, animals, swarms and background movement.
- Give collision avoidance priority instead of adding it to the sum.
- Return "no correction" when nothing is wrong. It is cheaper and looks calmer.

## Terms

- **steering** — the layer that turns a goal into a desired force or direction at each step.
- **locomotion** — the layer that turns that signal into motion of a particular body.
- **boids** — the author's 1987 flocking model, built from separation, cohesion and alignment.

## Caveats

- No timings. The point mass cannot skid and can turn on the spot, as the paper says.
- Later practice disagrees on summed forces for single characters: F1 2011 ([described in 2015](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter18_Context_Steering_Behavior-Driven_Steering_at_the_Macro_Scale.pdf)) and [Havok's 2026 survey](2026-03-12-havok-character-navigation.md) score candidate directions instead and keep sums for flocks.
- Two traps in the printed formulas: the seek example subtracts in the opposite order to its own description, while the arrival example is right; and the motion update has no time step, so values tuned at one tick rate do not carry over.
- Read from the Internet Archive copy. Figures were not viewed and the reference list was only sampled.
- Dated by the paper's revision history: presented on 19 March 1999, web version edited until May.
