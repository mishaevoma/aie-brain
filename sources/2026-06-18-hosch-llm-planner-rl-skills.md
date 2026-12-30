---
type: source
title: "Hierarchical Control in Multi-Agent Games: LLM-based Planning and RL Execution"
author: "Jannik Hösch, Alessandro Sestini, Florian Fuchs and others"
publisher: "Electronic Arts, KTH; arXiv"
url: https://arxiv.org/abs/2606.20014
published: 2026-06-18
ingested: 2026-12-29
kind: paper
read: full
concepts: [believable-bots, classical-game-ai]
---

# Hierarchical Control in Multi-Agent Games: LLM-based Planning and RL Execution

**In one line:** A small language model that picks one of four skills for each bot twice a second did not beat a hand-written behaviour tree, but players found its team more human and more fun.

## What it says

- **Set-up (research demo).** A two-against-two game about holding a zone, built in Unity by Electronic Arts researchers. The world steps 50 times a second. Learned skills (go there, fight, defend, retreat) act 12.5 times a second. Gemma 3 27B, run locally, assigns a skill to both team members about twice a second.
- **What the model sees and says.** A short text with labels instead of numbers, such as health high, medium or low, the current skill of each bot, and the state of the zone. It answers with two numbers and nothing else.
- **Winning.** Over 1,000 games the hand-written tree won 51.5% and the model-led team 46.4%, a difference that is not significant. Both clearly beat a single network trained on the whole task: 72.2% and 67.0% of wins.
- **The best kill ratio lost.** The single network had by far the best ratio of kills to deaths (2.074) and the worst win rate. The tree fired few shots, hit with 96% of them and won most. Coordination counted for more.
- **Human judgement (15 players).** Nine of 15 picked the model-led team as most human-like, five the single network and one the tree. It also led on skill, coordination and enjoyment. Nobody was fooled: its mean score for human-likeness was 2.8 of 5.
- **Against people** the model-led team won 25.6% of rounds, the tree 13.3%, the single network 1.1%.
- **What gave bots away.** Knowing where the goal is from the first moment, always fleeing at the same health, standing still on the goal, and repeating one tactic every round.
- **Why it did not win more,** in the authors' view: the model does not know how a skill is progressing, sometimes switches too early, and hands skills over in states they were not trained for.

## What to do with it

- Consider this split when variety and character matter more than winning.
- Give the chooser few options, labelled state and the current choice. Ask for the shortest possible answer.
- Tell the chooser what is running and how far it has come.
- Add variety where players look for patterns: thresholds, timing and the first seconds of a round.

## Terms

- **meta-controller** — the slow layer that assigns a skill to each agent.

## Caveats

- One small game, one model, one hand-made prompt, 15 players. A workshop paper.
- The tree was written by the authors, so a better one may exist.
- The model's response time and hardware are not reported.
- Read in version 3 (July 2026), including appendices. Dated by version 1.
