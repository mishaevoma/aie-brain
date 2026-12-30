---
type: source
title: "Augmenting Game AI with Deep Reinforcement Learning"
author: "Alessandro Sestini, Joakim Bergdahl, Amir Baghi, Jean-Philippe Barrette-LaPierre, Florian Fuchs, Linus Gisslén"
publisher: "Electronic Arts, arXiv"
url: https://arxiv.org/abs/2606.20210
published: 2026-06-18
ingested: 2026-12-29
kind: paper
read: full
concepts: [learned-game-agents]
---

# Augmenting Game AI with Deep Reinforcement Learning

**In one line:** in production, let a learned policy replace one badly behaved part of a scripted system, inside a fixed time budget, with retraining that finishes overnight.

## What it says

- **Position.** Learned agents should complement state machines, behaviour trees and planners. Developers often see a fully learned system as worse, because modules give them control. Superhuman play is not the goal.
- **Seven requirements.** Short training time, controllability, modularity, maintainability, bug fixing, authenticity, and a runtime budget.
- **Case 1, EA SPORTS FC 25 goalkeeper.** A policy replaces only the positioning state of a larger state machine.
  - The budget is 200 µs per call, including reading observations and returning the action. A network of about 300,000 parameters takes 170 µs on the weakest configuration tested.
  - Five copies of the real game on one RTX 4090 machine give only about 120 samples per second. Offline data, staged scenarios and more updates per sample cut training from between two and four days to about 12 hours.
  - Fixing an exploit by fine-tuning takes 2 to 4 hours. Repeated fixes raise the risk that earlier behaviour is forgotten.
  - The save ratio rose 10%, and playtesters found the keeper more believable.
- **Case 2, Battlefield 6 soldiers (experiment).** A policy replaces the movement leaf of a behaviour tree. It trains in about 2 hours with up to 240 agents, headless.
  - Collecting observations costs more than running the network: 24 ray casts take about 27 µs, a 50×50 map built from navigation data about 14 µs.
  - In a one-on-one test it won 11 of 20 episodes against the scripted bot. Strength was similar; movement looked more natural.
- **Still open.** Authoring tools for designers, fine-tuning without forgetting, cheap 3D perception, switching policies in a tree, and evaluating behaviour.

## What to do with it

- Start from a complaint about one scripted behaviour.
- Write the time budget first and count observation gathering in it.
- Reuse data the engine already has before adding sensors.
- Allow one night for full training and a few hours for a fix.
- Keep one small policy per task, so that a fix stays local.
- Measure samples per second before choosing an algorithm.

## Terms

- **leaf node** — the part of a behaviour tree that performs an action; here the slot a policy fills.
- **update-to-data ratio** — how many learning steps are taken per new sample.
- **occupancy map** — a small top-down grid around the agent that marks terrain, obstacles and target.

## Caveats

- The authors work for the owner of both games. The paper calls them testbeds and does not claim that the Battlefield policy shipped. EA says [elsewhere](https://www.ea.com/news/fc-26-goalkeepers) that the goalkeeper went into FC 26.
- It does not say whether the 10% is relative or in points. In the [companion paper](https://arxiv.org/abs/2510.23216) the save rate was 54.12% against 48.27%, over 400 games played by one experienced person.
- Twenty episodes is a small test. No cost is given.
- It argues for training in the real game, not a simplified simulator. RLGym bot makers do the opposite.
