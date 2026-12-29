---
type: concept
title: "Learned game agents"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Learned game agents

**Definition:** Bots whose behaviour comes from training, by trial and error (reinforcement learning) or by copying recorded players (behaviour cloning), and not from written rules or from prompting a language model.

## Why it matters

A trained *policy* (a network that maps what the bot observes to its next action) is cheap to run and expensive to keep. A goalkeeper network in a football game takes 170 µs per call on the weakest machine tested. [EA, Jun 2026](../sources/2026-06-18-sestini-augmenting-game-ai-rl.md) OpenAI's agent beat the Dota 2 champions in one match of a reduced version of the game. It took ten months of training, and the network had to be carried across more than twenty changes to the game and to its own design. [OpenAI Five, Dec 2019](../sources/2019-12-13-openai-dota-2-large-scale-rl.md)

This brain's reading: what reached players is narrower than the headlines. It is one skill inside a scripted bot, an opponent made weaker on purpose, or a whole bot trained to play like an average person.

## What to do

**Decide whether to learn at all**

- Start from a complaint about one scripted behaviour, and replace only that part. In Arc Raiders learning covers walking and nothing else. [Arc Raiders, Mar 2026](../sources/2026-03-31-singh-blom-arc-raiders-locomotion.md) In a football game it covers where the goalkeeper stands. [EA, Jun 2026](../sources/2026-06-18-sestini-augmenting-game-ai-rl.md)
- Learn what is hard to write down, and keep rules where you need control. A Counter-Strike bot learned team movement from professional matches and left aiming to rules. Fifteen raters ranked clips from one map, and its rating for looking human came out 16% to 59% above those of a scripted bot and the game's own bots. [MLMOVE, Aug 2024](../sources/2024-08-25-durst-move-like-professional-counter-strike.md)
- Check for a fast simulator first. One person with a gaming PC can train a strong Rocket League bot, because a copy of its physics runs without the game. [RLGym guide, Jul 2024](../sources/2024-07-14-zealanl-rlgym-ppo-guide.md)
- Consider letting coding agents write the simulator and run the training. In 20 days they rebuilt a live card game and trained an 18-million-parameter bot that reached the server's top 100. It took about 19,900 GPU-hours and gates against false findings. [Build, don't play, Oct 2026](../sources/2026-10-24-ma-build-dont-play.md)
- Freeze rules, inputs and actions before the long run. New inputs or actions usually mean starting again. [RLGym guide, Jul 2024](../sources/2024-07-14-zealanl-rlgym-ppo-guide.md)
- Budget upkeep. Bots in a mobile shooter held their quality through monthly retraining. [ParliRobo, Oct 2023](../sources/2023-10-29-zheng-parlirobo-lightweight-bots.md)

**Build it small**

- Write the time budget first, and count the cost of observing in it. [EA, Jun 2026](../sources/2026-06-18-sestini-augmenting-game-ai-rl.md)
- Read game state, not pixels, when you own the game. In one mobile shooter this raised the number of bots per server from under 1,000 to 2,918, without graphics cards. [ParliRobo, Oct 2023](../sources/2023-10-29-zheng-parlirobo-lightweight-bots.md)
- Decide at a human pace and let cheap code fill the ticks. One prediction for all players every 125 ms cost about 0.5 ms per tick on average. The call itself takes 8 ms on one CPU core. [MLMOVE, Aug 2024](../sources/2024-08-25-durst-move-like-professional-counter-strike.md)
- Train one small policy per task and let the behaviour tree switch between them. According to a Japanese report of the studio's talk, linked in the note, a single network trained both to walk and to stop became timid. [Arc Raiders, Mar 2026](../sources/2026-03-31-singh-blom-arc-raiders-locomotion.md)

**Train and choose**

- Practise against weak and old opponents too. Copies of itself never showed a racing agent the small mistakes people make. [Gran Turismo Sophy, Feb 2022](../sources/2022-02-09-sony-gran-turismo-sophy.md)
- Match practice opponents to those met in real games. That alone raised a card-game bot's first places from 20.9% to 27.2% in simulated test games. [Build, don't play, Oct 2026](../sources/2026-10-24-ma-build-dont-play.md)
- Stage the rare situations with an expert player, and keep them as tests. [Gran Turismo Sophy, Feb 2022](../sources/2022-02-09-sony-gran-turismo-sophy.md)
- Watch how each reward is being cheated. [RLGym guide, Jul 2024](../sources/2024-07-14-zealanl-rlgym-ppo-guide.md)
- Expect fixes to wear away earlier behaviour. This brain's reading: rerun every old test after each one. [EA, Jun 2026](../sources/2026-06-18-sestini-augmenting-game-ai-rl.md)
- Turn strength down with delay and missed actions, not with a second training run. [Shūkai, Jun 2024](../sources/2024-06-03-zhang-shukai-fighting-game-agents.md)

## Where sources disagree

- **Is playing against yourself enough?** It was the backbone of the Dota 2 agent. [OpenAI Five, Dec 2019](../sources/2019-12-13-openai-dota-2-large-scale-rl.md) Sony found it fell short for racing against people. [Gran Turismo Sophy, Feb 2022](../sources/2022-02-09-sony-gran-turismo-sophy.md)
- **Real game or fast copy?** Electronic Arts trained a goalkeeper in the real game and got by with few samples. [EA, Jun 2026](../sources/2026-06-18-sestini-augmenting-game-ai-rl.md) Hobbyists use a fast stand-in for the physics and need billions. [RLGym guide, Jul 2024](../sources/2024-07-14-zealanl-rlgym-ppo-guide.md)
- **Can one agent play everything?** DeepMind's SIMA 2 follows short instructions in many games from the screen alone. In the games it was trained on it scored 65% on tasks judged by people, against 76% for people. In two unseen games success stayed low. No latency was published. [SIMA 2, Dec 2025](../sources/2025-12-04-deepmind-sima-2.md) miHoYo's Gamer runs live, but more training data helped related games and hardly any distant one. [Gamer, Nov 2026](../sources/2026-11-13-mihoyo-gamer-real-time-game-agent.md) No shipped game built on either was found.
- **Tell the players?** Tencent's paper wants its agent to avoid detection. [Shūkai, Jun 2024](../sources/2024-06-03-zhang-shukai-fighting-game-agents.md) In Gran Turismo people have picked the agent from a menu since November 2023. [Gran Turismo Sophy, Feb 2022](../sources/2022-02-09-sony-gran-turismo-sophy.md)

This brain's reading for a team without a machine-learning group: write the scripted bot, log where it fails, and train a policy only for a skill that will not change next month.

## Related

[Bots as opponents and companions](believable-bots.md) · [Classical game AI](classical-game-ai.md) · [Embodied control](embodied-control.md) · [Bot movement and sensing](bot-movement-and-sensing.md) · [Evals](evals.md) · [Trusting eval numbers](eval-validity.md)
