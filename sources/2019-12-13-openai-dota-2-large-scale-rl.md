---
type: source
title: "Dota 2 with Large Scale Deep Reinforcement Learning"
author: "Christopher Berner, Greg Brockman, Brooke Chan, Vicki Cheung, et al."
publisher: "OpenAI, arXiv"
url: https://arxiv.org/abs/1912.06680
published: 2019-12-13
ingested: 2026-12-29
kind: paper
read: full
concepts: [learned-game-agents]
---

# Dota 2 with Large Scale Deep Reinforcement Learning

**In one line:** self-play with hand-shaped rewards can beat world champions at a complex team game, but the price was months on a cluster, a reduced game, scripted helpers and a special method for surviving every patch.

## What it says

- **Result (demo).** OpenAI Five beat the reigning Dota 2 champions, OG, 2-0 on 13 April 2019. In an open online event on 18 to 21 April it played 3,193 teams in 7,257 games and won 99.4%. Even so, 29 teams found ways to win 42 games.
- **Compute.** Training ran for ten months. Optimisation alone used 770±50 PFlops/s·days by the champion match. The run held 480 to 1,536 optimiser GPUs, 500 to 1,440 rollout GPUs and 80,000 to 172,800 rollout CPUs. The authors estimate that optimiser GPUs were only about 30% of the money.
- **A second run is cheaper.** "Rerun" started from scratch in the finished environment, took two months and 150±5 PFlops/s·days, and won over 98% of games against the original.
- **Change was the hard part.** Patches, new observations and new actions kept arriving. "Surgery" carried the trained network across more than twenty such changes. Restarting each time would have meant an estimated 40 months instead of 10.
- **Interface.** The agent read about 16,000 values from the game engine, not pixels. It acted on every fourth frame of a 30 fps game and reacted in 217 ms on average.
- **What was cut or scripted.** It supported 17 of 117 heroes and no items that control several units. Hand-written rules bought items, chose ability upgrades and ran the courier.
- **Rewards.** Dense, hand-shaped rewards drove learning. "Team spirit" moved from 0.3 to 1.0 as training went on. A test with win or loss as the only reward still reached TrueSkill 155, where a hand-coded agent scores 100.
- **Opponents.** 80% of games were against the latest policy and 20% against older ones.

## What to do with it

- Read this as the upper end of the cost range, and cut scope before adding compute: fewer characters, fewer actions, scripts for slow decisions.
- Decide before training how the policy survives a rules or observation change. If you have no method, budget one full retrain per change.
- Freeze the environment first where you can. The clean second run cost about a fifth of the first.
- State the reaction delay and action rate you impose, and measure them end to end.
- Open the agent to thousands of strangers before trusting it. The few teams that won are the useful data.

## Terms

- **surgery** — editing a trained network so that it keeps its behaviour while its inputs, outputs or size change, then training on.
- **team spirit** — how much of each agent's reward is replaced by the team average.
- **Rerun** — the from-scratch run used to check what surgery cost and saved.

## Caveats

- Research demonstration by a well-funded lab on 2018 and 2019 hardware. It gives compute, not dollars, and never became a product.
- 3,140 of the 7,215 wins were games that humans abandoned.
- The main text says surgery lost no performance, yet Rerun ended stronger and was still improving.
- Rerun's end date differs inside the paper: 12 June in section 4.2, 12 July in appendix A.
- Read: the whole main text and appendices A, B, F.1, G, K, L, P and Q. Skimmed or skipped: D, E, H, I, J, M, N and part of O.
- Date is arXiv version 1. The [GT Sophy authors](2022-02-09-sony-gran-turismo-sophy.md) (2022) report that plain self-play was not enough against humans.
