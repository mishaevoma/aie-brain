---
type: source
title: "Raid points"
author: "RimWorld Wiki contributors"
publisher: "RimWorld Wiki"
url: https://rimworldwiki.com/wiki/Raid_points
published: 2026-07-19
ingested: 2026-12-29
kind: docs
read: full
concepts: [ai-directors]
---

# Raid points

**In one line:** RimWorld turns a colony's wealth, population and recent losses into a capped budget, and the storyteller spends that budget on threats with fixed prices.

## What it says

- **Formula** [shipped]. Raid points = (wealth points + pawn points) x difficulty x starting factor x adaption factor. The floor is 35 and the cap 10,000. A point is worth about one unit of combat power: 180 points can buy three Warriors at 60.
- **Wealth.** The curve gives nothing up to a wealth of 14,000, 2,400 points at 400,000 and 4,200 at 1,000,000, and stays flat after that. Buildings count at half their value.
- **Population.** Each colonist adds 15 points in a poor colony and 200 at a wealth of 1,000,000. Wounded colonists count for less.
- **Player-set scale.** Six presets run from 0.10 (Peaceful) to 2.20 (Losing is fun). A custom game accepts 0% to 500%.
- **Gentle start.** A factor of 0.7 holds until day 10 and reaches 1 on day 40.
- **Adaption.** A factor between 0.4 and 1.47 climbs with time since colonists were killed or downed, and is checked every 12 hours. A death takes away 30 days of progress in a colony of up to 11, and 20 days in a colony of 20. Players can set its strength.
- **After the cap.** The storyteller Randy Random multiplies each event by 50% to 150%. Quest threats are multiplied by the quest's star rating (one to three) and by 70% to 130%.
- **Wealth-independent mode.** Wealth is replaced by a schedule based on days played, which reaches the maximum after 12 years by default.
- **Side effect.** The page gives this formula as the motive for "wealth management" strategies.
- **Inspection.** Development mode shows the current total on screen.

## What to do with it

- Let code compute what an event-making agent may spend, with a floor, a cap and a price per event. The agent chooses what to buy, not how much it has.
- Use curves that flatten, so growth is not punished in proportion.
- Ease off after losses, but limit how far, and let players set how strongly the system reacts.
- Expect users to play against any number that raises difficulty. Offer a mode that ignores it.
- Decide on purpose which multipliers may break the cap.

## Terms

- **Storyteller** — the component that decides on events and spends the points.
- **Adaption factor** — the multiplier that falls after losses and recovers with time.

## Caveats

- A community wiki that partly quotes game code. No developer source for these numbers was found.
- The date is the page's last edit. Values change with game versions; the history lists 1.2.2719, 1.3.3287 and 1.4.3555.
- It covers the size of threats. When events come and which kind is chosen are on the pages about [AI Storytellers](https://rimworldwiki.com/wiki/AI_Storytellers) and each storyteller.
- Single-player, and no evidence here that players enjoy the result.
