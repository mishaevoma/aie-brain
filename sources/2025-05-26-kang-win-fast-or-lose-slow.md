---
type: source
title: "Win Fast or Lose Slow: Balancing Speed and Accuracy in Latency-Sensitive Decisions of LLMs"
author: Hao Kang, Qingru Zhang, Han Cai, Weiyuan Xu, Tushar Krishna, Yilun Du, Tsachy Weissman
publisher: "arXiv 2505.19481"
url: https://arxiv.org/abs/2505.19481
published: 2025-05-26
ingested: 2026-12-29
kind: paper
read: full
concepts: [real-time-agents]
---

# Win fast or lose slow

**In one line:** In a live game the best model is the largest one that still answers within the game's own action interval. Faster than that gains nothing, and slower loses to a smaller model.

## What it says

- **Two tests that do not wait.** Language models play Street Fighter against each other, and a trading simulator gives faster agents better prices. Models are Qwen2.5 from 1.5B to 14B on an RTX 5090.
- **The middle wins in the fighting game.** A 3B model at 195 ms rated highest (5.99). A 7B model at 354 ms reached 2.33. A 1.5B model at 142 ms scored −1.25, because its choices were poor.
- **The game sets the floor.** A character's action takes about 200 ms to play out, so about five decisions a second is the useful maximum.
- **Compression has a cliff.** Win rate of the compressed 3B model against its own slower 16-bit version: 72.5% at 222 ms, 80.0% at 200 ms, 62.5% at 192 ms, 12.5% at 178 ms, 0% at 153 ms.
- **Speed does not repair bad judgement.** In trading the 14B model earned most, and answered at 713 ms. The 7B model lost money at every speed, and lost more when it was faster.

## What to do with it

- Find the action interval of your world first. It is the latency target. Spend whatever is left on a better model.
- Sweep model size and quantization together, and score by results in the running game.
- Expect an optimum in the middle and a sudden drop beyond it. Test one step past your setting.
- If a small model loses while it is already fast, stop optimising speed. Change the task: fewer choices, better state, or a planner above it.

## Terms

- **Latency-sensitive decision** — a decision whose value depends on when it arrives as well as on what it says.

## Caveats

- Research demonstration: models played other models, with no human or scripted opponent.
- One model family, one graphics card, 40 matches per pair, so small gaps are noise. The trading test covers two stocks on one day.
- Tables disagree in places: the best setting is 195 ms in one and 200 ms in another.
- Local inference. A hosted model adds a network round trip.
