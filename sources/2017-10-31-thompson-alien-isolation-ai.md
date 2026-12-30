---
type: source
title: "The Perfect Organism: The AI of Alien: Isolation"
author: "Tommy Thompson"
publisher: "Game Developer (community blog)"
url: https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation
published: 2017-10-31
ingested: 2026-12-29
kind: article
read: full
concepts: [ai-directors]
---

# The Perfect Organism: The AI of Alien: Isolation

**In one line:** Alien: Isolation splits control in two: a director that always knows where the player is may only send the creature somewhere, and the creature has to find the player with its own senses.

## What it says

- **Two systems** [shipped]. The macro director always knows the player's location. The micro AI runs the alien from sensors and behaviours. Now and then the director hints where to look. The alien never gets the answer, so it can be fooled, surprised and escaped.
- **Menace gauge.** Pressure is measured by closeness, not attacks. The gauge rises when the alien is a short walk away, when the player can see it, or when it is near on the motion tracker and could arrive quickly.
- **Release.** At the peak the director sends the alien to a neighbouring area or into the vents, so the player can recover and make progress.
- **Orders carry priorities.** Each job names a task, a location and a priority: finish the current action first, switch now with blended animation, or interrupt everything.
- **Staged learning.** Parts of the behaviour tree (over 100 nodes) start locked and open when the player's behaviour meets certain conditions, which looks like learning. No condition comes from an event that leads to the player's death, because the player might never find out what they did wrong.
- **Fairness limits.** The alien hears footsteps and gunshots and notices the motion tracker within about 1.5 metres. Designers can mark places it never looks at. In a 12 to 18 hour campaign it teleports twice, both times for cutscenes.
- **Deliberate inefficiency.** It visits search points in a sub-optimal order and sometimes doubles back, so it seems to doubt itself.

## What to do with it

- Separate the part that knows everything from the characters that act. Pass down an area and a priority, not the answer.
- Give characters their own limited senses, so users can predict, fool and understand them.
- Measure pressure as the user feels it, including when nothing has happened yet.
- Do not let a character get stronger from a user's failure if the user cannot see why.
- List every exception to the no-cheating rule, and keep the list short.

## Terms

- **Menace gauge** — the director's running estimate of how much pressure the alien puts on the player.
- **Front stage, backstage** — active hunting in the player's space, and withdrawal into the vents.

## Caveats

- Second-hand: adapted from a video that draws on a 2016 nucl.ai talk by Andy Bray of Creative Assembly, plus answers from Bray. The talk itself was not found. No gauge values and no player data.
- The author's [follow-up of May 2020](https://www.gamedeveloper.com/design/revisiting-the-ai-of-alien-isolation), based on modding tools, counts 36 branches at the root of the tree, where this article says around 30.
- One player, one enemy that cannot be killed. Nothing on sharing pressure among several players.
