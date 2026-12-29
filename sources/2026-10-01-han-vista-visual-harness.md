---
type: source
title: "VISTA: A Visual Harness for Reasoning in an Interactive World"
author: "Qiushi Han, Keya Hu, Linlu Qiu, Cathy Wu, Kaiming He"
publisher: "Massachusetts Institute of Technology; arXiv"
url: https://arxiv.org/abs/2610.02200
published: 2026-10-01
ingested: 2026-12-29
kind: paper
read: full
concepts: [harness, long-running-agents, world-perception]
---

# VISTA: A Visual Harness for Reasoning in an Interactive World

**In one line:** Show a frontier model the picture, keep every past frame outside its context, and let it look again; the same model then goes from failing most unknown puzzle games to finishing all of them.

## What it says

- **Task.** ARC-AGI-3: 25 public games with no instructions. The score compares the number of actions with first-time human players. The games wait for the player.
- **Harness.** The agent receives the last frame as an image. Every frame, animations included, is stored unchanged. A free tool returns any region of any earlier frame, enlarged; another reads exact pixel values. The model keeps two notes: lasting rules, and a scratchpad for the level.
- **Prompt habit.** Before each action the agent states what it expects to see. Afterwards it states what changed.
- **Result.** Claude Opus 5.0 rose from 40.68 with the official bare harness to 100.00, using 57.4% fewer actions than people. GPT-5.6 Sol rose from 13.33 to 99.00.
- **What each part added (GPT-5.6 Sol).** Official text grid 13.33. Images instead 47.32. Looser action and time limits 51.66. One continuous conversation with compaction 65.82. The two notes 70.05. Stored frames plus inspection 94.10. Exact pixels 99.00.
- **Text grid against image, all else equal.** 96.75 against 99.00, but 71.9 million against 30.7 million tokens per game. A 64×64 grid costs about 4,000 tokens as text and about 308 as an image.
- **More is not better.** A 200K context scored 99.0 and 780K scored 93.9 at over three times the tokens. Doubling the image size from the default cut the score to 88.3.
- **Weaker open model.** GLM-5.3 Flash 320B: 1.89 official, 66.93 with VISTA.

## What to do with it

- For a grid or a board, try a small clean image before a text dump, and measure tokens and score for both.
- Store raw observations outside the context and give the agent a tool to fetch them. Summaries lose details that matter later.
- Offer zoom and exact read-out as tools instead of sending large images every turn.
- Cap the context well below the model's limit and compact on purpose.
- Ask for a predicted result before each action.

## Terms

- **lossless visual memory** — every frame kept in its original form and addressable by turn.
- **inspection** — a tool call that costs no game action and returns chosen regions of stored frames.
- **RHAE** — the benchmark's score for action efficiency against first-time human players.

## Caveats

- Public games only. The authors cannot rule out that they were in the training data.
- The games wait and looking is free. In a live world each look costs time. The paper reports no latency.
- The price is tens of millions of tokens per game.
- Rendered in 3D, the same games scored 84.12 and took more than twice the actions.
- Main results were repeated three times. No repeats are reported for the part-by-part comparison, which uses one model.
- The official Opus figure used a lower effort setting (high against xhigh).
- It differs from [BALROG](https://arxiv.org/abs/2411.13543) (November 2024), where images often hurt. Models are two years newer.
- Read in full except references. Dated by arXiv version 1.
