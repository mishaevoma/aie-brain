---
type: source
title: "SIMA 2: A Generalist Embodied Agent for Virtual Worlds"
author: "SIMA Team"
publisher: "Google DeepMind, arXiv"
url: https://arxiv.org/abs/2512.04797
published: 2025-12-04
ingested: 2026-12-29
kind: paper
read: full
concepts: [learned-game-agents]
---

# SIMA 2: A Generalist Embodied Agent for Virtual Worlds

**In one line:** a model fine-tuned on human play can follow short instructions in many 3D games through screen, keyboard and mouse, with about two thirds success, as a research preview.

## What it says

- **What it is (demo).** Gemini Flash-Lite, a small model, trained on recorded human play, on extra data that ties reasoning and dialogue to actions, then with reinforcement learning on checkable tasks.
- **Interface.** Input is 720p video and text, never game state. Output is text parsed into chunks of key presses (96 keys), clicks and mouse moves. It can reason and talk in the same stream.
- **Results in training games.** On human-judged tasks SIMA 1 scores 33%, SIMA 2 65% and people 76%. On automatically judged tasks the figures are 30%, 66% and 78%.
- **Uneven skills.** It comes close to people in interaction and object handling, but combat stays weak.
- **Unseen games.** It beats SIMA 1 by more than 10 points in ASKA and in a MineDojo subset, yet absolute success stays low. People new to those games managed about 32% and 19% on sampled tasks.
- **Prompting alone does not work.** Without this training Flash-Lite reached 3.2% and Gemini Pro 7.0% on automatically judged tasks.
- **Fine-tuning costs general skill.** Benchmark scores fell by 8.4% in coding, 15.4% in maths and 19.5% in science, relative to the base model.
- **Slow planner, fast actor.** Flash-Lite was chosen for latency. A Gemini Pro planner can sit above it, give an instruction every few steps and keep a text summary as memory.
- **Self-improvement.** One Gemini model sets tasks, another scores attempts, and the agent trains on the results. In ASKA it then built a shelter within an hour.

## What to do with it

- Consider this route only when the game offers no state or API. If you own the world, provide structured observations.
- Do not expect prompting alone to make a general model drive keyboard and mouse.
- Split roles: a small fast model acts, a larger one plans and holds memory.
- Measure people on your tasks under the same time limits. Here they scored below 80%.

## Terms

- **bridge data** — examples that link instructions, reasoning and dialogue to the actions that follow.
- **held-out environment** — a game never used in training, kept to test generalisation.

## Caveats

- The company evaluates its own closed model. The paper gives no latency, serving cost or amount of training data.
- The authors list long tasks, short memory, precise control and visual understanding as open problems.
- Dated by arXiv version 1; the announcement was on 13 November 2025. Main text read in full, appendices sampled.
- A rival [November 2026 paper](2026-11-13-mihoyo-gamer-real-time-game-agent.md) lists SIMA 2 as not real-time, while DeepMind presents it as interactive.
- In [August 2026](https://deepmind.google/blog/from-atari-to-eve-online-building-on-15-years-of-ai-research-in-games/) DeepMind announced research on an offline copy of EVE Online. No shipped product built on SIMA was found.
