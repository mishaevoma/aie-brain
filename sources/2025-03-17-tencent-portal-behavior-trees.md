---
type: source
title: "Agents Play Thousands of 3D Video Games"
author: "Zhongwen Xu, Xianliang Wang, Siyi Li, Tao Yu, Liang Wang, Qiang Fu, Wei Yang"
publisher: "Tencent, arXiv"
url: https://arxiv.org/abs/2503.13356
published: 2025-03-17
ingested: 2026-12-29
kind: paper
read: full
concepts: [embodied-control, real-time-agents]
---

# Agents Play Thousands of 3D Video Games

**In one line:** Use the language model as the author of a behaviour tree, not as the player: it writes and revises the tree between matches, and nothing in the match ever waits for it.

## What it says

- **PORTAL generates offline.** The authors reject calling a model during play because of latency. Their example is language-model StarCraft II play that took up to seven hours per match.
- **A small tree language.** The model writes an indented text format with selectors, sequences, conditions and tasks. The prompt lists the available nodes and parameters.
- **Strategy from the model, skill from elsewhere.** Conditions are ordinary rules. Moving or shooting is done by rules or tiny neural networks, each usually trained on one simple reward.
- **Parse, then retry.** A parser checks every tree. Format errors go back into the next prompt together with the rejected tree.
- **Search, not one shot.** Each round plays several candidate trees, keeps the best few, and asks for revisions. Feedback comes from game metrics turned into sentences and from a vision-language model that reviews a mini-map replay.
- **Deployment.** The tree is a JSON file that the game server loads without recompiling. The paper says a designer gets an updated policy within minutes.
- **Results.** Tests used shooter games made by players of Yuan Meng Star, a Tencent platform, and an unmodified Qwen2.5-32B-Coder. Two runs of ten rounds improved time between kills, with the best trees near the optimum. After the mini-map feedback, ratings on five tactical dimensions rose from 1.89–2.78 to 3.00–4.00.
- **Several trees at once.** A small network can choose which ready-made tree fits the situation.

## What to do with it

- Generate behaviour ahead of time whenever the variety can be prepared. It costs no latency and leaves a file people can read and compare.
- Give the model a closed list of nodes and a strict parser, and return the parser's messages word for word.
- Rank candidates by playing them. A tree that parses is not yet a good one.
- At run time, let a cheap selector choose among approved trees before you consider live generation.

## Terms

- **domain-specific language (DSL)** — here, the compact text form of a behaviour tree that the parser reads.
- **policy scheduling network** — a network that picks a behaviour tree, not a single action.

## Caveats

- Marked as work in progress and written by the platform's owner. The claim of thousands of games rests on internal tests; the paper shows nine.
- No comparison with hand-built trees or trained agents, no win rate, and no figure for how often a tree failed to parse. For failure rates see robot studies such as [BTGenBot-2](https://arxiv.org/abs/2602.01870) (2026).
- The tactical ratings come from a vision-language model, which is also the source of the feedback being tested.
- The paper describes a deployment path. It does not say that players met these bots in live games.
- Dated by arXiv version 1, the version read, with the prompt template in the appendix.
