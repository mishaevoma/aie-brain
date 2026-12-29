---
type: source
title: "Open-world Enemy AI in Mafia III"
author: "Jiri Holba, Gael Huber"
publisher: "Game AI Pro Online Edition 2021, chapter 16"
url: http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter16_Open-world_Enemy_AI_in_Mafia_III.pdf
published: 2022-01-03
ingested: 2026-12-29
kind: article
read: full
concepts: [classical-game-ai]
---

# Open-world Enemy AI in Mafia III

**In one line:** Run each part of a decision at its own rate: search widely but rarely, re-check the chosen option often, and leave precise execution to code that runs every frame.

## What it says

- In Mafia III (shipped), a behaviour tree joins separate systems for perception, cover, position selection, target selection and shooting.
- Position selection multiplies scoring functions, so any of them can pull a spot down to zero.
- Cost is cut in stages. A standard enemy considers all cover plus 120 open points within fifteen metres, up to 300 candidates. The best fifty get ray casts, and the best twenty of those a full path search.
- Choosing is separate from checking. Some characters searched for a new position only once in twelve seconds but re-scored the chosen one five times a second. The check uses a different set of functions: path distance drops out, and time already spent in the position comes in.
- When the score of a chosen spot drops suddenly, usually by 50%, while the character is on the way, it stops and falls back to default behaviour in the open. Picking another spot mid-move looked erratic.
- The tree updates too rarely for shooting. It hands a target and some final checks to code that runs every frame and may hold fire: minimum aiming time, an ally in the way, or a moment when the player is protected.
- Small decision trees return a hint about what to do in cover or in the open, and the behaviour tree carries it out. A new tactic does not touch the tree.
- Inheritance kept eighteen base enemy types and 120 variations maintainable.
- Advice: draw every candidate and its score on screen, and start with few scoring functions.

## What to do with it

- Split every expensive choice into a rare search and a cheap frequent check, and define in advance what cancels it. This fits a language model as the chooser.
- Give the checker its own criteria.
- When a choice collapses, fall back to a calm default, then choose again.
- Pass a fast system a target plus vetoes, not single actions.
- Filter candidates in rising order of cost before the most expensive judge sees them.

## Terms

- **archetype** — an enemy type described by inheritable data.
- **tactic** — the data that says how an enemy fights: its scoring functions and decision trees.
- **scoring function** — a function that turns one fact about the game into a number.
- **validation function** — a last check that can stop a shot in the current frame.

## Caveats

- No CPU timings. The tree's own rate is not stated, only that it is too low for shooting.
- The twelve-second interval applied to some characters, not all. A couple of systems shipped hard-coded.
- Early filtering can discard the best position. A development build flagged such cases for debugging.
- The link to language models is this brain's reading.
- The publisher lists the volume as December 2021. The date used is the file's last-modified date on the site.
