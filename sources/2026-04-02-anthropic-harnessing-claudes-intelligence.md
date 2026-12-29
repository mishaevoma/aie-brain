---
type: source
title: "Agent harness design: 3 patterns for harnessing Claude's intelligence"
author: "Lance Martin"
publisher: "Anthropic, Claude blog"
url: https://claude.com/blog/harnessing-claudes-intelligence
published: 2026-04-02
ingested: 2026-12-29
kind: article
read: full
concepts: [long-running-agents, memory]
---

# Agent harness design: 3 patterns for harnessing Claude's intelligence

**In one line:** Every part of a harness encodes something the model could not do when you built it, so keep asking what you can stop doing, and keep structure only where cost, security or the interface needs it.

## What it says

All figures are the vendor's own, on its own models.

- **Use tools the model knows.** General tools such as a shell and a text editor carry most work.
- **Let the model steer its tool calls in code.** Results then need not all pass through the context. On the BrowseComp search test, letting Opus 4.6 filter its own tool output raised accuracy from 45.3% to 61.6%.
- **Let it choose what to keep.** With the same compaction set-up on BrowseComp, Sonnet 4.5 stayed at 43% whatever the budget, Opus 4.5 reached 68% and Opus 4.6 84%. On BrowseComp-Plus a memory folder took Sonnet 4.5 from 60.4% to 67.2%.
- **A long game shows how note-taking improved.** Playing Pokémon with a memory folder, Sonnet 3.5 wrote down what characters had said. By step 14,000 its folder held 31 files, two of them near-duplicates, and was still in the second town. At the same step Opus 4.6 had 10 files in folders, three gym badges and a file of lessons from its own failures.
- **Dead weight.** Sonnet 4.5 ended long tasks early when its context filled, so the team added context resets. With Opus 4.5 the behaviour was gone and the resets only got in the way.
- **Keep structure for three reasons.** Cache hits: stable content first, updates as messages, the same model and tool list throughout. Security: a typed tool for actions that are hard to undo. Interface and logging: typed arguments can be shown, checked and replayed.

## What to do with it

- Judge an agent's notes by what they contain. A transcript is a warning sign, and a list of lessons and confirmed facts is what you want.
- After each model change, switch off one support at a time and measure.
- Turn an action into its own typed tool when you must be able to refuse, show or replay it. Leave the rest to code.
- Do not change the model or the tool list in the middle of a session.

## Terms

- **dead weight** — a part of the harness that compensated for a weakness the current model no longer has.

## Caveats

- A vendor's account of its own models, without method or number of runs.
- The game comparison sets one run beside another. It shows models, not harnesses: the memory folder was the same idea in both.
- No latency figures, and nothing about worlds that keep running.
- The advice on resets disagrees with [The Making of Gemini Plays Pokémon](https://blog.jcz.dev/the-making-of-gemini-plays-pokemon) (August 2025), where a reset every 100 turns ended the loops of an earlier model.
