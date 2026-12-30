---
type: source
title: "Playing to Lose: AI and \"Civilization\""
author: "Soren Johnson"
publisher: "Google Tech Talks"
url: https://rosetta.to/u/googletechtalks/playing-to-lose-ai-and-civilization-soren-johnson
published: 2010-08-30
ingested: 2026-12-29
kind: video
read: full
concepts: [believable-bots]
---

# Playing to Lose: AI and "Civilization"

**In one line:** Decide whether an AI opponent plays to win or plays to lose, because that choice sets its goals, its forbidden tactics, how it may cheat and how you measure it.

## What it says

By the lead designer of Civilization 4, who also worked on the AI of Civilization 3 [shipped].

- **Two kinds.** "Good AI" stands in for a human: same rules, any tactic, objective measures. "Fun AI" is content: it is meant to be understood and manipulated, some tactics are off the table, and success is subjective. World of Warcraft's targeting rule (aggro) is deliberately easy to steer.
- **Civilization sits in between.** Its rules are symmetrical, but he estimates 95% of play is single player, and leaders have to act in character.
- **First rule.** Players should win, or at least understand why they lost.
- **Difficulty.** The AI is too complex to be made dumber, so costs change: 50% more on Settler, even on Noble, 40% less on Deity. On Settler it never declares war. Some hidden help stays even on Noble, where the AI is weak.
- **How a cheat feels matters more than its size.** Slightly faster building was accepted. Civilization 1 gave lagging AIs free wonders and made them attack a leading human in 1900, and players hated both. Later games used diplomacy that ignores who is human.
- **Luck looks like cheating.** Players credit their own lucky drops to skill and the AI's to fraud. For Puzzle Quest he would remove the AI's luck, even though that handicaps it.
- **Fair can look like collusion.** AIs trading technologies sensibly appeared to gang up. Civilization 4 limited discounts, traded only on some turns and added reasons to refuse.
- **Exploit.** Players swapped garrisons to make invasion fleets sail back and forth. The fix: reconsider targets only every 8 to 12 turns or so and ignore temporary units.
- **Testing.** Automated games every night, plus about 100 devoted fans for a year to a year and a half before release. The AI is 2 to 3% of the code.

## What to do with it

- Write down which tactics your agent must never use, even when they would win.
- Give handicaps gradually and through visible means. Avoid sudden gifts and rules aimed at the leading human.
- Look at multi-agent behaviour from one person's seat. Agents following fair rules can still look like a conspiracy.
- Make agents hold a plan for a randomised time, so that people cannot jerk them around with cheap changes.
- Combine nightly automated runs with long-term expert testers, who find the exploits.

## Terms

- **good AI / fun AI** — an opponent that plays to win, against one that provides an interesting challenge and ultimately loses.
- **human-blind diplomacy** — decisions about war, peace and trade that never check whether the other side is human.

## Caveats

- Read as an automatic transcript; the slides were not seen. At one point he says the AI gets bonuses at low difficulty and penalties at high; his own numbers show the reverse.
- Experience from turn-based strategy games, 2001 to 2010. No player data.
- First given at GDC 2008 and [reconstructed on video](https://www.designer-notes.com/playing-to-lose-ai-and-civilization-gdc-2008/) in 2017.
- Dated by the video page. A [2011 blog post](https://cedricbaudry.blogspot.com/2011/03/playing-to-lose-ai-and-civilization.html) gives 26 August 2010 for the talk.
