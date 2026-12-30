---
type: source
title: "Generative Agents: Interactive Simulacra of Human Behavior"
author: "Joon Sung Park, Joseph C. O'Brien, Carrie J. Cai, Meredith Ringel Morris, Percy Liang, Michael S. Bernstein"
publisher: "Stanford University, Google Research, Google DeepMind; UIST 2023, arXiv"
url: https://arxiv.org/abs/2304.03442
published: 2023-04-07
ingested: 2026-12-29
kind: paper
read: full
concepts: [persistent-characters]
---

# Generative Agents: Interactive Simulacra of Human Behavior

**In one line:** A character stays believable over days if it logs what it sees, regularly distils the log into conclusions, and follows a plan that it may rewrite; take one of these away and people find it less convincing.

## What it says

- **Set-up (research demo).** 25 agents live in Smallville, a small browser town in the style of The Sims, run by `gpt3.5-turbo`. One paragraph per character becomes its first memories.
- **Memory stream.** Each observation is saved as text with a creation time and a last-access time. Prompts receive the memories with the highest sum of three equally weighted scores: recency (decay factor 0.995 per game hour since last use), importance (the model rates it 1 to 10 when it is written) and relevance (embedding similarity).
- **Reflection.** When the importance of recent events adds up to more than 150, about two or three times a day, the model turns its 100 newest records into three questions, looks up memories for each, and writes conclusions with pointers to the evidence. Conclusions are stored as memories too.
- **Planning.** A day starts as five to eight blocks and is split into hours and then 5 to 15 minute steps only when they come near. At each time step the model chooses between carrying on and reacting; a reaction rewrites the plan from that point. Asked moment by moment without a plan, the model has a character eat lunch at 12, 12:30 and 1 pm.
- **World.** A tree of places and objects is put into sentences for the model. Ordinary pathfinding does the walking.
- **Ablation.** 100 people ranked interview answers. TrueSkill ratings: full system 29.89, no reflection 26.88, no reflection or planning 25.64, crowdworkers 22.95, none of the three 21.21.
- **Spread in two game days.** Knowledge of a candidacy went from 1 to 8 agents and of a party from 1 to 13. Five of twelve invited agents came. Of 453 answers about other agents, 1.3% were invented.
- **Failures.** Missed retrieval, embellished memories, less fitting places chosen as an agent learned more of them, closed shops entered, and politeness: agents rarely refused and absorbed the interests of others.
- **Cost.** Thousands of dollars in tokens and several days of computing for two game days.

## What to do with it

- Keep observations, conclusions and plans in one store, so that one lookup can mix them.
- Trigger reflection by accumulated importance, not by a clock. Expand only the near part of a plan.
- State the rules of a place in its description, and enforce them in the action check.
- Give characters reasons to refuse, and test whether their goals drift towards those of their neighbours.
- Treat chat with players as a write path into memory. The authors warn that a crafted conversation could plant an event that never happened.
- Price the design before copying it. It calls the model for nearly every small decision.

## Terms

- **memory stream** — a time-stamped list, in plain language, of what the agent saw, concluded and planned.
- **reflection** — a conclusion drawn from several memories and stored with pointers to them.

## Caveats

- Early 2023 models and a run of two game days, without human players taking part.
- All variants answered from the memory of one full run. The ratings compare answers, not separately simulated lives. The human baseline is crowdworkers, not writers.
- The appendix gives one real second per game minute, which would make two game days last 48 minutes. The main text says several days. The paper does not reconcile the two.
- [Affordable Generative Agents](2024-02-03-yu-affordable-generative-agents.md) (February 2024) later measured about 25 million tokens for the same town and period.
- Main text and appendices A and B were read in version 2 (August 2023). Dated by arXiv version 1.
