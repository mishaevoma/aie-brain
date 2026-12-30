---
type: source
title: "State Design Matters: How Representations Shape Dynamic Reasoning in Large Language Models"
author: "Annie Wong, Aske Plaat, Thomas Bäck, Niki van Stein, Anna V. Kononova"
publisher: "Leiden University; arXiv"
url: https://arxiv.org/abs/2602.15858
published: 2026-01-25
ingested: 2026-12-29
kind: paper
read: partial
concepts: [context-engineering, world-perception]
---

# State Design Matters: How Representations Shape Dynamic Reasoning in Large Language Models

**In one line:** For small and mid-sized open models, plain sentences are the safest way to describe a changing world, a short summary beats the full history more often than not, and a picture added on top rarely helps.

## What it says

- **Test (research).** Eight open models from 3.8B to 70B play three small worlds: a disk puzzle, a messenger who must avoid an enemy, and five errands on a grid. Only the way the state is written changes.
- **Sentences against structure.** Sentences are the most robust form. On the disk puzzle JSON-like dictionaries moved DeepSeek-R1-14B from 0.33 to 0.45, which is not marked significant, and hurt Llama 3.3 70B badly (0.67 to 0.27). Number matrices are the least reliable: models read a filler value as an object.
- **Raw coordinates.** Tried on seven models as messenger. Most scores hardly changed, the largest drop was from 0.58 to 0.44 (DeepSeek-R1-14B), and none is marked significant. Reading the runs, the authors saw agents move away from the goal. "A bird two steps west" was easier for them.
- **Summary against history.** A rolling summary of at most 25 tokens raised the average score of seven of eight models on the puzzle and of four of eight as messenger. It fails when it leaves out distances and results, or claims a step that never happened.
- **A summary from the engine is better still.** On the puzzle, a state written by code beat the model's own summary for two of three models (0.49 to 0.57 for DeepSeek-R1-14B). The smallest model could not use it.
- **Pictures.** For four models of 3.8B to 32B, adding an image to the text was mostly neutral or harmful. No change is marked significant.
- **Letting the model draw.** Asking it to sketch a text map first helped the most capable models: Qwen3-VL-32B went from 0.40 to 1.00 on opening doors. Small models drew wrong maps. A perfect map supplied by code did not help, so the gain comes from the drawing.

## What to do with it

- Describe the scene in sentences with relative directions and distances. Let code turn coordinates into words.
- Try JSON only on the model that you will ship.
- Write the state summary in code wherever the engine knows the facts.
- Ask a capable model to sketch the layout before it acts, and do not ask a small one.

## Terms

- **state representation** — the form in which the world is written into the prompt.
- **Visualization of Thought** — asking the model to draw a text map as part of its reasoning.

## Caveats

- Older open models, no frontier model, small puzzle-like worlds and few runs. Many differences are not significant.
- The worlds wait for the player, and latency was not measured. The summary costs an extra model call on every step.
- Later work with frontier models found pictures better than text grids: see [VISTA](2026-10-01-han-vista-visual-harness.md) (October 2026).
- Read in version 2 (23 December 2026), main text only. Dated by arXiv version 1.
