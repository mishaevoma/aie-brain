---
type: source
title: "Technical Challenges of Deploying Reinforcement Learning Agents for Game Testing in AAA Games"
author: "Jonas Gillberg, Joakim Bergdahl, Alessandro Sestini, Andrew Eakins, Linus Gisslén"
publisher: "Electronic Arts and SEED; IEEE Conference on Games 2023, arXiv"
url: https://arxiv.org/abs/2307.11105
published: 2023-07-19
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation]
---

# Technical Challenges of Deploying Reinforcement Learning Agents for Game Testing in AAA Games

**In one line:** Keep the scripted test bot in charge of goals and give a small learned policy only the controls that scripts cannot handle, such as flying a helicopter whose handling keeps changing.

## What it says

- **The need.** Battlefield V had 601 features to test, about 0.5 million hours by hand, or roughly 300 work-years.
- **The base.** EA's in-house AutoPlayers system drives a character through the player's own controls. Testers script objectives such as Move, Defend, Interact or Seek And Destroy, with settings like passive or invincible; lower layers handle paths, aiming and movement.
- **Where scripts failed.** Helicopters in Battlefield 2042 were hard to fly even for expert humans during pre-production, and flight parameters kept changing. Zero-gravity sections in Dead Space (2023) add six degrees of freedom and inertia.
- **The integration.** Only the locomotion code was replaced. A bot walks with the script and switches to the learned policy when it takes the pilot seat. Waypoints still come from AutoPlayers.
- **Three training grounds:** a Unity prototype for tuning, a stripped-down test range in the real engine, then the production level.
- **Scale.** 250 agents over 5 game servers in Battlefield 2042, but only 7 agents in the single-player Dead Space.
- **Model.** PPO was preferred to the more sample-efficient SAC because it was more stable. Inputs are numeric state, not images. Models hold 1,000 to 1,000,000 parameters and run inside the game through ONNX. Test automation allows under 100 microseconds per decision.
- **What went wrong.** Running the simulation faster than real time made parked helicopters fall through the ground. Imitation learning stalled because demonstrations were hard to record and went stale with each change to the game.
- **Verdict.** Possible, although difficult. The capability did reach the quality verification testers. [shipped internally]

## What to do with it

- Build the scripted bot first, and add learning only to the part that fails.
- Train in a reduced scene that keeps the real physics and drops everything else.
- Branch from the most stable build, and take updates only once training works.
- Test the training pipeline continuously. Plan to retrain whenever the game changes.
- Check that every reward has an observation that explains it.

## Terms

- **AutoPlayers** — EA's scripted bot system for automated testing.
- **objective** — a high-level goal given to a scripted bot.
- **test range** — a simplified level inside the production engine, used for training.

## Caveats

- No results table: the paper gives no bug counts, coverage, training time or comparison with the scripted controller. It is an experience report by the team that built the system.
- The model description does not add up: it gives an input size of 87 for three stacked observations of size 24.
- Later work on language-model testers addresses game logic, not this kind of continuous control.
- Dated by arXiv version 1.
