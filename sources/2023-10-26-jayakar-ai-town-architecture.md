---
type: source
title: "AI Town: Architecture"
author: "Sujay Jayakar, Ian Macartney"
publisher: "a16z-infra/ai-town, GitHub"
url: https://github.com/a16z-infra/ai-town/blob/main/ARCHITECTURE.md
published: 2023-10-26
ingested: 2026-12-29
kind: docs
read: full
concepts: [embodied-control, group-conversation]
---

# AI Town: Architecture

**In one line:** Keep one fast, single-threaded world loop, let slow model calls run outside it, and let their results come back only as inputs of the same kind that a human player sends.

## What it says

- **What it is.** The design document of an open-source starter kit for a town of talking characters, built on the Convex backend (shipped code).
- **Same inputs for all.** People and agents change the world only through named inputs such as `moveTo` or `startConversation`. Each input checks its own rules, for example that a character in a conversation cannot walk off.
- **Agent loop.** Simple rules run inside the world tick. For a model call or outside data, the agent starts an operation: a separate function that may take long, may read game state, and answers by submitting an input. An agent has one operation in progress at a time.
- **Tick and step.** The simulation advances 60 ticks per second. One step per second feeds in waiting inputs, runs a batch of ticks and saves the difference.
- **One writer.** Two steps of one world never overlap; a generation number makes a stale scheduled run fail at once. Only the engine writes the game tables.
- **Chat stays outside.** Messages stream through ordinary tables because they change often and need less delay. A typing marker keeps people and agents from talking over each other.
- **Memory.** Conversations have exactly two members. Afterwards the model writes a summary, stored with its embedding. Before the next talk the three summaries closest to a question about the partner go into the prompt.
- **Limits.** State should stay under a few dozen kilobytes. Input delay is about 1.5 seconds. Steps of 250 ms reduce it for more function calls and bandwidth.

## What to do with it

- Never let a model call hold the world loop or write world state. Give it an operation id and accept the answer as a request.
- Check every returned action against the world as it is now, since the world moved while the model was thinking.
- Give agents and people the same input path, so one set of rules covers both.
- Move chat out of the simulation if it needs faster delivery than the world step.
- Choose the step length from the delay you can accept, then look at the bill.

## Terms

- **input** — a validated request to change the world, sent by a player or an agent.
- **operation** — an agent's long-running job outside the loop.
- **step** — a batch of ticks that is loaded, run and saved together.

## Caveats

- Not meant for competitive games, by its own account. No numbers on model cost or on how many agents fit.
- The date is the last change to this file (first version 28 September 2023). Authors are taken from its commit history.
- The code is still maintained. In August 2026 [retrieved memories were moved out of the system prompt](https://github.com/a16z-infra/ai-town/pull/305), with tests for memories that look like instructions. In December 2026 [a fix for worlds that stopped accepting inputs after a long idle time](https://github.com/a16z-infra/ai-town/pull/325) was merged. The document mentions neither.
