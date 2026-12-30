---
type: source
title: "When Agents Play Differently: Localizing Human–Agent Behavioral Divergence with Conditional Distributional Testing"
author: "Oleg Smirnov, John Pertoft, Sara Karimi"
publisher: "King AI Labs, Microsoft Gaming; KTH Royal Institute of Technology; arXiv"
url: https://arxiv.org/abs/2611.26012
published: 2026-11-19
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation, evals]
---

# When Agents Play Differently: Localizing Human–Agent Behavioral Divergence with Conditional Distributional Testing

**In one line:** Ask where a bot stops playing like a person, one kind of situation at a time, because a single human-likeness score averages the answer away.

## What it says

- **Setting.** King compared two of its playtesting bots with real players of a commercial match-3 puzzle: one trained to copy players, one following hand-written hint rules. About 110,000 player sessions and 5,000 sessions per bot, split into 24 cells by difficulty and game mode.
- **Outcome measures say little.** Win rate, moves used and score mostly repeat whether the level was won. If two groups differ only in how often they win, comparing full distributions of these numbers adds nothing to comparing win rates.
- **Measure the manner of play instead.** The paper uses score per move and cascades per move, where a cascade is a chain reaction from one move. Winning explains 3.6% and 12.1% of their variation.
- **The two bots fail in opposite places.** On cascades per move the copying bot departs most from people in the mode built around chains, where players produce long ones and the bot rarely does. The rule-based bot departs most in the other modes. One average hides this.
- **Some content is fine.** On hard levels of the target-clearing mode neither bot differed detectably from players in score per move.
- **Method.** In each cell, compare the full distributions of players and bot, then let a decision tree describe in plain conditions where the gap is, with a correction for testing many cells. On synthetic data with a planted difference it found every affected cell with 94% precision. The same tree run on averages alone found 13%.
- **Warning from the authors:** training a bot to close the measured gap can improve the number without making the bot more human.

## What to do with it

- Before trusting a bot's results, record which content it has been checked on. Use it there and send people elsewhere.
- Pick measures that describe how something was done, per action, not whether it succeeded.
- Compare spreads as well as averages. A bot can share the human average and still play far more uniformly.
- Keep the human-likeness measure for diagnosis, not as the training target.

## Terms

- **process metric** — a measure of how a session was played, largely independent of whether it was won.
- **context cell** — one combination of conditions, such as difficulty and mode, inside which people and bots are compared.

## Caveats

- One turn-based puzzle game. No evidence for real-time or conversational bots.
- It needs many sessions. Cells with few sessions gave noisy estimates even here.
- No detectable difference is not proof of equality, as the authors note.
- It does not test whether players notice the differences or whether they spoil difficulty predictions.
- Written by the team that builds the bots; the code is open source. Preprint, dated by arXiv version 1.
