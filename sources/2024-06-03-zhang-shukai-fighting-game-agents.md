---
type: source
title: "Advancing DRL Agents in Commercial Fighting Games: Training, Integration, and Agent-Human Alignment"
author: "Chen Zhang, Qiang He, Yuan Zhou and others"
publisher: "Tencent Games, University of Science and Technology of China; arXiv"
url: https://arxiv.org/abs/2406.01103
published: 2024-06-03
ingested: 2026-12-29
kind: paper
read: full
concepts: [believable-bots, learned-game-agents]
---

# Advancing DRL Agents in Commercial Fighting Games

**In one line:** One learned agent, slowed down and made to hesitate at three strengths, has fought hundreds of millions of matches against ordinary players, and return visits went up. The makers also tried to keep players from noticing.

## What it says

- **Deployment (shipped).** Shūkai has run in Naruto Mobile since 2022 as a training partner. The game has over 400 characters and more than 100 million registered users. The paper counts over 500 million matches between players and the agent.
- **Strength is turned down, not trained down.** Beginner, intermediate and advanced versions come from one agent. It predicts less often, to match human reaction speed, and carries out each action only with a set probability.
- **Placed by rating.** Each version serves one band of the lower half of the ranking scale. In a match a player may meet the agent or a person.
- **After 30 days** the beginner version's rating fell by 9%. The authors read this as players getting better.
- **Return visits.** In an A/B test retention rose by 4% on average and 5% at most.
- **Styles.** Three reward settings give balanced, cautious and aggressive play, modelled on three groups found in player data. The agents remain more precise and more cautious than people.
- **One network for all.** Training used 50 characters, 13% of the cast, for about 70 hours on 12 graphics cards and 9,000 processor cores. A version that hides the identity of the opponent's character held its strength against characters it had never seen. The version that knew it fell by 36%.

## What to do with it

- Build one strong agent and derive the weaker ones with delay and missed actions.
- Offer a few levels and choose by the player's rating.
- Track the bot's rating over time. If it falls while the bot stays the same, players are learning.
- Decide openly whether players are told. This paper gives no reason to believe that hiding was necessary for the gain.

## Terms

- **action execution probability** — the chance that a chosen action is really carried out, used as a strength dial.

## Caveats

- Hiding is stated as a goal: the style rewards should help to avoid detection by players. The paper does not discuss consent or disclosure.
- The studio's own test. It does not say how long the test ran, what the control group met, or whether the 4% is relative or in points.
- The falling rating is a trend, not a controlled comparison.
- Main text read in full, appendices only in part.
