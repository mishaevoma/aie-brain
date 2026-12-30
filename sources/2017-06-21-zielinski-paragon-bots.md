---
type: source
title: "Paragon Bots: A Bag of Tricks"
author: "Mieszko Zieliński"
publisher: "Epic Games; Game AI Pro 3, chapter 32, CRC Press"
url: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter32_Paragon_Bots_A_Bag_of_Tricks.pdf
published: 2017-06-21
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing]
---

# Paragon Bots: A Bag of Tricks

**In one line:** One data-driven behaviour tree plus a coarse influence map, read through spatial queries, gave a multiplayer game its stand-in players, late in production and within its server limits.

## What it says

- **Situation** [in a live game]. Bots joined this Unreal Engine 4 MOBA late, with little time and staff, around systems built for human players.
- **One tree for all heroes.** Which ability to use and which position query to run are looked up at run time, so melee and ranged heroes differ in data only.
- **Influence map.** A 2D grid of 5 × 5 m cells takes 320 kB for the whole map. Spreading influence from cell to cell cost too much on the servers. Each unit instead marks the cells within a radius: only its own cell for minions, the main ability range for heroes. This ignores walls, which hardly matters on this map. The grid is rebuilt from scratch on a regular basis.
- **What counts as danger.** Towers count only while they have no minions to shoot at, and their cells are computed once at match start. Lasting area attacks count. Brief ones do not, because no bot could react in time.
- **One test, many uses.** A single query test reads the grid to score or reject positions, which kept bots out of tower fire and away from enemy groups. The same grid cuts line-of-sight checks for minions and shows whether an area attack would hit more than one enemy.
- **Lane space.** Positions are projected onto the line between the two bases, giving progress from 0 to 1. Ranged bots prefer to stand 10 m behind the minions, and distance from the front line limits chasing.
- **Ability choice.** Designers tag abilities by target and effect. A picker skips those on cooldown or lacking energy, then spends cheap ones on minions and costly ones on heroes.
- **Deliberate shortcuts.** Ranged bots aim perfectly to make up for weaker play; easy bots get an aiming error. The opening is scripted: wait for the minions, then follow a flow field, with no path search.

## What to do with it

- Put tactical knowledge into one shared grid that queries read, instead of letting each bot scan the world.
- Start without propagation. Add it when walls decide who can reach whom.
- Compute what never moves once, and rebuild the rest on a timer.
- Log why each option was rejected, and add a command that forces one choice for testing.
- Decide openly which human limits your bots keep, such as aim.

## Terms

- **influence map** — a grid that sums how strongly each side affects every place.
- **EQS (Environment Query System)** — Unreal's tool that generates candidate places or targets, then filters and scores them.

## Caveats

- No timings and no rebuild rate are given.
- A flat grid works because the map has no walkable floors above one another.
- Dishonored 2 (described in 2021) does spread values between cells, because its guards must guess where a player ran.
- Dated by the publisher's page for the book. Crossref gives 12 July 2017 for the e-book.
