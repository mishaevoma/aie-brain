---
type: source
title: "Outracing champion Gran Turismo drivers with deep reinforcement learning"
author: "Peter R. Wurman, Samuel Barrett, Kenta Kawamoto, James MacGlashan, Kaushik Subramanian, et al."
publisher: "Sony AI, Nature 602"
url: https://www.nature.com/articles/s41586-021-04357-7
published: 2022-02-09
ingested: 2026-12-29
kind: paper
read: full
concepts: [learned-game-agents]
---

# Outracing champion Gran Turismo drivers with deep reinforcement learning

**In one line:** raw speed came in days from about ten consoles, but racing well against people also needed mixed opponents, staged situations, etiquette rewards and human judges.

## What it says

- **Result (demo).** Four GT Sophy cars lost a team event to top human drivers 86 to 70 on 2 July 2021, then won the rematch 104 to 52 on 21 October 2021.
- **Compute.** The game only runs in real time, on real PlayStation 4s. Time-trial training used ten consoles for about 8 days; racing in traffic used 21 rollout workers for 7 to 12 days. One trainer had a V100 or half an A100.
- **Learning curve.** The agent got round the track within hours and beat 95% of the reference players within a day or two. Shaving the last tenths took nine or more further days and over 45,000 driving hours.
- **Speed of action.** It acts at 10 Hz. Communication plus inference takes 23 to 30 ms. Versions retrained with 100, 200 and 250 ms of added delay still set superhuman lap times on one track.
- **Self-play fell short.** Copies of itself never showed it small human errors, such as braking early. The authors mixed in older agents and the game's slower built-in AI.
- **Rare situations need staging.** With a retired competitive driver they picked pivotal race situations and trained on noisy variations of them throughout.
- **Etiquette is a reward problem.** Rewards were a hand-tuned sum of progress, passing and penalties. An attempt to assign blame for collisions gave drivers that stewards called far too aggressive, so the final version penalised every collision.
- **Selection is a pipeline.** Saved policies went through automatic filters, a set of scenario tests, a human committee, a round robin and finally human test drivers.

## What to do with it

- Plan separate time for behaviour and selection after the agent is fast enough.
- Train against imperfect opponents, including your old scripted bots.
- Write a scenario list with an expert player and keep it in training and in tests.
- Test the reaction delay you plan to ship. Here 250 ms alone did not remove the advantage in time trials.
- Keep people in the final choice of policy where the rules of good conduct are vague.

## Terms

- **mixed-scenario training** — sampling full races and staged situations side by side through the whole run.
- **exposure problem** — skills that need an opponent's cooperation rarely come up by chance.
- **QR-SAC** — the off-policy algorithm used here, which predicts a distribution of future reward.

## Caveats

- Agents were trained per car and track combination, could not change gears, traction control or brake balance, and had weak strategy.
- Published by the console maker's own lab. Read from the [author copy](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/nature22.pdf) of the paper; the extended-data figures were sampled.
- **What shipped is different (from other sources).** A one-month trial in Gran Turismo 7 ended in [March 2023](https://ai.sony/blog/from-research-to-deployment-in-one-year-gt-sophy-is-now-available-to-all-gt7-players). Sophy 2.0 arrived in [November 2023](https://ai.sony/articles/sonyai022). Players [choose it](https://www.gran-turismo.com/gb/news/00_4176595.html) as the rival in the race menu. Its makers [describe](https://www.gtplanet.net/how-sophy-2-0-is-different-20231214/) one network for hundreds of cars, deliberately not superhuman, that errs on purpose and is tuned in a loop with the studio's experts. In December 2026, [update 1.73](https://www.gran-turismo.com/au/news/00_1944258.html) opened version 3.0 to the whole game.
