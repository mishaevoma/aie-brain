---
type: source
title: "How Midnight's Upcoming Game Changes Will Impact Combat Addons"
author: Blizzard Entertainment
publisher: World of Warcraft news
url: https://worldofwarcraft.blizzard.com/en-gb/news/24244638/how-midnights-upcoming-game-changes-will-impact-combat-addons
published: 2025-10-23
ingested: 2026-12-29
kind: article
read: full
concepts: [live-world-scripting]
---

# How Midnight's game changes affect combat addons

**In one line:** After two decades of letting player-written scripts read combat data, World of Warcraft now lets them show that data in any form they like and forbids them to compute with it.

## What it says

- **The goal.** Addons should not decide for the player in combat. They may still restyle almost everything on screen and present the same facts in another way.
- **How it is enforced.** In patch 12.0.0 combat functions return *secret values* to code that is not the game's own. The [community reference](https://warcraft.wiki.gg/wiki/Secret_Values) lists the rules: such code may store a secret value, pass it on, join it into a text and hand it to approved display functions. It may not compare it, calculate with it or use it as a key. A breach raises an error at once.
- **Restrictions depend on the situation.** Many values become secret only in combat, during a boss encounter or in a match against other players. Some spells are marked as always or never secret.
- **Tight first, then looser.** The alpha began with the most restrictive version. Blizzard then opened single functions after feedback from addon authors.
- **Replace what is taken away.** The base interface gained a boss timeline, clearer healer frames and spoken combat alerts, because players had relied on addons for these.

## What to do with it

- Decide separately what a script may *show* and what it may *act on*. One permission for "read" is too coarse where fairness matters.
- Enforce the rule in the value itself, so that no review of the script is needed.
- Tie a restriction to the state of the game, not to the script for all time.
- Start strict in a test world and loosen with the authors. Going the other way takes tools from people who built on them.
- The same idea fits an agent that plays with people: it can repeat a hidden fact it was given for display only if you let it, so keep the fact out of its input. That is this note's reading.

## Terms

- **Secret value** — a value that untrusted code can carry and display but not inspect.
- **Taint** — the engine's mark on any execution that has touched code from outside.

## Caveats

- Published during the alpha test and labelled as subject to change. Later patches (12.0.1 to 12.2.0) adjusted many of the conditions; the [community reference](https://warcraft.wiki.gg/wiki/Secret_Values) lists the changes. Patch 12.1.0 has [its own note](2026-06-18-blizzard-wow-aura-containers.md).
- The details of enforcement come from the community reference, of which the main rules and the table of conditions were read.
- Client-side interface scripts, not server-side world scripts.
