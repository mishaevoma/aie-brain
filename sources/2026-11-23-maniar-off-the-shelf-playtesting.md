---
type: source
title: "Off-the-Shelf Autonomous Agents for Game Playtesting"
author: "Ayush Maniar, Eryk Banatt"
publisher: "Riot Games; arXiv"
url: https://arxiv.org/abs/2611.31570
published: 2026-11-23
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation, verification]
---

# Off-the-Shelf Autonomous Agents for Game Playtesting

**In one line:** Let a language model work out once how to finish a quest, turn that run into a script, and replay the script on every later build without calling a model.

## What it says

- **Setting.** Buddy, a playtesting agent from Riot Games, plays Dogwood, an unpublished single-player 3D role-playing sandbox in Godot. [demo] No training, walkthrough or custom harness: an ordinary model runs inside Hermes Agent or Codex CLI and acts through game tools such as "go to" and "talk to".
- **Every action reports back.** A move returns arrival or failure plus fresh world state, so the agent notices when a wall stopped it.
- **Playing through.** Given only "win the game", 12 of 14 listed runs completed all 18 milestones. The median cost per run was $0.49 to $0.93 with four cheaper models and $13.60 with GPT-6 Astra. Runs took 22 to 155 minutes. Combat was switched off.
- **Finding bugs.** The agent files a ticket with what it expected, what it saw and whether it is blocked; the engine adds position, quest state, time and a screenshot. On 48 planted bugs GPT-6 Astra and Gemini 4 Argon each found 31 (64.6%), GPT-6.1 Sol 54.2% and GPT-6 Luna 43.8%.
- **False alarms.** Between 0% and 10.7% of reports were rejected. The agents also found 3 to 11 bugs nobody had planted.
- **From run to regression test.** A coding agent rewrites a successful run as a task tree of 22 action types and 32 state checks, then runs and repairs it until it passes. The whole game replays in 7.6 minutes with no model.
- **What broke the scripts:** recorded coordinates for characters who move, and references to a particular inventory slot or item id.

## What to do with it

- Pay for the model once per quest, then run the saved script on every build. Call the model again when the script fails.
- Give state checks three answers: true, false and unknown. A character that has not appeared yet is not proof of anything.
- Write saved steps against names and roles, not coordinates or ids.
- Add a one-call "report a problem" tool to any agent that uses your product, and let the system attach the evidence.
- Expect misses. The best models still missed about a third of the planted bugs.

## Terms

- **hierarchical task network** — a tree that breaks a goal into tasks and offers alternative ways to do each one, chosen by current conditions.
- **augmented precision** — the share of reports confirmed as real, counting bugs nobody planted.

## Caveats

- A small game made for this research and a few runs per model. It is not evidence from a shipping Riot game.
- Reports were judged by another language model with the source code and answer key; no human check is described. Failures of the tools themselves were left out of the count.
- Acting through game state skips menus, input handling and timing, so bugs there stay hidden.
- One of the two failed runs used a DeepSeek model that is missing from the paper's main results table.
- Dated by arXiv version 1. Preprint.
