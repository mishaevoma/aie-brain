---
type: source
title: "Exploring HTN Planners through Example"
author: "Troy Humphreys"
publisher: "Game AI Pro, chapter 12, CRC Press"
url: http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter12_Exploring_HTN_Planners_through_Example.pdf
published: 2013-09-11
ingested: 2026-12-29
kind: article
read: full
concepts: [classical-game-ai]
---

# Exploring HTN Planners through Example

**In one line:** A hierarchical task network looks ahead without taking control away from its authors, because people write the ways to do each job in priority order and the search only picks among them.

## What it says

- Explains the planner shipped in Transformers: Fall of Cybertron (High Moon Studios, 2012), through an invented troll.
- World state is a short vector of abstract values, such as "in melee range" in place of a distance. Time-sliced sensors and finished tasks update it, and it holds only what the planner needs.
- A compound task lists methods in priority order, each with conditions and subtasks. A primitive task has conditions, one operator that does the work, and effects. The planner expands the root task depth-first, applies effects to a copy of the world state, and backtracks when a condition fails.
- It plans again only when a plan ends or fails, when there is no plan, or when a sensor changes the world state. While a plan runs, the conditions of its remaining tasks are checked against a simulated state.
- The hierarchy prunes whole branches, and there are no costs to sort. The author says this made it considerably faster than the goal-oriented planner in the studio's War for Cybertron (2010).
- Expected effects count only during planning and checking, so a plan can rely on something a sensor should confirm later, such as seeing the enemy again.
- A running plan needs a priority. The method traversal record stores which method was picked at each level, and a new plan takes over only if its picks rank equal or higher. Costs were rejected as hard to tune.
- Replanning on the plan's own effects caused a bug: after the third swing a stronger attack cancelled the recovery pause meant to give the player time. Ignoring the plan's own effects is not enough. The lasting fix was to write the reason, being tired, into the world state.
- Separate planners for upper and lower body cost performance and are hard to synchronise and debug. Starting navigation in the background, with a flag in the world state, avoids the second one.
- Planning forward allows partial plans: walk to the enemy now, choose the attack on arrival. The team split plans by hand, because splitting by time risked subtle bugs.

## What to do with it

- Give a model a menu of authored methods to choose or reorder, not a blank page.
- State what may replace a running plan. Being newer is not a reason.
- Do not replan on changes your own plan predicted.
- Write the reason for a pause or commitment into state the planner can read.
- Start long actions in the background and expose their progress, so decisions continue meanwhile.
- Plan only as far ahead as the world is likely to hold still.

## Terms

- **compound task, method** — a high-level task, and one ordered way of achieving it.
- **primitive task, operator** — a single step with conditions and effects, and the code that performs it.
- **expected effect** — a result assumed only while planning and checking.
- **method traversal record (MTR)** — the list of method choices that produced a plan, used to compare priorities.
- **partial plan** — a plan that stops early on purpose and continues after new information.

## Caveats

- No milliseconds, plan sizes or authoring hours. "Considerably faster" compares two systems from one studio.
- The planner cannot find a route nobody wrote, a limit the overview chapter of the same book points out.
- Guerrilla's planner, used from Killzone 2 to Horizon Forbidden West, does not simulate effects on world state. It passes expected results along in variables ([talk, 2024](https://guerrilla-games.com/read/htn-planning-in-decima)).
- The points about models are this brain's reading. The date is the book's in Crossref; the publisher's site says September 2013.
