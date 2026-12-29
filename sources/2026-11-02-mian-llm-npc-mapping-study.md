---
type: source
title: "LLM-based NPCs in Video Games: A Systematic Mapping Study"
author: "Dilan Mian, Jeremy Bradbury, Yann-Gaël Guéhéneuc, Fabio Petrillo, Cristiano Politowski"
publisher: "Ontario Tech University, Concordia University, ÉTS Montréal; accepted by IEEE Transactions on Games, arXiv"
url: https://arxiv.org/abs/2611.05427
published: 2026-11-02
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation, public-character-safety]
---

# LLM-based NPCs in Video Games: A Systematic Mapping Study

**In one line:** The academic work on language-model characters rarely measures the things that decide whether one can ship: latency, running cost, moderation and memory across sessions.

## What it says

- **Scope.** 377 records screened, 42 papers analysed, published from 2023 to early 2026. Twenty are about characters that players meet, the others about simulated agents, many of them in Minecraft.
- **What gets built.** A single prompt pipeline is the most common design (24 papers, and 17 of the 20 player-facing ones). World state goes into the prompt in 69% of papers and recent chat history in 60%. Long-term memory appears in 31%, tool calling in 17%, retrieval in 14%.
- **How the world is shown.** Thirty-three papers paste in a partial text summary of objects and inventory. Five give the model a full live scene graph.
- **Latency.** Thirty-two papers call real-time response a concern; seven publish numbers. Cloud models of the GPT-4 generation took 2.6 to 15 seconds from input to reply. In one study at 15 seconds, 40% of participants named the delay as a problem.
- **Remedies.** Fourteen papers switch to a smaller model, and none measures the quality lost. Four run it locally, four fall back to scripted behaviour, and three generate the text before release.
- **Safety.** Thirty-seven papers rely on the system prompt to keep a character in role. Two build a runtime guardrail.
- **Evidence.** Sixteen papers have no baseline. Typical user studies have 25 to 30 participants, often students. Eighteen papers release nothing.
- **Six barriers to shipping,** in the authors' view: latency, quality assurance of variable output, cost with many players, multiplayer synchronisation, content rating and localisation.

## What to do with it

- Do not take a design from this literature because it is common. The hybrids the authors find most promising, a scripted controller plus a model, are tested in only two of the 42 papers.
- Report at least three things about your own character: end-to-end latency, sample size and one validated player-experience scale. The authors propose this as a minimum.
- Plan for the save file. Generated dialogue, memory and seeds must be stored if later events depend on them.
- For evidence on latency and cost, use accounts of shipped systems instead.

## Terms

- **mapping study** — a survey that counts what a field has studied and how, without pooling effect sizes.
- **world-state grounding** — putting facts from the running game into the model's context.

## Caveats

- The search covered ACM, IEEE Xplore and Scopus up to February 2026. Studio reports, preprints and workshop papers without proceedings are left out, so systems such as [PUBG Ally](2026-09-24-krafton-pubg-ally.md) do not appear, and those already answer in about a second and a half.
- The abstract calls 60% and 69% "near-universal".
- No reviewed paper gives cost at scale. The example of one million daily players and 50 million calls a day is the authors' own illustration.
- Latency figures come from different tasks and model generations and cannot be ranked.
- The hybrid count is unclear: one table lists one paper under that pattern and cites two.
- Dated by arXiv version 1. Read in full.
