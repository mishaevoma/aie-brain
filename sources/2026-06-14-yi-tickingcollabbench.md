---
type: source
title: "Multi-agent Framework for Time-Sensitive Complementary Collaboration in Minecraft"
author: "Juheon Yi, Jinglu Wang, Xiaoyi Zhang, Yan Lu"
publisher: "Microsoft Research Asia, arXiv"
url: https://arxiv.org/abs/2606.15684
published: 2026-06-14
ingested: 2026-12-29
kind: paper
read: partial
concepts: [multi-agent-systems]
---

# Multi-agent Framework for Time-Sensitive Complementary Collaboration in Minecraft

**In one line:** The same agents that solve a team task while the world waits for them fail almost completely once the world keeps running, so test bots at live speed before you trust any success rate.

## What it says

- **Benchmark (research demo).** TickingCollabBench has 634 Minecraft tasks for two to eight agents with different abilities and limited sight: shelter from an approaching disaster, mine blocks that vanish, defeat a boss. A model drafted the tasks and a rule check removed impossible ones.
- **Two clocks.** The synchronous mode pauses the world while a model thinks and measures only the quality of decisions. The asynchronous mode lets it run and measures quality and delay together.
- **The gap (GPT-5.1, one central planner).** Paused against live: disaster 0.42 and 0.15, vanishing blocks 0.62 and 0.05, boss 0.28 and 0.06. DeepSeek-R1 fell to 0.02 or below.
- **Why.** One API call took around 20 seconds. The average time until a task was lost was 44.03, 33.31 and 25.37 seconds.
- **Upper bound.** A hand-written planner without a language model, given full knowledge of the world, reached 0.91, 0.80 and 0.59.
- **Central or distributed.** One planner that collects all reports usually did better than agents that negotiate. The boss task in paused mode with GPT-5.1 is an exception (0.28 against 0.40). A central planner costs waiting time: idle steps rise from 54% with two or three agents to 79% with eight.
- **Negotiation cost.** Agents that agree among themselves spend 30 to 36% of steps on planning and under 10% on acting. Messages, calls and tokens climb with team size, and paused runs often come close to the 40-minute limit.
- **Team size.** More agents helped where output adds up (mining, damage) and hurt where all of them must survive.

## What to do with it

- Report two success rates for a bot: world paused and world running. The first tells you about the prompt, the second about the product.
- Measure how long a situation stays valid, and give it to the model only if the answer comes back well within that time.
- Keep reactions to danger in code. Use the model between events, not during them.
- Let agents that finish early take the next useful job by rule and not wait for the planner.
- Write a simple planner with full knowledge first. It shows what the task allows and may be good enough.

## Terms

- **synchronous and asynchronous mode** — the world stops or does not stop while a model is thinking.
- **complementary collaboration** — a task that no single agent has the abilities to finish.

## Caveats

- Large reasoning models behind a cloud API, with calls of about 20 seconds. Smaller or faster models were not tried, so the live scores show this set-up and not a limit for language models.
- Sensors deliver structured text. No images and no human players.
- The planner used as upper bound sees what agents cannot.
- Main text read in full, appendix only in part.
