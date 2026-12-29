---
type: concept
title: "Classical game AI"
updated: 2026-12-29
reviewed: 2026-12-29
status: settled
---

# Classical game AI

**Definition:** Hand-built decision-making for game characters: state machines, behaviour trees, planners and scoring. It runs in microseconds to milliseconds, does what its authors allowed, and is the layer that learned and language-model bots stand on.

## Why it matters

Shipped games stack a rare, expensive chooser on a cheap executor. Most of the craft lies in deciding when the chooser may interrupt. Language models moved into the chooser's seat, and the questions about commitment, fallback and authoring stayed the same.

| Form | How it chooses | Good at | Weak at | Shipped example |
|---|---|---|---|---|
| Behaviour tree | First relevant child in a fixed order | Exact priorities, readable by designers | Shades of preference | [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) |
| Planner over actions (GOAP) | Searches for the cheapest chain of actions to a goal | New combinations without new wiring | Control over what comes out | [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md) |
| Task network (HTN) | Expands authored methods in priority order | Looking ahead while authors keep control | Any route nobody wrote | [Fall of Cybertron, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md) |
| Utility scoring | Highest product of normalised inputs | Many options, shades of situation | Near ties that flicker | [Guild Wars 2, Jul 2017](../sources/2017-07-12-lewis-utility-considerations.md) |

## What to do

**Choose rarely, check often**

- Split an expensive choice into a wide search that runs seldom and a cheap check that runs often. In Mafia III some enemies searched for a position every twelve seconds and re-scored it five times a second. [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Give the checker its own criteria, and fall back to a calm default when a choice collapses. Choosing again in mid-move looked erratic. [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Do not plan again because of effects your own plan predicted. [HTN planners, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md)

**Protect commitment**

- State what may replace a running plan. Being newer is not a reason. [HTN planners, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md)
- Let events propose and not command: add an option at one fixed place for a second or two, so that higher priorities are still asked first. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md)
- Give every action a longest duration and a cooldown from the start. A bonus for the current choice only moves the point where a character starts to flicker. [Guild Wars 2, Jul 2017](../sources/2017-07-12-lewis-utility-considerations.md)
- Declare interrupts state by state. [StateTree, Dec 2026](../sources/2026-12-18-epic-statetree-overview.md)

**Keep authors in charge**

- Offer designers a small set of approved behaviours and styles, and check that every combination leaves something to run. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md)
- Let variants inherit from a base and store only the differences. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Draw every candidate and its score in the world before you tune anything. [Mafia III, Jan 2022](../sources/2022-01-03-holba-mafia-3-enemy-ai.md)
- Make intent audible. In F.E.A.R. a line that calls for reinforcements has no mechanism behind it and still reads as tactics. [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md)

**Put a slow thinker on top** (this brain's reading of the sources above and below)

- Send goals, roles, weights or a pick from a short list. Insert them at a fixed priority with a time limit, below survival, and let the executor refuse and say why. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md)
- Do not expect the model to win more. Electronic Arts researchers let a language model pick skills twice a second in a small team game. A hand-written tree won 51.5% to 46.4%, yet nine of 15 players found the model's team the most human. [LLM planner over skills, Jun 2026](../sources/2026-06-18-hosch-llm-planner-rl-skills.md)

## Where sources disagree

- **Fixed order or scores?** The Halo 2 paper calls exact priorities by score almost impossible at twenty or more options. [Halo 2, Mar 2005](../sources/2005-03-11-isla-halo-2-behaviour-tree.md) Guild Wars 2 shipped scoring with vetoes, presets and a tuning tool. [Guild Wars 2, Jul 2017](../sources/2017-07-12-lewis-utility-considerations.md) Both can hold: order for what must always win, scores for choices between similar options.
- **Is a planner worth it?** It saved a team with one AI programmer. [F.E.A.R., Mar 2006](../sources/2006-03-20-orkin-fear-goap.md) A later studio left goal planning for task networks, because authors keep more control and it ran faster. [HTN planners, Sep 2013](../sources/2013-09-11-humphreys-htn-planners.md)
- **Do trees really re-run every tick?** Epic contrasts StateTree with trees that keep selecting. Its own Behavior Tree page says that Unreal's trees are event-driven. [StateTree, Dec 2026](../sources/2026-12-18-epic-statetree-overview.md)

## Related

[Bot movement and sensing](bot-movement-and-sensing.md) · [Embodied control](embodied-control.md) · [Learned game agents](learned-game-agents.md) · [Agents and workflows](agents-and-workflows.md)
