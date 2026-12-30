---
type: source
title: "Agents Thinking Fast and Slow: A Talker-Reasoner Architecture"
author: "Konstantina Christakopoulou, Shibl Mourad, Maja Matarić"
publisher: "Google DeepMind, arXiv"
url: https://arxiv.org/abs/2410.08328
published: 2024-10-10
ingested: 2026-12-29
kind: paper
read: full
concepts: [embodied-control]
---

# Agents Thinking Fast and Slow: A Talker-Reasoner Architecture

**In one line:** Let a fast model stay in contact with the user while a slow one plans, connect them only through shared memory, and name the situations in which the fast one must stop and wait.

## What it says

- **Two agents.** The Talker holds the conversation and answers at once. The Reasoner does multi-step planning, calls tools and forms beliefs about the user.
- **Memory is the interface.** The Reasoner writes a structured belief state (JSON or XML) and its plan. The Talker reads the newest version available, plus the last message and the history. It may act on an outdated view, and the design accepts that.
- **Waiting is a decision.** A variable lets the Talker wait for the Reasoner. In the example it depends on the belief state: the Talker waits when the coaching phase is "planning", otherwise not.
- **The Reasoner is split by phase.** Every turn it infers which of three phases applies (understanding, goal setting, coaching plan) and runs a smaller reasoner with its own prompt and schema.
- **Same model, different job.** Both sides used Gemini 1.5 Flash; they differ in how much work they do per turn.
- **When it worked and when it did not.** An old belief was good enough early in the conversation. When the user asked for a plan or for resources before the belief had caught up, the Talker improvised an answer without tools.
- **Left open by the authors.** Deciding automatically when the Reasoner is needed, and several Reasoners writing to different parts of memory.
- **Evidence level: demo.** A sleep coaching chat agent, shown through example conversations.

## What to do with it

- Give the fast layer a typed, versioned record to read, not the planner's raw text.
- Put a time on each belief, so that the fast layer can tell "still valid" from "old".
- List the requests that must block, such as an explicit plan or a tool result. Let everything else proceed.
- When the fast layer has to wait, let it say so or perform a safe holding action.
- Test the gap directly: change the user's goal and send the next message before the slow layer has finished.

## Terms

- **Talker** — the fast agent that perceives and answers.
- **Reasoner** — the slow agent that plans, calls tools and writes beliefs.
- **belief state** — a structured estimate of the user and the situation, kept in memory for the other agent.

## Caveats

- No measurements. The paper claims lower latency but reports no latency or quality figures and has no baseline.
- The setting is turn-based chat, where nothing moves while the Reasoner thinks. For expiry of plans in a live world see [JEV-Star](2026-09-23-ma-jev-star.md) (2026).
- The time on each belief and the holding action are this note's advice, not the paper's.
- Models are from 2024; the structure matters here, not the model.
- Dated by arXiv version 1, the version read. References skipped.
