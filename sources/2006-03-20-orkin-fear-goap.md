---
type: source
title: "Three States and a Plan: The A.I. of F.E.A.R."
author: "Jeff Orkin"
publisher: "Game Developers Conference 2006, Monolith Productions and MIT Media Lab"
url: https://pages.cs.wisc.edu/~dyer/cs540/handouts/gdc2006_orkin_jeff_fear.pdf
published: 2006-03-20
ingested: 2026-12-29
kind: paper
read: full
concepts: [classical-game-ai]
---

# Three States and a Plan: The A.I. of F.E.A.R.

**In one line:** Let a planner choose and order actions at run time and keep the code that performs them to a three-state machine, so new behaviour means adding a goal or an action, not rewiring transitions.

## What it says

- F.E.A.R. (shipped 2005) gives each character a state machine with three states: Goto, Animate and UseSmartObject, the last being a data-driven Animate. A planner decides which state to enter and with what parameters. It uses A*, the same search that finds paths.
- The motive was workload: one AI programmer, many characters. No single behaviour needed a planner, but the combination had become unmanageable.
- In the studio's earlier games (No One Lives Forever 2, Tron 2.0) every goal held its own state machine, and over two years these became a risk to the project.
- Goals compete, and the planner serves the highest-priority one it can satisfy. A soldier, an assassin and a rat given the same two goals behave differently because their action sets differ. The rat cannot attack, finds no plan and goes back to patrolling.
- Four changes made textbook STRIPS planning practical: a cost per action, a fixed-size array of four-byte values as world state, preconditions that run code only when asked (such as a search for an escape path), and effects that take time to come true.
- World state has one slot each for target and weapon, filled by separate attention systems outside the planner.
- Failures are remembered and feed the next plan. A character who cannot open a blocked door tries kicking it, then dives through the window.
- Flying drones were added late and cheaply by combining the ghost's movement with the soldier's weapon actions.
- Squads are a separate layer. A coordinator groups nearby characters, runs at most one squad behaviour per group, sends orders and checks progress every tick. An order is one more goal to weigh, so a character may flee instead. What looked like flanking was a by-product of going to whatever valid cover was available.
- Dialogue is chosen after the decision, to make intent visible. The line asking for reinforcements has no mechanism behind it.

## What to do with it

- Expose a few parameterised execution states and let the planner, or a model, fill in the parameters.
- Pass instructions from a slower layer as goals with a priority. Let survival outrank them, and report failure back up.
- Record what failed and feed it to the next planning step.
- Narrow the planner's view first: choose target and weapon outside it.
- Spend effort on showing intent. A spoken line can do as much as a new behaviour.

## Terms

- **goal-oriented action planning (GOAP)** — run-time search for the cheapest chain of actions that satisfies a goal.
- **goal set, action set** — the goals a character may pursue and the actions it may use.
- **procedural precondition** — a check that runs in code only when the planner considers an action.
- **working memory** — the shared store through which goals and actions exchange facts.

## Caveats

- Gives no CPU time, plan length or planning rate. A [later chapter](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter13_Optimizing_Practical_Planning_for_Game_AI.pdf) (Jacopin, Game AI Pro 2, 2015) puts such planners at under one plan per second per character, with plans of at most four actions.
- Planning covered individuals only. Squad logic was ad hoc, and the author names hierarchical task networks as the next step.
- Other teams later dropped planners because designers found them opaque or wanted more direct control ([Merrill, 2013](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter10_Building_Utility_Decisions_into_Your_Existing_Behavior_Tree.pdf); [Zubek, 2017](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter34_1000_NPCs_at_60_FPS.pdf)).
- Written by the system's author. The remarks on models are this brain's reading.
- Read from a university-hosted copy. The session day was not found, so the date is the first day of GDC 2006 (20 to 24 March).
