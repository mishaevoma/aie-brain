---
type: source
title: "The Making of the Official Counter-Strike Bot"
author: "Michael Booth"
publisher: "Turtle Rock Studios, Game Developers Conference 2004"
url: https://media.gdcvault.com/gdc04/slides/making_of_official.pdf
published: 2004-03-22
ingested: 2026-12-29
kind: article
read: full
concepts: [believable-bots]
---

# The Making of the Official Counter-Strike Bot

**In one line:** A believable, fair shooter bot perceives, turns, hears and reacts under human-like limits, and some of those limits double as its difficulty settings.

## What it says

All of this describes a shipped product.

- **Limited view.** Looking is separate from moving, and a bot sees only what is in its field of view. So choosing where to look is a behaviour of its own: the current victim, hiding spots, the last known enemy position, approach points, noises, ladders.
- **Imprecise hearing.** The position of a heard noise is randomised, and noises are ranked.
- **Smooth turning.** View angles follow a spring and damper model with accelerations. The spring gets stiffer when aiming.
- **Aiming.** Choose a point on the victim, add an offset that is redrawn periodically according to skill, add view drift, then turn towards the result.
- **Danger.** When a teammate dies, nearby areas of the navigation mesh gain danger, which fades over time. Path search counts it as a cost, weighted by personality, so routes change from round to round.
- **Morale** rises with kills, completed objectives and winning, falls with dying and losing, and decides between rushing and camping.
- **Difficulty.** Easy means slow reactions, terrible aim, a substantial extra delay before firing and poor weapon choices. Hard drops the extra delay. Expert has excellent aim but reaction times that are still human.
- **Radio chatter.** Bots announce plans and report what they see. Rules: do not talk over friends, do not repeat yourself or a teammate, do not talk too much, never use the same phrase twice in a row.
- **Respect for the player.** Bots leave key objectives to humans by default and sometimes praise a kill. They are not good at avoiding flashbangs, on purpose.
- **Getting stuck.** If average speed over a short window is too low, wiggle at random, then jump.
- **Effort.** The last 10% takes 90% of the time. Players explain away most odd behaviour, but plainly mindless behaviour breaks the illusion.

## What to do with it

- Put human limits into perception and control, not only into the choice of action. Otherwise every decision arrives too fast and too precisely.
- Expose reaction time, extra attack delay and aim offset as data, and build skill levels from them. Personality adds traits of its own: aggression, teamwork, morale, favourite weapons.
- Let recent events change the costs in planning. It is a cheap source of variety that makes sense to players.
- Give speech its own budget and repetition rules.
- Detect being stuck from outside, by measuring progress.

## Terms

- **approach point** — a place from which enemies are likely to arrive, worth watching.
- **view drift** — small wandering of the view added on top of aiming.

## Caveats

- Slides only, without notes or demo videos. They give no numbers for reaction times or aim, and no player data.
- "Still human" is the author's description. The [bot profile file](https://raw.githubusercontent.com/SteamDatabase/GameTracking-CS2/master/game/csgo/pak01_dir/botprofile.db) in today's Counter-Strike 2 lists an elite template with a 0.05 second reaction time.
- Written for bots that replace players in short rounds, long before language models.
- The exact session day is unknown. 22 March 2004 is the first day of that year's conference, and the file was made on 20 February 2004.
