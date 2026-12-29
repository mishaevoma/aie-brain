---
type: source
title: "PSECS — a postmortem"
author: "Ryan Brooks"
publisher: "psecsapi.com"
url: https://www.psecsapi.com/
published: 2026-09-30
ingested: 2026-12-29
kind: article
read: full
concepts: [worlds-open-to-agents]
---

# PSECS — a postmortem

**In one line:** A space game that people played only through their AI agent worked technically and failed as a game, because the agent took over the planning that was supposed to be the fun.

## What it says

- **What it was (shipped, then closed).** A persistent multiplayer economy of mining, research, manufacturing, trade and combat without any graphical client. Players connected over MCP, REST or the command line, which in practice meant telling an AI assistant what their corporation should do. It was public from April to September 2026.
- **How it got there.** It began in 2024 as a test of whether Microsoft Orleans, a server framework built on virtual actors, could carry a lasting world. Scripted play came next, and the MCP server came in late 2025. The server side held up throughout.
- **The numbers.** 33 accounts, 16 corporations, 12 that mined anything, 3 that got past the first research, and two of those belonged to the developer. No manufacturing job, no battle, no trade between players. Two corporations listed 38 items and sold none.
- **First cause: the player only approves.** Once the agent handled mining, research, cargo and routes, the human signed off decisions. The author calls that management work, not play.
- **Second cause: the agent solves the puzzle at once.** It read the whole technology tree and computed a path. A design that can challenge such an agent needs far more connected systems and many more players.
- **Third cause: empty waiting.** Resources lasted 96 to 192 hours and travel took real time. In a busy world other players fill such gaps. Here nobody did.
- **Fourth cause: a long solitary start** before anything tense could happen.
- **Building with agents.** The second half of the code took three months with coding agents, after a first half written by hand over a couple of years.

## What to do with it

- Before you add an agent, list the decisions a player enjoys. Keep those with the player and automate the chores around them.
- Test the loop with one real player and a competent agent. If the player only says yes, redesign it.
- Do not count on other players to fill long timers until there are other players.
- Track a funnel from the first day: joined, acted, came back, dealt with somebody else.
- Bring the first tense moment forward to the first session.

## Terms

- **virtual actor** — a small object with its own state that the server framework loads, saves and addresses for you.

## Caveats

- One developer, one small game, 33 accounts. The causes are the author's judgement, not an experiment. Little reach is a rival explanation, which the author rejects because people dropped out so early.
- The text says that everybody who arrived founded a corporation, while the table shows 16 of 33 accounts.
- The page has no date. It says the game closed in September 2026, so the last day of that month is used. The author's name comes from the personal site that the page links to.
- It gives no figures on model use or cost.
