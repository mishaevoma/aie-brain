---
type: concept
title: "Live parameters"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Live parameters

**Definition:** Values and rules of a running product that can change without a new build: speeds, prices, spawn rates, round lengths, switches. They are the natural handle for an agent that tunes a live experience, and they need the defences of code.

## Why it matters

A changed number is a deployment. Over three months at Facebook, 16% of high-impact incidents involved configuration, and 42% of those were plain mistakes such as typos and values out of bounds. [Configuration at Facebook, Oct 2015](../sources/2015-10-04-facebook-holistic-configuration-management.md) Two worldwide Cloudflare outages in late 2025 came from a data file and a flag that spread everywhere at once, into code that trusted its input. [Fail small, May 2026](../sources/2026-05-01-cloudflare-fail-small.md) This brain's reading: an agent only makes such changes faster and more often.

## What to do

**Give each value a shape**

- Attach a type, bounds, an owner and a validator that runs where changes are published. A rule in the prompt is no substitute. [Configuration at Facebook, Oct 2015](../sources/2015-10-04-facebook-holistic-configuration-management.md)
- Check your platform for this. The Roblox pages show types but no ranges and no validators, so put a service of your own in front. [Roblox configs, Dec 2026](../sources/2026-12-18-roblox-experience-configs.md)
- Make drafting and publishing two steps, and send the hash of the draft you read with every edit, so that an agent cannot overwrite a person's. On Roblox only publishing requires that hash, and one permission covers both steps. [Roblox configs, Dec 2026](../sources/2026-12-18-roblox-experience-configs.md)
- Treat an empty or missing filter as an error, never as "all", and return the number of objects a bulk change will touch. At Cloudflare a clean-up job with an empty filter withdrew about 1,100 customer address ranges. [Empty filter, Feb 2026](../sources/2026-02-21-cloudflare-empty-filter-prefix-outage.md)
- List the values that no agent may touch. Helldivers 2 leaves the outcome to the players. [Helldivers 2, Feb 2024](../sources/2024-02-29-windowscentral-helldivers-game-master.md) Left 4 Dead leaves the strength of its enemies to a setting they pick. [Left 4 Dead, Oct 2009](../sources/2009-10-27-booth-left-4-dead-ai-systems.md) This brain's reading: add whatever the agent is judged by, and the worth of what people already own.

**Release it in steps**

- Release a canary: start with a small group, watch a few signals that users would feel, and let a rule decide whether to go on or roll back. [Canarying, Jul 2018](../sources/2018-07-26-google-canarying-releases.md) [Fail small, May 2026](../sources/2026-05-01-cloudflare-fail-small.md)
- Stop anything that changes too fast or too broadly, in the service that applies changes and not in the agent. [Empty filter, Feb 2026](../sources/2026-02-21-cloudflare-empty-filter-prefix-outage.md)
- Keep the last values that worked on every server, and fall back to them ("fail stale"). [Configuration at Facebook, Oct 2015](../sources/2015-10-04-facebook-holistic-configuration-management.md) [Fail small, May 2026](../sources/2026-05-01-cloudflare-fail-small.md)
- Try each kill switch on every kind of thing it may have to stop. One that had never been used on a certain kind of rule disturbed about 28% of Cloudflare's HTTP traffic for some 25 minutes. [Fail small, May 2026](../sources/2026-05-01-cloudflare-fail-small.md)

**When everyone shares one world**

- You cannot split the users, so you are left with before and after, a method that Google's chapter calls risky. This brain's reading: compare the same hour and weekday, change one thing at a time, and treat a small difference as unknown. [Canarying, Jul 2018](../sources/2018-07-26-google-canarying-releases.md)
- Let running code hold a snapshot and pick up new values between rounds. [Roblox configs, Dec 2026](../sources/2026-12-18-roblox-experience-configs.md) Announce what changed. [PATCH FIGHTER, Oct 2026](../sources/2026-10-19-torii-patch-fighter.md)
- Search with bot matches for the edges of the safe range before people play, and give the agent those edges as limits. A search that finds no edge means "unknown", not "safe": in one real-time strategy game nearly half found none. [Where balance breaks, Aug 2026](../sources/2026-08-28-mukai-where-does-balance-break.md)

**Keep the agent away from the verdict**

- Have the agent state metric, duration and threshold first, lock that plan, and compute the verdict in code. In simulated A/B tests with planted errors, small models that a senior person had told to ignore a code check shipped up to 99% of the bad ones. When code could block the launch, it was at most 0.6%. [Don't let the agent peek, Dec 2026](../sources/2026-12-19-muttineni-dont-let-the-agent-peek.md)
- Give it no way to override a failed canary. A Facebook engineer who did so caused more crashes. [Configuration at Facebook, Oct 2015](../sources/2015-10-04-facebook-holistic-configuration-management.md)

**Prefer data to code, and rehearse undo**

- Swapping code under a running session is safe only if each part whose state changes shape is paused, converted and then resumed, in both directions. Keep "running now" and "used after the next restart" as two states. [Hot code, Sep 2011](../sources/2011-09-09-hebert-leveling-up-process-quest.md)
- Keep a snapshot and an ordered log of later changes. Guild Wars 2's European servers needed both, and just over 20 hours offline, to recover a lost weekend. Time a full restore before you need it. [ArenaNet, Jul 2021](../sources/2021-07-15-arenanet-live-game-outage-analysis.md)
- Undo selectively by actor, time and place, with a preview. On one Minecraft server, undoing a paid sale duplicates the goods. [Rollback guide, Nov 2025](../sources/2025-11-02-froobworld-rollback-guide.md)

## Where sources disagree

- **Swap or restart?** The author of an Erlang tutorial, which upgrades a small game while people play it, called live upgrades a last resort in 2011 and defended them in 2020, because restarts cost draining and lost state. [Hot code, Sep 2011](../sources/2011-09-09-hebert-leveling-up-process-quest.md)
- **Block or advise?** In Google's method the rule decides. [Canarying, Jul 2018](../sources/2018-07-26-google-canarying-releases.md) Roblox tells the owner about early harm and leaves the decision to them. [Roblox configs, Dec 2026](../sources/2026-12-18-roblox-experience-configs.md)
- **May an agent publish?** Firebase offers a tool for it, with the user's approval, and the first version of Metaplay's tools has none. (Both are named in the note on [Roblox configs, Dec 2026](../sources/2026-12-18-roblox-experience-configs.md).) This brain found no published case, up to December 2026, of a language model tuning a live game's rules without a person deciding each change. The nearest is SpaceMolt, where a person asked for one more weapon slot on a ship, an agent changed the setting and a person merged it. [Bug bot, Oct 2026](../sources/2026-10-06-spacemolt-bug-bot-got-smaller.md)

## Related

[Scripts in a live world](live-world-scripting.md) · [Directors and game masters](ai-directors.md) · [Running agents in production](production-operations.md) · [Side effects and approvals](side-effects.md) · [Human judgment and oversight](human-judgment.md)
