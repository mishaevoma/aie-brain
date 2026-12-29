---
type: source
title: "Multi-Actor Generative Artificial Intelligence as a Game Engine"
author: "Alexander Sasha Vezhnevets, Jayd Matyas, Logan Cross, Davide Paglieri, Minsuk Chang, William A. Cunningham, Simon Osindero, William S. Isaac, Joel Z. Leibo"
publisher: "arXiv (Google DeepMind)"
url: https://arxiv.org/abs/2507.08892
published: 2025-07-10
ingested: 2026-12-29
kind: paper
read: full
concepts: [ai-directors]
---

# Multi-Actor Generative Artificial Intelligence as a Game Engine

**In one line:** Build the game master the way you build the characters, as an entity assembled from small components, and decide for each component whether code or a language model does the work.

## What it says

- [demo] The paper explains the design of version 2 of Concordia, DeepMind's open library for worlds of language-model actors. It measures nothing.
- The library borrows the entity and component pattern from engines such as Unity. A player character, a company or a court can all be entities. So is the game master.
- A component mixes Python with model calls. The designer hard-codes the rules that matter and lets the model improvise the rest, all inside one world.
- An entity answers two calls, observe and act. Many context components may add information, but exactly one component decides the action.
- Three engines set the clock: simultaneous (markets), sequential (dialogue, in an order that is fixed or picked by the game master) and asynchronous (social media).
- An engineer writes and tests components. A designer combines them, starting from ready-made bundles called prefabs, and tunes parameters without new code.
- People come with three aims: fair comparison (Evaluationist), a good story (Dramatist) and a faithful model of real processes (Simulationist). One scenario cannot serve all three equally well. Bending a rule for the story damages a simulation.
- A game master can act as a narrative director by controlling who knows what, for example by telling an antagonist about later events and leaving the protagonist unaware.

## What to do with it

- Split the game master into parts such as rules, inventory, pacing and narration, so that each can be tested, replaced or turned into code.
- Move a duty into code once players depend on its outcome. Leave description to the model.
- Keep one decision point per character per step, however many modules feed it.
- Choose the clock on purpose: turn order, parallel turns and free timing are different products.
- Name the primary aim (fair, dramatic or realistic) before you write rules for disputes.

## Terms

- **entity** — a named container whose behaviour comes only from its components.
- **component** — a reusable module of data and logic, in code, model calls or both.
- **game master** — the entity that produces everything the players do not decide themselves.
- **prefab** — a ready-made set of components to copy and adjust.

## Caveats

- A position paper by the library's authors. Claims about scale and speed of iteration carry no numbers.
- Real-time play with people, latency and cost are not covered.
- The first [Concordia paper](https://arxiv.org/abs/2312.03664) (December 2023) has more mechanics: money and possessions tracked in Python, a private slice of the state for each player, and a warning that running turns at the same time often causes inconsistencies.
- Date is arXiv version 1, the only version.
