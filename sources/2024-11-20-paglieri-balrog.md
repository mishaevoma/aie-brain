---
type: source
title: "BALROG: Benchmarking Agentic LLM and VLM Reasoning On Games"
author: "Davide Paglieri, Bartłomiej Cupiał, Samuel Coward, Ulyana Piterbarg, Maciej Wołczyk, Akbir Khan, Eduardo Pignatelli, Łukasz Kuciński, Lerrel Pinto, Rob Fergus, Jakob Nicolaus Foerster, Jack Parker-Holder, Tim Rocktäschel"
publisher: "University College London, IDEAS NCBR, Anthropic and others; ICLR 2025, arXiv"
url: https://arxiv.org/abs/2411.13543
published: 2024-11-20
ingested: 2026-12-29
kind: paper
read: partial
concepts: [world-perception]
---

# BALROG: Benchmarking Agentic LLM and VLM Reasoning On Games

**In one line:** For most models of 2024, adding a picture of the game to a text description made play worse or left it about the same, and knowing a rule did not mean acting on it.

## What it says

- **Set-up.** Six existing game environments: BabyAI, Crafter, TextWorld, Baba Is AI, MiniHack and NetHack. Levels are procedurally generated, so a memorised solution is of little use. Models play with a plain prompt and no examples.
- **Observation.** Every step gives a description in words, such as a wall five steps ahead. MiniHack and NetHack add a map drawn in ASCII. The vision condition adds one image of the current moment on top of that text. The history holds 16 observations.
- **Invalid actions.** The environment tells the model that the action was invalid and carries out a default action, so play continues and the error is logged.
- **Text alone against text plus image (average progress on the five games that have pictures, %).** Claude 3.5 Sonnet 30.76 and 35.48. Gemini 1.5 Pro 25.20 and 25.76. GPT-4o 30.95 and 22.56. Llama 3.2 90B 30.52 and 20.99. Llama 3.2 11B 18.86 and 8.43. GPT-4o-mini 18.38 and 15.36. Gemini 1.5 Flash 17.56 and 14.94. Five of seven fell.
- **Hardest game.** The best NetHack result was 1.57% average progress, by o1-preview.
- **Knowing without doing.** Asked separately, models say that rotten food in NetHack can kill. In play they eat it and die.
- **Exploration.** Agents return to rooms they have already searched and miss whole areas.
- **Cost of examples.** One recorded NetHack game can need more than 700,000 input tokens, so the authors did not test learning from full demonstrations.

## What to do with it

- Compare text, image and both on your own scenes and your own model before you choose. The sign of the effect differed between models here.
- Put a rule that matters into the action layer. Block or confirm the fatal action, since the model may know the rule and still break it.
- Keep the list of visited and unvisited places in code.
- Answer every invalid action with a reason and a safe default.

## Terms

- **knowing-doing gap** — the model states a rule correctly when asked and breaks it while acting.
- **progress score** — 0 to 100 per task: pass or fail in some environments, partial credit in others.

## Caveats

- Models are from 2024. For newer models the picture result has moved: see [VISTA](2026-10-01-han-vista-visual-harness.md) (October 2026), where images matched or beat a text grid at far lower token cost.
- There is no image-only condition, so the paper does not compare vision with text directly.
- The text averages above are this note's own, from the per-game tables in the appendix. The paper's overall text averages include TextWorld, which has no pictures, so they cannot be set against its image averages.
- Gemini scored 0% on TextWorld because its API refused the prompts, which lowers its published text average.
- All games wait for the player, so nothing here measures speed.
- The main text (10 pages) of version 2 was read, and the per-game tables of the appendix. Dated by arXiv version 1.
