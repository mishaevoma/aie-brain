---
type: source
title: "Affordable Generative Agents"
author: "Yangbin Yu, Qin Zhang, Junyou Li, Qiang Fu, Deheng Ye"
publisher: "Tencent; Transactions on Machine Learning Research, arXiv"
url: https://arxiv.org/abs/2402.02053
published: 2024-02-03
ingested: 2026-12-29
kind: paper
read: partial
concepts: [persistent-characters]
---

# Affordable Generative Agents

**In one line:** Most of what a simulated resident decides has been decided before, so store each worked-out plan together with the conditions under which it is valid, and send a short summary into dialogue instead of raw memories.

## What it says

- **Base.** The authors modify the code of [Generative Agents](2023-04-07-park-generative-agents.md) and measure tokens in the same town (research demo).
- **Lifestyle Policy.** The first time the model breaks a plan into steps, the steps are saved with a check on the world: the needed objects exist and are in the right state. A later plan is compared by embedding. If the similarity passes 0.97 and the check holds, the saved steps run without a model call.
- **Why the threshold is so high.** With `text-embedding-ada-002`, opening the cafe and closing it score 0.93. Two phrasings of going home score 0.96, so a real match is missed.
- **Social Memory.** The baseline pulls 30 to 45 events into a conversation, around 2,000 tokens. A running summary plus keywords for relationship and feeling takes about 100.
- **Tokens for two game days.** Three agents: 4.548M down to 1.417M (31.1%). 25 agents: 25.41M down to 10.86M (42.7%), because more meetings trigger reactions and reflections, which were left as they were. Saved plans alone reach 40.2%, summaries alone 58.6%. Input makes up most of the bill.
- **One agent at home (VirtualHome).** 34,327 tokens fell to 1,189 (3.4%). Success was 87.0% against 85.0% by a model judge and 42.6% against 53.3% by people.
- **Quality.** GPT-4 rated human-likeness about the same with and without the changes.
- **Finite repertoire.** After enough runs, agents stop producing new kinds of activity. Adding randomly drawn memories to the prompt ("mind wandering") widens the range for about the same cost.

## What to do with it

- Cache how a plan breaks down into actions. Keep fresh model calls for talk and for surprises.
- Never reuse on similarity alone. Pair it with a check that code can run on the world state.
- Test opposites (open and close) and paraphrases on your own embedding model before you set a threshold.
- Keep one short summary per conversation partner and update it when the talk ends.
- Fill the cache in rehearsal runs before launch, and log the hit rate.
- Expect the saving to shrink as characters meet more often. Reactions are the next cost to attack.

## Terms

- **Lifestyle Policy** — a store of plans, their steps and the conditions for reuse.
- **Social Memory** — a per-partner record of summarised events, relationship and feeling.

## Caveats

- The savings were measured after repeated runs had filled the store. The cost of filling it is not reported.
- Quality rests on a model judge. In VirtualHome people accepted far fewer results than the model did.
- Latency was not measured; the authors list it as open. No dollar figures. Models are GPT-3.5 and GPT-4.
- Version 2 (August 2024) was read: main text in full, appendices sampled. Dated by arXiv version 1.
