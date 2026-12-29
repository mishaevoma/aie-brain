---
type: source
title: "Continual Harness: Online Adaptation for Self-Improving Foundation Agents"
author: "Seth Karten, Joel Zhang, Tersoo Upaa Jr, Ruirong Feng, Wenzhe Li, Chengshuai Shi, Chi Jin, Kiran Vodrahalli"
publisher: "Princeton University, ARISE Foundation and Google DeepMind; arXiv"
url: https://arxiv.org/abs/2605.09998
published: 2026-05-11
ingested: 2026-12-29
kind: paper
read: full
concepts: [harness, skills, tool-design]
---

# Continual Harness: Online Adaptation for Self-Improving Foundation Agents

**In one line:** With the model fixed and only the harness changed, scaffolding that the agent writes for itself cut cost by about 40% for the strongest model and made the weakest one worse.

## What it says

- **Set-up.** Pokémon Red and Emerald, played by Gemini 3 Pro, Flash and Flash-Lite in 24-hour runs with at least three seeds.
- **Bare harness.** The current frame, a text map of the visible tiles taken from emulator memory, eight buttons and a generic prompt. No memory, helpers or skills.
- **Expert harness.** Hand-built helpers, an A* pathfinder, a type chart, a damage calculator and curated objectives.
- **Self-refining harness.** It starts bare. At a fixed interval the same model, acting as Refiner, reads recent play and edits the prompt, helpers, skills and memory. The game is never reset.
- **Strong model.** On Emerald (31 milestones, up to the third gym) Pro reached 100% for a median $130 with self-refinement, against 98% for $215 bare.
- **Weaker models.** Flash reached 80% for $42 in its best variant, against 77% for $30 bare. Flash-Lite reached 20% for $11 bare and only 3 to 13% with every self-refining variant.
- **Create and forget.** In one Emerald phase the agent wrote 99 skills, used 17 and succeeded with 5. Most stored memories were never used.
- **A self-made trap.** In the authors' earlier Yellow Legacy run (August 2025) the agent wrote a menu tool, told its own memory to trust it, and called it in the wrong format. The harness ignored the call without an error. The agent sent the same payload 842 times in a loop of 1,003 turns, about 3.5 hours.

## What to do with it

- Run the bare version beside the full one, with the same model and budget, and report both.
- Let a strong model write its own tools. Give a small model tools that you wrote.
- Make malformed tool calls fail loudly. A silent no-op reads as success.
- Detect repeated identical actions in code and interrupt them.
- Carry proven skills into the next run, and delete those that were never used.

## Terms

- **harness** — in this paper: system prompt, sub-agents, skills and memory.
- **Refiner** — a pass by the same model that edits the harness from recent play.
- **capability floor** — the model strength below which self-written scaffolding does not pay.

## Caveats

- "Bare" is not vision only, because the tile map comes from game memory.
- The distance to the expert harness appears only as a chart of button presses, with no dollar figure.
- The main text says that starting from an inherited harness was better on Red at every milestone. Appendix C says the same variant fell below the bare harness once new helpers displaced the inherited ones.
- An earlier paper from the same group, the [PokéAgent Challenge](https://arxiv.org/abs/2603.15563) (March 2026), found almost no progress without scaffolding. The text map and newer models may explain the difference; that is this note's reading.
- All main results use Google models, and one author works at Google DeepMind. Memorised walkthroughs are not controlled for.
- Dated by arXiv version 1. The appendices were read too.
