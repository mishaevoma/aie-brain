---
type: source
title: "Overview of State Tree in Unreal Engine"
author: "Epic Games"
publisher: "Epic Developer Community, Unreal Engine 5.9 documentation"
url: https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-state-tree-in-unreal-engine
published: 2026-12-18
ingested: 2026-12-29
kind: docs
read: full
concepts: [classical-game-ai, embodied-control]
---

# Overview of State Tree in Unreal Engine

**In one line:** StateTree chooses the way a behaviour tree does, but only when a transition fires, so staying with a decision is the default and interrupting it has to be declared.

## What it says

- StateTree is Epic's general-purpose hierarchical state machine. It joins the selectors of behaviour trees to states and transitions, and is not only for characters: one example is a time-of-day system.
- Selection starts at the root, tests each state's enter conditions and walks down to a leaf. A parent whose children all fail is not selected.
- Choosing a leaf activates every state on the path from the root. Their tasks run concurrently, and the first to finish triggers a transition.
- The stated contrast: behaviour trees, in general, keep running selection after a state is chosen. StateTree runs it on demand, when a transition asks for it.
- Transitions fire on completion, success, failure or a condition. Only those marked Tick are tested every tick. They are checked from the leaf up to the root, so shared interrupts can sit on a parent. Failures are also handled upwards.
- Data is bound explicitly: parameters, context data set by the schema, evaluators, global tasks, and outputs of tasks in parent states.
- A companion page on [selectors](https://dev.epicgames.com/documentation/en-us/unreal-engine/statetree-selectors-overview) (October 2026) lists six ways to select, including in order, at random, by highest utility, and at random weighted by utility. Utility comes from considerations scored 0 to 1. AND takes the lower score, OR the higher, and a weight multiplies the result.

## What to do with it

- Use it as the commitment layer. For each state, list what may interrupt it.
- Mark few conditions Tick. Each one costs time and is a chance to dither.
- Let an outside planner or model change a parameter or a consideration's input. Keep the transition rules in the tree.
- Add your own cooldown or margin to utility selection. Neither page describes one.

## Terms

- **enter condition** — a test that must pass before a state can be selected.
- **transition** — a rule that starts selection again at a target state.
- **evaluator** — a component that exposes outside data to the whole tree.
- **schema** — the setting that decides which context data a tree receives.
- **consideration** — a node that scores one aspect of a state between 0 and 1.

## Caveats

- Vendor documentation that claims high performance and gives no figures.
- Epic's [Behavior Tree page](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine-overview), with the same date, says Unreal's trees are event-driven and do not walk the whole tree every tick, so the contrast is weaker inside Unreal than it sounds.
- No Epic statement was found that StateTree replaces Behavior Tree. Third-party posts say so. One, from a seller of StateTree templates ([StraySpark](https://www.strayspark.studio/blog/state-tree-vs-behavior-tree-ue5-7-migration-2026), April 2026, Unreal 5.7), reports 0.011 ms against 0.042 ms per agent per tick.
- The 5.9 release notes (10 December 2026) add a forced transition that skips enter conditions.
- The advice on models is this brain's reading. The date is the page's, and the page is updated in place.
