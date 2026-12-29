---
type: concept
title: "Directors and game masters"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Directors and game masters

**Definition:** The part of a live experience that watches the whole session and decides what happens next and when: it paces, places, permits and narrates. It can be a set of rules (an *AI director* in game-maker's language), a person or a language model. The characters below it act; the director arranges.

## Why it matters

A director sees more than any participant and can touch all of them, so its limits matter more than its cleverness (this brain's reading). Rule-based directors have shipped since at least 2009. [Left 4 Dead, Oct 2009](../sources/2009-10-27-booth-left-4-dead-ai-systems.md) Language models now narrate and referee in released story games. Hidden Door keeps defeat and death in code. [Hidden Door on consequences, Oct 2026](../sources/2026-10-12-hidden-door-choose-your-own-demise.md) In Retail Mage the model itself ruled on what worked. [Retail Mage, Mar 2025](../sources/2025-03-13-jamtea-retail-mage.md)

| Director | Watches | May change | Keeps its hands off |
|---|---|---|---|
| [Left 4 Dead, Oct 2009](../sources/2009-10-27-booth-left-4-dead-ai-systems.md) | Stress of each player | When threats come and where supplies lie | How strong threats are |
| [Alien: Isolation, Oct 2017](../sources/2017-10-31-thompson-alien-isolation-ai.md) | Where the player is and the pressure felt | The area the creature searches | The player's exact place: the creature is not told |
| [RimWorld, Jul 2026](../sources/2026-07-19-rimworldwiki-raid-points.md) | Wealth, population, recent losses | Size of threats, bought from a budget | The cap, except for quests and one of its storytellers |
| [Helldivers 2, Feb 2024](../sources/2024-02-29-windowscentral-helldivers-game-master.md) | The shared war; staff do it | Orders, fronts, planet reinforcements, temporary gear | Who wins, by the studio's account |

## What to do

**Separate knowing from acting**

- Let the director know everything and pass down an area and a priority. Characters find people with their own senses, so they can be fooled and escaped. [Alien: Isolation, Oct 2017](../sources/2017-10-31-thompson-alien-isolation-ai.md)
- Run it at scene boundaries, and leave live reactions to a faster layer. [Façade, Jun 2005](../sources/2005-06-01-mateas-facade-drama-manager.md)

**Feed it events and a few numbers**

- Let code turn the session into a few running numbers. Left 4 Dead gives its director one stress value per player, which rises with damage and falls with time. [Left 4 Dead, Oct 2009](../sources/2009-10-27-booth-left-4-dead-ai-systems.md) RimWorld checks every 12 hours of game time how long the colony has gone without losses. [RimWorld, Jul 2026](../sources/2026-07-19-rimworldwiki-raid-points.md)
- For a model, queue events with a priority, hand them over in a batch, and drop the minor ones under load. A teammate in a shooter works this way. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) No source here describes such a feed for a director that runs on a model.

**Pace first**

- Estimate the load on each person, act on the most loaded one, and make rest a state of its own. Left 4 Dead rests for 30 to 45 seconds after a peak, or until the team has moved far enough on. [Left 4 Dead, Oct 2009](../sources/2009-10-27-booth-left-4-dead-ai-systems.md)
- Change timing and quantity before strength. [Left 4 Dead, Oct 2009](../sources/2009-10-27-booth-left-4-dead-ai-systems.md)
- Let code compute what the director may spend, with a floor, a cap and a price for each event. The director picks what to buy. Expect people to play against any number that raises difficulty. [RimWorld, Jul 2026](../sources/2026-07-19-rimworldwiki-raid-points.md)

**Let rules decide and the model tell**

- Settle defeat and death in code, and by this brain's reading prizes and scores too. Hidden Door reports that a model left to decide tends to grant whatever a player attempts. [Hidden Door on consequences, Oct 2026](../sources/2026-10-12-hidden-door-choose-your-own-demise.md)
- Give the model a tool for every random or final outcome, and tools that change state. In a simulation where GPT-4 played both the game master and the players, sessions without a dice tool could stall, and with dice alone unrealistic moves got through. Both kinds of tool together were not significantly better than dice alone. [Game master with functions, Sep 2024](../sources/2024-09-11-song-labyrinth-function-calling.md)
- Refuse impossible actions in code, from the properties of objects: a Ferris wheel does not fit into a pocket. [Hidden Door's founders, Oct 2025](../sources/2025-10-20-hiddendoor-creativity-from-authors.md)
- Build the director from parts (rules, inventory, pacing, narration), so that each can be tested or turned into code. [Concordia, Jul 2025](../sources/2025-07-10-vezhnevets-concordia-game-engine.md)
- Detect the strategies that players invent with a classifier or a structured field, store them as state, and choose the consequence before any line is written. [An LLM needs a DM, Oct 2026](../sources/2026-10-16-cole-llm-needs-a-dm.md)
- Show examples of what can be tried. [Hidden Door's founders, Oct 2025](../sources/2025-10-20-hiddendoor-creativity-from-authors.md) In playtests of a game that accepts any idea, people still searched the shop for the one right item instead of improvising. [Retail Mage, Mar 2025](../sources/2025-03-13-jamtea-retail-mage.md)
- When fresh answers are not the point, store the first one and serve it to everybody. [Infinite Craft, May 2024](../sources/2024-05-15-obrien-infinite-craft.md)

**Put a contract around power over people**

- Give each effect an ID, a target, a duration, a readiness check, a typed refusal, a stop and a dry run. Take impossible effects off the menu. [Crowd Control's message format, May 2026](../sources/2026-05-11-crowdcontrol-simplejson-structure.md)
- Publish what the director may set and what only players can settle. Helldivers 2 did so, and kept part of its list secret. [Helldivers 2, Feb 2024](../sources/2024-02-29-windowscentral-helldivers-game-master.md)
- Audit everyone who holds powers that players lack. EVE Online built an internal-affairs team after a developer took rare items. [EVE Online, Feb 2007](../sources/2007-02-09-ccp-eve-the-commitment.md)
- When talk may change the rules, limit it to a table with ranges, checked in code, and apply changes between rounds. In a lab study with 27 pairs who knew each other, people enjoyed this most when they played the changed game against each other. [PATCH FIGHTER, Oct 2026](../sources/2026-10-19-torii-patch-fighter.md)

How to ask people before acting on them is on [scripts in a live world](live-world-scripting.md). How to take back what a director changed is on [live parameters](live-parameters.md).

## Where sources disagree

- **Hide the help or announce it?** *Dynamic difficulty adjustment* changes the challenge to fit the player. In two lab studies of solo play, telling players that a game adapts raised immersion and never cancelled the benefit. [Told or not told, Dec 2018](../sources/2018-12-05-denisova-deceptive-expectations-adaptation.md) A field trial made a mobile puzzle easier for 330,000 players who had played little that week. It raised return and spending behind the scenes, and says nothing about consent. [Personalised difficulty, Jan 2025](../sources/2025-01-20-ascarza-personalized-game-design.md) Players in the lab had reservations about adaptation in multiplayer games.
- **Pace or strength?** Left 4 Dead leaves strength to a setting the player picks. [Left 4 Dead, Oct 2009](../sources/2009-10-27-booth-left-4-dead-ai-systems.md) RimWorld scales the threat itself. [RimWorld, Jul 2026](../sources/2026-07-19-rimworldwiki-raid-points.md)
- **Is a model a better director than rules?** No study found by December 2026 compares them. Evidence for rule-based directors is thin too: it rests on shipped practice in games for one player or a small team, not on tests in a lasting shared world. (This brain's reading.)

## Related

[Characters that talk to strangers](public-character-safety.md) · [Embodied control](embodied-control.md) · [Classical game AI](classical-game-ai.md) · [Agents in real time](real-time-agents.md) · [Worlds open to agents](worlds-open-to-agents.md) · [Live parameters](live-parameters.md) · [Agents and workflows](agents-and-workflows.md) · [Side effects and approvals](side-effects.md)
