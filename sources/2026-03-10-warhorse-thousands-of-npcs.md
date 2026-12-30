---
type: source
title: "Supporting thousands of NPCs in Kingdom Come: Deliverance & Kingdom Come: Deliverance 2"
author: "Petr Smrček"
publisher: "Warhorse Studios, Game Developers Conference 2026"
url: https://media.gdcvault.com/gdc2026/Slides/Petr_Smrcek_SupportingThousandsOfNPCsInKingdomComeDeliveranceAndKingdomComeDeliverance2.pdf
published: 2026-03-10
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing, classical-game-ai]
---

# Supporting thousands of NPCs in Kingdom Come: Deliverance & Kingdom Come: Deliverance 2

**In one line:** Keep every character in the world, but simulate only a fixed number of them fully: three AI detail levels, filled by budget, let a city of about 1,400 run at 60 FPS.

## What it says

- **Scope** [shipped, 2025]: 2,400 NPCs that always exist on two 4 × 4 km maps, 1,400 of them in one city.
- **Before.** The first game's AI update took over 10 ms per frame, 5.5 ms of it behaviour trees, so it moved to its own thread with changes to the world deferred. Result: about 600 NPCs at 30 FPS, some unloaded, and scripts bloated with branches for distant characters.
- **Three levels.** Close: 70 visible NPCs, up to 150 m. Middle: up to 400 NPCs or 600 m, fully simulated with exact position and state, so that promotion is quick. Far: heavily reduced.
- **Far is separate code.** Position is right to about 10 m, movement uses only paths, routines are configured in script but chosen in code, and nothing is perceived. A crime moves NPCs up to Middle. Memory falls to under 50 kB per character, about a quarter.
- **Choosing levels.** Every frame NPCs are ranked by distance with hysteresis, and levels fill by budget as well as by thresholds. A switch runs in stages and has its own budget, because an NPC in transition still holds resources.
- **Level design helped.** The city kept the limit of 70, so early layouts avoided long streets and see-through fences and were split into visibility areas of about 100 m².
- **Cost afterwards:** behaviour trees 2.6 ms (−50%), NPC update 0.6 ms (−60%), perception 0.7 ms (unchanged), detail handling 0.8 ms (+130%), navigation 0.7 ms (+600%).
- **Exception.** Animals have no identity, so they are only spawned, which halves the NPC count.

## What to do with it

- Fix the cap on fully simulated bots first, then design spaces and events that never show more.
- Write distant behaviour as its own cheap code, not as branches inside the full script.
- Keep a middle level that is simulated but unseen, so that promotion needs no visible set-up.
- Rank within a budget, with hysteresis, and budget the transitions too.
- Profile the detail system itself. Here it more than doubled while the total fell.

## Terms

- **AI LOD** — how much of a character's thinking, sensing and body is simulated, decided per character.
- **hysteresis** — a margin that stops a character from flipping between levels at a boundary.

## Caveats

- Single-player: distance is measured to one person. Many players would have to share the budget.
- Hardware is not stated, and the parts listed for the first game add up to slightly less than its total.
- Read from the slides only, so the reasoning between bullet points is missing.
- Other work ranks characters by what a player would notice (LOD Trader, 2013) instead of by distance.
- Dated by the session day in the archived GDC schedule. The PDF was exported on 25 March 2026.
