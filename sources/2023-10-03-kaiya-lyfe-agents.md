---
type: source
title: "Lyfe Agents: Generative agents for low-cost real-time social interactions"
author: "Zhao Kaiya, Michelangelo Naim, Jovana Kondic, Manuel Cortes, Jiaxin Ge, Shuying Luo, Guangyu Robert Yang, Andrew Ahn"
publisher: "Massachusetts Institute of Technology, Peking University, LyfeAL; arXiv"
url: https://arxiv.org/abs/2310.02172
published: 2023-10-03
ingested: 2026-12-29
kind: paper
read: partial
concepts: [persistent-characters]
---

# Lyfe Agents: Generative agents for low-cost real-time social interactions

**In one line:** Let the model pick an activity and a subgoal, then stay in that activity until a cheap check without a model ends it; asking the model at every step costs more and makes characters fickle.

## What it says

- **Set-up (research demo).** Characters in a 3D town built in Unity talk with each other and with people in real time. GPT-3.5 does all model work.
- **Commitment.** A controller chooses an option, such as talking, plus a subgoal. The agent then acts inside that option until a timer runs out or its recent messages become too similar to each other. Neither test needs a model.
- **Effect.** Conversations lasted 70.348 ± 13.189 seconds with commitment and 23.802 ± 1.463 seconds when the option was chosen again at every step. Choosing at every step cost much more and brought no better results.
- **Self-monitor.** A separate process keeps a short running story of what is new and matters for the goal. It works beside the action loop at its own pace and wakes only when something new was observed.
- **Summarize-and-Forget memory.** Recent notes are grouped by similarity, each group is summarised, and the summary moves to long-term storage. Old memories that closely resemble a new one are deleted.
- **Test.** Agents exchange clues about a murder. With nine agents the police officer named the right suspect over 60% of the time within 15 minutes. Removing the self-monitor or the memory design lowered success clearly. In a harder version without the decisive clue most agents did poorly.
- **Cost.** $0.51 per agent per hour of real time, against $25 for the Stanford agents by the authors' estimate.

## What to do with it

- Separate choosing an activity from acting inside it. Give each activity exit tests in code: time, repetition, arrival, a lost target.
- Keep a goal-focused running summary outside the reply path and refresh it only when something changed.
- Remove near-duplicates from memory when writing, so that lookups return different facts.
- Report cost per agent per hour of real time. It is the figure that a live product pays.

## Terms

- **option-action selection** — a slow choice of activity with fast choices inside it, borrowed from hierarchical reinforcement learning.
- **self-monitor** — a parallel process that keeps the agent's own summary of events relevant to its goal.
- **Summarize-and-Forget** — group, summarise, store, and drop older look-alikes.

## Caveats

- The comparison with the [Stanford agents](2023-04-07-park-generative-agents.md) is a guess built on guesses: a total of $2,000, 16 waking hours per game day and a game clock ten times faster than real time. The abstract claims 10 to 100 times cheaper, the introduction 30 to 100.
- One of the three affiliations is a start-up. Four of the authors are also listed as contributors to [Project Sid](2024-10-31-altera-project-sid.md) (October 2024), which keeps the idea of a central controller.
- Custom scenarios with widely spread results. The town has few usable objects, so this says little about physical tasks.
- Prices and models of 2023. The dollar figure is out of date.
- Main text read in full, appendices A, B, C, E and F read, D and G in part.
