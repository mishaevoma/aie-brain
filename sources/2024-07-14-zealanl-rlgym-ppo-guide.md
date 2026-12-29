---
type: source
title: "RLGym-PPO Guide"
author: "ZealanL"
publisher: "GitHub"
url: https://github.com/ZealanL/RLGym-PPO-Guide
published: 2024-07-14
ingested: 2026-12-29
kind: docs
read: full
concepts: [learned-game-agents]
---

# RLGym-PPO Guide

**In one line:** one person with a gaming PC and a fast stand-in simulator can train a strong Rocket League bot, and most of the work is reward design and checking that it really improved.

## What it says

- **Setup.** Training uses Python and a simulated copy of the game's physics, so the real game is not needed. Physics runs at 120 ticks a second and the bot decides every 8 ticks, 15 times a second.
- **Scale.** The sample report shows 8,581 steps collected per second and 5,977 overall. The author expects a good bot to need tens of billions of steps; one billion is about 18,500 hours of play.
- **Hardware.** An RTX 3060 Ti ran best with networks of 2048, 2048, 1024 and 1024 units.
- **Stage the rewards.** First reward touching the ball and staying able to jump. Add scoring later. A huge goal reward early drowns out everything else and slows learning.
- **Rewards get farmed.** A plain touch reward teaches the bot to nudge the ball endlessly, so scale it by how hard the ball was hit. A reward for high touches teaches wall shots, so combine it with time in the air.
- **Self-play hides progress.** Both sides improve together, so rising reward does not prove skill. Play the current bot against an older version.
- **Changes that force a restart.** New actions, new observations or a new policy size usually mean training from nothing.
- **Quiet bugs.** A small mistake in the observation code can give a bot that plays badly, which is harder to notice than one that fails.
- **Style.** Bots react in as little as 67 ms, against 200 to 300 ms for people, and drift into passive play. The author cuts the penalty for conceding by about 20% to make them attack.

## What to do with it

- Check first whether a fast simulator of your game exists or can be written.
- Fix actions and observations before the long run, and test the observation code by itself.
- Watch the bot play and note how each reward is being cheated.
- Keep old versions as opponents and as backups.
- Add a reaction delay if people will play against it.

## Terms

- **tick skip** — how many physics ticks pass between two decisions.
- **observation builder** — the code that turns game state into network input.
- **resetting the bot** — discarding what it learned and starting again.

## Caveats

- One practitioner's experience, not a controlled study. Two of the six chapters and a section of a third are marked unfinished.
- Read: all six chapters. Scale is in [intro](https://github.com/ZealanL/RLGym-PPO-Guide/blob/main/intro.md), hardware in [learner settings](https://github.com/ZealanL/RLGym-PPO-Guide/blob/main/learner_settings.md), reaction time and playing style in [making a good bot](https://github.com/ZealanL/RLGym-PPO-Guide/blob/main/making_a_good_bot.md); the others are [rewards](https://github.com/ZealanL/RLGym-PPO-Guide/blob/main/rewards.md), [graphs](https://github.com/ZealanL/RLGym-PPO-Guide/blob/main/graphs.md) and [visualizing](https://github.com/ZealanL/RLGym-PPO-Guide/blob/main/visualizing.md).
- Dated by the last commit, 14 July 2024. Tools have moved on since.
- At the sample speed one billion steps take about two days (this note's arithmetic), so tens of billions take weeks.
- Some bots of this kind are used to cheat in ranked matches, which the same author [acknowledges and opposes](https://github.com/ZealanL/RocketSim). The studio made [anti-cheat software mandatory](https://www.rocketleague.com/news/easy-anti-cheat-comes-to-rocket-league-on-pc-today?lang=en) for online PC play in April 2026.
