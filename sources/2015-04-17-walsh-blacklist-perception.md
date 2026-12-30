---
type: source
title: "Modeling Perception and Awareness in Tom Clancy's Splinter Cell Blacklist"
author: "Martin Walsh"
publisher: "Game AI Pro 2, chapter 28, CRC Press"
url: http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter28_Modeling_Perception_and_Awareness_in_Tom_Clancy%27s_Splinter_Cell_Blacklist.pdf
published: 2015-04-17
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing]
---

# Modeling Perception and Awareness in Tom Clancy's Splinter Cell Blacklist

**In one line:** Delay detection with a timer the player can see, and tune senses to what the player finds believable, not to what the guard could truly see or hear.

## What it says

- **Goals.** Fairness, consistency, readable feedback and plausible intelligence. Distances and timing should be similar every time, while animations and voice lines vary.
- **Sight** [shipped]. Rays go to eight bones of the player's body, and the stance sets how many must be visible. That starts a timer, not an alarm. The vision shape around the player sets the timer's range, distance scales it linearly, and light and the guard's state count too. A growing HUD element shows how long is left to break line of sight.
- **Shape.** A cone notices too much to the sides at long range. Conviction replaced it with boxes, Blacklist with a coffin shape that widens and then narrows. The edge stays abrupt: one centimetre outside is never seen, and one centimetre inside is noticed after two seconds or so at the latest.
- **Hearing.** Each sound has a radius and a priority. Its distance is measured through a graph of rooms, doors and windows. Straight-line distance hears through walls, and calls to the sound engine were slow and caused false detections.
- **Reduced hearing on purpose.** Being heard by an unseen guard felt unfair even when it was correct. Guards who are off screen, and far enough away for it to be plausible, hear certain events at half strength. Making every sound quieter was rejected, because players could then sprint up to guards.
- **Noticing change.** A door or light in a new state creates an event with a lifetime, and the first guard to see it claims it. No other system paid off better.
- **Missing colleagues.** A guard who was in earshot for 10 seconds and then silent for 5 more triggers an investigation, with a long cooldown. No history of sightings is stored.
- **Voice lines** step from specific to generic in three tiers, so that a memorable line does not repeat.

## What to do with it

- Separate sensing from awareness: evidence fills a meter, and the bot reacts at set levels, for example by investigating first.
- Show or voice that meter. A hidden delay looks like a fault.
- Measure sound along open connections, not through walls.
- Weaken senses the player cannot check, but keep a distance inside which plausibility wins.

## Terms

- **awareness** — staged understanding of what was perceived, as opposed to the raw sensing.
- **TEAS (Tactical Environment Awareness System)** — the graph of areas and choke points laid over the navmesh.

## Caveats

- Tuned by playtesting one stealth game. Timer lengths and costs are not given.
- "Off screen" assumes one player. With several, it must be decided per player.
- Level designers tagged the areas by hand, which is harder outdoors.
- [Another chapter](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter05_Agent_Reaction_Time_How_Fast_Should_An_AI_React.pdf) in the book starts from human reaction times, about 0.2 to 0.4 seconds.
- Dated by the book's Crossref record. The PDF on the site was made in 2017.
