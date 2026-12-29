---
type: source
title: "Real-Time Reasoning Agents in Evolving Environments"
author: Yule Wen, Yixin Ye, Yanzhe Zhang, Diyi Yang, Hao Zhu
publisher: "arXiv 2511.04898"
url: https://arxiv.org/abs/2511.04898
published: 2025-11-07
ingested: 2026-12-29
kind: paper
read: full
concepts: [real-time-agents]
---

# Real-time reasoning agents in evolving environments

**In one line:** Run a quick thread and a deep thread side by side and let the quick one read the deep one's unfinished reasoning. Each alone collapses, one when the task gets hard and the other when time gets short.

## What it says

- **A test bed that does not pause.** Three small games (Freeway, Snake, Overcooked) step after a fixed number of generated tokens, from 32k down to 4k. If no action has arrived, a default one runs.
- **Quick agent alone** (DeepSeek V3). As tasks got harder its score fell from 0.89 to 0.15.
- **Deep agent alone** (DeepSeek R1). As time got shorter its score fell from 0.92 to 0.05, because it carried out plans made for an old state.
- **AgileThinker runs both.** The planner thinks without a break. The reactive thread wakes in the last part of each step and reads the newest observation plus whatever the planner has written so far. It fell only from 0.88 to 0.50 and from 0.90 to 0.58.
- **Cutting a reasoning model short is worse than using a plain one.** R1 forced to stop at the budget scored 0.01 where V3 scored 0.39.
- **Code as the plan** worked in Freeway, where a search algorithm solves the game, and did worse than direct actions in the other two.
- **Real clock.** With six minutes per step, quick, deep and combined agents scored 0.24, 0.12 and 0.88 in Freeway.

## What to do with it

- Test agents in a loop that keeps stepping, at several time budgets and several difficulties. One number hides the point where a design breaks.
- Choose the default action on purpose, because it will run often.
- Publish partial results from the slow layer: current goal, hazards, rejected options.
- Do not cut a reasoning model off to meet a deadline. Use a model that is fast by design.

## Terms

- **AgileThinker** — the paper's agent with a planning thread and a reactive thread running in parallel.
- **Time pressure** — how far the world moves while the model is still generating.

## Caveats

- Research demonstration. Six minutes per step is far from a game tick, so this shows a principle and not a playable speed.
- The design needs visible reasoning. With Gemini 2.5 Flash, which hides it, the quick thread could use only the finished plan. That still helped.
- The gain is not universal. With DeepSeek V3.2 at 4k tokens per step the combined agent was slightly below the quick one in two games, and with ample time the planner alone won Snake.
