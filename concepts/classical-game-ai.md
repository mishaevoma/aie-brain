---
type: concept
title: "Classical game AI"
updated: 2026-12-29
reviewed: 2026-12-29
status: settled
---

# Classical game AI

**Definition:** Hand-built decision-making for game characters: state machines, behaviour trees, planners and scoring. It answers at once, does only what its authors allowed, and is the layer that many language-model bots stand on.

## Why it matters

Every form below separates choosing an action from carrying it out, and shipped games differ in how often they choose. In Halo 2 a more important behaviour may interrupt on any later tick. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) In Mafia III, also under a behaviour tree, some enemies searched for a new position only every twelve seconds. [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md) This brain's reading: a slow model fits only the choices that are made seldom. Commitment, fallback and authoring raise the same questions either way.

The forms are old and still in use. The robots of Arc Raiders, released in October 2025, learned only how to walk; behaviour trees and scoring choose where they go. [Arc Raiders, Mar 2026](../sources/2026-03-31-singh-blom-arc-raiders-locomotion.md)

| Form | How it chooses | Good at | Weak at | Shipped example (date of the write-up) |
|---|---|---|---|---|
| Behaviour tree | First relevant child in a fixed order | Exact priorities, readable by designers | Shades of preference | [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) |
| Planner over actions (goal-oriented action planning, GOAP) | Searches for the cheapest chain of actions to a goal | New combinations without new wiring | Control over what comes out | [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md) |
| Hierarchical task network (HTN) | Expands authored methods in priority order | Looking ahead while authors keep control | Any route nobody wrote | [HTN planners, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md) |
| Utility scoring | Highest score from several normalised inputs, often multiplied | Many options, shades of situation | Near ties that flicker | Guild Wars 2: Heart of Thorns [Guild Wars 2, Jul 2017](../sources/2017-07-12-lewis-utility-considerations.md) |

## What to do

**Choose rarely, check often**

- Split an expensive choice into a wide search that runs seldom and a cheap check that runs often. In Mafia III some enemies searched for a position every twelve seconds and re-scored it five times a second. [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Give the checker its own criteria, and fall back to a calm default when a choice collapses. Choosing again in mid-move looked erratic. [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Do not plan again because of effects your own plan predicted, and write the reason for a pause into the state. In one game a new plan cancelled the rest that was meant to give the player time. [HTN planners, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md)
- Give characters that nobody is near a small script of their own, not extra branches in the full one. With that and a cap on full simulation, behaviour trees in Kingdom Come: Deliverance 2 took 2.6 ms, about half of what they took in the first game. The hardware is not stated. [Thousands of NPCs, Mar 2026](../sources/2026-03-10-warhorse-thousands-of-npcs.md)

**Protect commitment**

- State what may replace a running plan. Being newer is not a reason. [HTN planners, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md)
- Let events propose and not command: add an option at one fixed place for a second or two, so that higher priorities are still asked first. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md)
- When two actions score alike, add one more input to one of them. A bonus for the current choice, a longest duration and a cooldown are useful from the start, but they only move the point where a character begins to flicker. [Guild Wars 2, Jul 2017](../sources/2017-07-12-lewis-utility-considerations.md)
- Declare interrupts state by state. [StateTree, Dec 2026](../sources/2026-12-18-epic-statetree-overview.md)

**Keep authors in charge**

- Offer designers a small set of approved behaviours and styles, and check that every combination leaves something to run. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md)
- Let variants inherit from a base and store only the differences. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Draw every candidate and its score in the world before you tune anything. [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Make intent audible. In F.E.A.R. a line that calls for reinforcements has no mechanism behind it and still reads as tactics. [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md)

**Put a slow thinker on top** (this brain's reading of the sources above and below)

- Send goals, roles, weights or a pick from a short list. Insert them at a fixed priority with a time limit, below survival, and let the executor refuse and say why. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md)
- Expect variety from a model before you expect more wins. Electronic Arts researchers let Gemma 3 27B assign four learned skills about twice a second in a small team game. Against a hand-written tree it won 46.4% to 51.5%, which is not a significant gap. Against people it won 25.6% of rounds and the tree 13.3%. Nine of 15 players found the model's team the most human. [LLM planner over skills, Jun 2026](../sources/2026-06-18-hosch-llm-planner-rl-skills.md)

## Where sources disagree

- **Fixed order or scores?** The Halo 2 paper calls exact priorities by score almost impossible at twenty or more options. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) Guild Wars 2: Heart of Thorns shipped scoring with vetoes and presets, and its author advises a tool with sliders. [Guild Wars 2, Jul 2017](../sources/2017-07-12-lewis-utility-considerations.md) Hytale uses both: an ordered list of rules for ordinary life, weighed scores for fights. Its studio says that scores give livelier fights with less configuration, but are harder to learn, less predictable and slower. [Hytale, Feb 2026](../sources/2026-02-11-hytale-npc-rundown.md) This brain's reading: order for what must always win, scores for choices between similar options.
- **Is a planner worth it?** It was chosen to save work in a team with one AI programmer. [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md) Another studio replaced goal planning with task networks and reports that they ran considerably faster, without figures. [HTN planners, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md)
- **Do trees really re-run every tick?** Epic contrasts StateTree with trees that keep selecting. Its own Behavior Tree page says that Unreal's trees are event-driven. [StateTree, Dec 2026](../sources/2026-12-18-epic-statetree-overview.md)

## Related

[Bots as opponents and companions](believable-bots.md) · [Bot movement and sensing](bot-movement-and-sensing.md) · [Embodied control](embodied-control.md) · [Learned game agents](learned-game-agents.md) · [Agents and workflows](agents-and-workflows.md)
