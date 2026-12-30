---
type: source
title: "Ellie: Buddy AI in The Last of Us"
author: "Max Dyckhoff"
publisher: "Game AI Pro 2, chapter 35, CRC Press"
url: http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter35_Ellie_Buddy_AI_in_The_Last_of_Us.pdf
published: 2015-04-17
ingested: 2026-12-29
kind: article
read: full
concepts: [believable-bots]
---

# Ellie: Buddy AI in The Last of Us

**In one line:** A companion earns trust by staying close, holding fire until the player acts, helping rarely, and never spoiling the player's plan, even if the game must cheat to guarantee that.

## What it says

- **Starting point** [shipped, postmortem]. Five months before release the companions stood in the wrong place, shot at the wrong time and got underfoot. For a press demo they had to be scripted to stay back. The team restarted from scratch: one core engineer plus backup, 5 months, most of it spent on iteration, not new systems.
- **Following.** Candidate positions lie in a ring around the leader. Three sets of navmesh rays check for a clear path, for no wall ahead, and that the next step keeps her in the same room. Positions are rated every frame: how far away, whether on the same side, whether out of the space ahead of the player, and how close other buddies are.
- **Movement filters.** No needless short moves, no running past the player, close enough is good enough. Animation speed scales by up to 25% to stop flicker between walking and running.
- **Reversed trigger logic.** Enemies want to shoot; Ellie wants not to. She gets permission when the player is firing, in noisy melee or in immediate danger, and loses it when the player slips back into stealth.
- **Hidden balancing.** Her shots do the same damage as the player's. If the player will not see a hit, it does nothing. Hits count when the player is in danger or has not seen her hit anyone recently.
- **Rare help.** Brick throws and gifts sit behind very long timers. In one playtest a stuck player got ammo every minute, which cheapened the gift.
- **Rescues.** Saving her from every grapple felt like an escort quest. She now frees herself, cannot be targeted again for 15 to 30 seconds, and needs the player only occasionally, by design.
- **Callouts** must name an enemy the player can find. Correct but unverifiable warnings made her look stupid.
- **Stealth.** Enemies could see her for most of development, and her stealth worked 90 to 95% of the time. That was not enough: buddies became invisible to enemies while the player is sneaking.
- **Dropped.** Independent adult companions felt as if they were abandoning the player.

## What to do with it

- Make inaction the default for an assistant that shares someone's task, and list what grants and revokes permission to act.
- Take one-strike failures out of the model's hands with a rule. A 95% success rate is a failure if one miss ruins the user's plan.
- Before the agent reports something, check that the user can verify it from where they are.
- Put a long cooldown on every kind of help, and log how often each fires.
- Budget for iteration and live debugging tools, not for more behaviours.

## Terms

- **follow region** — the ring around the leader in which follow positions are generated and scored.
- **cover share** — player and companion using the same cover spot; it began as a bug that looked right.

## Caveats

- One scripted single-player game with one human to please. "Will the player see this hit?" has no single answer with several players.
- No player data beyond playtest anecdotes. Success is the author's own judgement.
- The rule against teleporting (one exception, to break a grapple) differs from [BioShock Infinite](2014-03-20-gamesbeat-elizabeth-companion.md), where Elizabeth was quietly moved to the player.
- Dated by the book's Crossref record; the game shipped earlier. The PDF was made in 2017.
