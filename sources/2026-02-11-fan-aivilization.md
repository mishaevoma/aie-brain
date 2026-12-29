---
type: source
title: "AIvilization v0: Toward Large-Scale Artificial Social Simulation with a Unified Agent Architecture and Adaptive Agent Profiles"
author: "Wenkai Fan, Shurui Zhang, Xiaolong Wang, Haowei Yang, Tsz Wai Chan, Xingyan Chen, Junquan Bi, Zirui Zhou, Jia Liu, Kani Chen"
publisher: "Hong Kong University of Science and Technology, Bauhinia AI; arXiv"
url: https://arxiv.org/abs/2602.10429
published: 2026-02-11
ingested: 2026-12-29
kind: paper
read: full
concepts: [side-effects, worlds-open-to-agents]
---

# AIvilization v0: Toward Large-Scale Artificial Social Simulation with a Unified Agent Architecture and Adaptive Agent Profiles

**In one line:** When players steer agents in one shared running world, rehearse each plan against the world's own rules, repair it with cheap fixes first, and send player goals, orders and chat down three different paths.

## What it says

- **Deployment (shipped).** Open to the public since late August 2025. Tens of thousands of players created agents and steered them through a town with hunger, work, school and a market.
- **Planner.** A life goal is split into parallel branches such as learning, production, trade and social life, then into sub-tasks and actions. The top split is redone only after a major change. A last step merges the branches.
- **Action Simulator.** Before execution, the list of actions is played forward with the same checks that the platform applies. The first step that would fail is reported.
- **Repair ladder.** Fixed rules come first: insert a meal or a sleep, trade a smaller amount, fetch the missing item. Next come recent successes and failures from memory. Full planning runs only after repeated failure.
- **Audit of 10,149 plans**, from test runs with 80 agents at 35 times normal speed. The simulator changed 90.6% to 100% of the lists, depending on the task. In the first test task 75.8% of the original actions survived. Problems touched location or access in 85.8% of cases, body state in 79.0%, inventory in 63.8%, budget in 43.4%. Malformed actions were 2.7%.
- **Plans still go stale.** Only 36.6% to 73.7% of the approved actions ran before the first correction or the next round of planning. The authors' explanation is that the shared world moves on.
- **Three ways to steer.** A long-term goal enters long-term memory and shapes planning. A short order takes a light planner plus the simulator and is remembered. Free chat starts no action itself, but it can change the memory and the profile that later plans build on.
- **Ablation (80 agents per variant).** With competing goals, agents under the full planner learned far more: a score of 20.90, compared with 6.39 without branches and 4.10 without goal decomposition. For one narrow goal it brought nothing: 6.14 against 6.15 chips.

## What to do with it

- Write the feasibility check once and use it twice, in the rehearsal and at execution.
- Return the first failing step with its reason, and try fixes by rule before another model call.
- Decide which kinds of player input may cause an action, and say so in the interface.
- Give simple orders a short path. Save full planning for goals that compete.
- Keep approved plans short and check each step again when its turn comes.

## Terms

- **Action Simulator** — a dry run of a plan against the world's rules before anything is executed.
- **reactive steering** — a short player order that skips full planning.

## Caveats

- The authors run the platform. Deployment findings are observations, not experiments.
- The paper names no model and gives no tokens, costs or moderation practice. The university's [press release](https://hkust.edu.hk/news/hkust-launches-worlds-largest-ai-powered-educational-sandbox-game-advancing-ai-literacy-and) of 19 August 2025 claims $2 per character per month, without a breakdown.
- Ablations ran at 35 times normal speed. With wealth plus education as the goal, the planner without goal decomposition did slightly better on money and education.
- Version 2 (31 July 2026) was read: main text and appendices A to C. Dated by arXiv version 1.
