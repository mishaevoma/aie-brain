---
type: source
title: "The AI Systems of Left 4 Dead"
author: "Michael Booth"
publisher: "Valve"
url: https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf
published: 2009-10-27
ingested: 2026-12-29
kind: article
read: full
concepts: [ai-directors, live-parameters]
---

# The AI Systems of Left 4 Dead

**In one line:** Left 4 Dead's AI Director changes when threats arrive, not how strong they are: it estimates each player's stress, lets it peak, then gives the team a rest.

## What it says

- **What it watches** [shipped]. One "emotional intensity" value per Survivor. It rises with damage taken, when the player is incapacitated or dragged off a ledge, and when an Infected dies nearby (more if closer). It decays over time, but not while enemies are engaging that player. The Director acts on the highest of the four values.
- **Pacing loop.** Build Up: full threat until intensity crosses a peak threshold. Sustain Peak: 3 to 5 more seconds. Peak Fade: minimal threat until intensity leaves the peak range, so the fight in progress does not use up the rest. Relax: minimal threat for 30 to 45 seconds, or until the team has moved far enough toward the next safe room.
- **What it changes.** Minimal threat means no mobs, no new special enemies, and no wanderers until the team is calm. Specials already on the field may still attack.
- **What it leaves alone.** Boss encounters ignore the loop. Pacing suffered too much without them, and they are meant to break the rhythm.
- **Bounded randomness.** On Normal, mobs of 20 to 30 come at random intervals of 90 to 180 seconds, 75% of them from behind. Tank, Witch and Nothing are shuffled and dealt along the route with no immediate repeats.
- **Designers author, the Director chooses.** Map makers place candidate weapon caches and item groups; the Director decides which exist. Players memorised fixed enemy placement, and even several hand-made sets.
- **Small footprint.** Enemies exist only in an active area around the team, so a small pool of reused entities passes for hundreds.
- **Bots replacing players** have simulated senses, aim and reaction times. The game cheats to protect trust: they cannot deal friendly fire, never use Molotovs, and are teleported back only when no human is looking.
- **Reasons.** Each behaviour transition carries a text reason for live debugging.

## What to do with it

- Give the system that runs a shared session a crude load estimate per participant, and act on the most loaded person, not the average.
- Make rest a state of its own, start it only when the current activity has ended, and let people end it by moving on.
- Let it change timing and quantity first. Leave strength to a setting that players choose.
- Exempt the few events that carry the experience.
- Have people author the candidates and let the system pick among them.
- Store a reason with every decision.

## Terms

- **AI Director** — the group of systems that populates a level and paces its threats.
- **Structured unpredictability** — population rules that vary within limits set by designers, neither fully random nor fixed.

## Caveats

- Slides without speaker notes. The peak threshold and decay rate are not given, and there is no player data: the author calls the estimate crude and says the pacing works.
- One cooperative game for four players. Nothing here covers rivals, large groups or a persistent world.
- Date: the PDF's own metadata. The deck names no venue. The author was an invited speaker at [AIIDE-09](https://aaai.org/?p=39902), held 14 to 16 October 2009, so it was probably shown there.
- The makers of The Anacrusis said in [November 2021](https://www.nme.com/news/left-4-dead-veterans-reveal-ai-director-2-0-3097693) that this Director knew next to nothing about the player. The deck shows a coarse estimate for each one.
