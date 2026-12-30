---
type: source
title: "NPC Technical Rundown"
author: "Hypixel Studios"
publisher: "Hytale"
url: https://hytale.com/news/2026/2/npc-technical-rundown
published: 2026-02-11
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing, classical-game-ai]
---

# NPC Technical Rundown

**In one line:** In a block world that players can rebuild at any time, the usual pathfinding shortcuts are gone, so the studio keeps path search switched off as much as it can and accepts characters that do less.

## What it says

- **State of the game.** Written before the early access release and published after it. The studio lists its own gaps openly.
- **Behaviour as data.** Every character has a role: a nested list of instructions in JSON. Each instruction pairs a sensor (a test of the world) with actions or movement. The first one that matches runs, and by default nothing after it is looked at, which keeps deep lists readable. More than 150 ready-made elements exist, written in Java.
- **A second system for fights.** Every possible attack has conditions such as low health or a close enemy, and the actions are weighed against each other. This gives livelier fights with less configuration. It is harder to learn, less predictable and slower.
- **Path search is the bottleneck.** The world is generated, can change anywhere, and offers no known terrain to prepare for. The search is slow enough that not every character may use it all the time.
- **What they left out because of that.** Characters do not jump gaps while chasing a player. Jump points cannot be placed in advance, and every extra block of jump distance makes each search much more expensive.
- **Admitted gaps.** Poor positioning in fights, no proper avoidance or flocking, and tools that mostly mean editing text files and reading long logs.
- **What helped modders.** Commands that draw a character's senses, targets, leash and group in the world.

## What to do with it

- In a world that people rebuild, count path searches as the scarce resource. Use direct movement first and search only when it fails.
- Price every movement ability by what it adds to a search.
- Use an ordered list of rules for ordinary life and weighed scores for fights.
- Build the views that draw senses and targets before you open the system to others.

## Terms

- **role** — the data file that defines how a character behaves, moves and looks.
- **sensor** — a test of the game state that decides whether an instruction may run.
- **combat action evaluator** — the scoring system for fights.

## Caveats

- No timings and no character counts. "Slow" is the studio's word.
- Most of the post was written before the early access release, and it treats the limits on path search as temporary. A new one was in development, and later updates were not checked here.
- No individual author is named.
