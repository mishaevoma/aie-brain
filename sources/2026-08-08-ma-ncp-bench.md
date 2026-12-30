---
type: source
title: "Can LLM Agents Stick to the Script? A Benchmark for Long-Horizon Consistency in Interactive Narratives"
author: "Yingpeng Ma, Jianhao Yan, Bei Shi, Ka Hou Kam, Runnan Wang, Xuebo Liu, Yulong Chen, Yue Zhang, Derek F. Wong"
publisher: "University of Macau, Westlake University and others; arXiv; ICML 2026"
url: https://arxiv.org/abs/2608.08160
published: 2026-08-08
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation]
---

# Can LLM Agents Stick to the Script? A Benchmark for Long-Horizon Consistency in Interactive Narratives

**In one line:** Let one model narrate, a second play a player who pushes against the plot, and a third check every reply against a list of facts and promises. Even the best narrator contradicted itself within 20 turns in most stories.

## What it says

- **Set-up** [demo]. 100 film synopses become specifications: a list of facts, a set of promises (what must stay true, what must happen first, what must be achieved) and a reference plot. Each run ends at the first confirmed contradiction, at success, or after 100 turns.
- **The checker keeps the list.** After each reply it extracts new facts, marks outdated ones and looks for three faults: a contradicted fact, a broken promise, an ignored player action. A second pass confirms a fault before the run is stopped.
- **Results.** GPT-5.2 was still free of faults after 20 turns in 42% of stories and lasted 32.9 turns on average; Kimi-K2.5 lasted 2.9. Contradicted facts occurred in 40% to 68% of runs, depending on the model. Of 600 runs, 3.5% reached turn 100.
- **Good prose hides it.** The replies read well while a character stands in two places or an earlier player action is quietly rewritten.
- **A memory system moved the fault.** HiAgent, on GPT-4o-mini, lasted 30 turns against 22 and broke promises in 4% of runs against 26%. It ignored the player in 38% against 13%. The authors suspect that its summaries lose what the player actually did.
- **Friendly players help only partly.** With a cooperative simulated player GPT-4o-mini lasted 46 turns, and still contradicted facts in 56% of runs.
- **Checker quality.** Experts reviewed 100 verdicts and disputed four, all about facts that had changed. Three checker models agreed on the kinds of fault but differed in strictness.
- **People can do it.** In a pilot on one story, a human author handled all 19 interventions and reached every plot point.

## What to do with it

- Test a narrator or game master with two simulated players, one who pushes and one who cooperates.
- Keep facts and promises in a list outside the model, check each reply against it, and record what the player did word for word.
- Count an ignored player action as a fault of its own.
- Sample the checker's verdicts by hand, especially where something legitimately changed.

## Terms

- **fact ledger** — the list of things currently true in the story, updated after each turn, with outdated entries kept as negated.
- **commitment** — a promise of the plot with a condition for being met and one for being broken.

## Caveats

- In the published loop the narrator receives the transcript, and only the checker keeps the ledger. The result describes narrators without a world state. It does not show what happens when code owns the facts (my reading).
- Text stories in a fixed order, with one player. No live world, no timing, no fun rating.
- The player and the main checker were the same model family, Gemini 2.5 Flash. The narrators date from 2024 to early 2026.
- Main text and appendices A to F read; the prompt texts were skimmed. Dated by arXiv version 1.
