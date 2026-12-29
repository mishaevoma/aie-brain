---
type: source
title: "Build, Don't Play: Self-Improving LLM Research Agents Develop a Hearthstone Battlegrounds AI That Rivals Top Players"
author: "Changlian Ma, Limin Wang"
publisher: "Nanjing University and Shanghai AI Laboratory; arXiv"
url: https://arxiv.org/abs/2610.33845
published: 2026-10-24
ingested: 2026-12-29
kind: paper
read: partial
concepts: [agents-and-workflows, embodied-control, eval-validity, learned-game-agents]
---

# Build, Don't Play: Self-Improving LLM Research Agents Develop a Hearthstone Battlegrounds AI That Rivals Top Players

**In one line:** Language-model agents rebuilt a live card game as a fast simulator and trained a small bot that plays among the best; asked to play themselves, the same kind of models were much weaker and too slow.

## What it says

- **The project (research, tested on the live game).** In 20 days agents on GPT-6.1 Sol, GPT-6 Astra and Claude Opus 5.5 wrote a simulator of Hearthstone Battlegrounds with all 978 game objects, ran some 10,000 experiments and produced 23 versions of a bot.
- **One person** typed 418 messages, 0.6% of the total. Of these 42% asked for progress, 24% set or changed a goal, 6% corrected an agent and 5% ruled on how the game works.
- **The bot** is a transformer with 18 million parameters that sees game state, not pixels. A person pressed the key it named. In 392 ranked games it rose from 6,000 to 14,007, later to about 15,000 and the server's top 100.
- **Build against play.** On the play tasks of a set of 368 the bot answered 91% in 0.03 seconds each. The best language model, GPT-6 Astra, answered 63%, and typical models needed 1.4 to 26 seconds. Counting only answers within one second, nearly all fell to 0%.
- **Rules are not judgement.** GPT-6 Astra applied card rules correctly in 95% of cases. With the simulator as a tool it went from 62% to 97% on short-term decisions such as position, order, targets and purchases.
- **Opponents mattered most.** Practising against boards matched to those met in real games raised first places from 20.9% to 27.2% in the simulator's exam.
- **Five gates** guard the agents' shared memory: tests, model tied to simulator build, comparison only within a build, a re-check on unseen seeds, and live games replayed in the simulator.
- **Errors only the gates caught.** A search over copied games looked 23.6 points better because the copies held the real future. The best of many snapshots gained 1.2 to 2.1 points on the seeds that chose it and lost 0.7 on fresh ones. A version praised in simulation lost rating in 32 live games, though the client also failed in 18 of them.
- **Cost.** About 19,900 GPU-hours, 1,900 of them for the delivered versions, and about 100 million output tokens.

## What to do with it

- Use language models to write the simulator, the bot and the tests. Let a small policy or code play.
- Replay live sessions in the simulator and fix where they part. Compare, bit by bit, how the live client and the simulator encode the same state.
- Record a correction as a new entry that points back. Never edit an old finding.
- Test a winner on seeds it was not chosen on.
- Give a model that must judge a game a simulator to call.

## Terms

- **proxy drift** — the simulated score rises while real play does not, because the simulation is wrong in a way the bot exploits.

## Caveats

- The bot had the simulator at hand for combat and short-term questions, and the language models did not. On plans for a whole turn, without that help, it scored 75% against at most 54%; there an earlier version of the same bot had set the right answers.
- One turn-based game and one patch. The authors ran and scored everything themselves.
- The top-player comparison uses 20 records per player, estimated by a leaderboard site.
- The ethics section covers account, purpose and key presses. It does not say whether opponents or the publisher knew.
- Timings of the language models are estimates from published medians.
- Read: main text, live-play and compute appendices. The other appendices were skimmed.
