---
type: source
title: "ParliRobo: Participant Lightweight AI Robots for Massively Multiplayer Online Games"
author: "Jianwei Zheng, Changnan Xiao, Mingliang Li and others"
publisher: "Tsinghua University, ByteDance, USC; ACM Multimedia"
url: https://www-users.cs.umn.edu/~fengqian/paper/parlirobo_mm23.pdf
published: 2023-10-29
ingested: 2026-12-29
kind: paper
read: full
concepts: [learned-game-agents, world-perception]
---

# ParliRobo: Participant Lightweight AI Robots for MMOGs

**In one line:** Learned bots that fill empty places in a mobile shooter run on ordinary servers without graphics cards, once they read game state instead of pictures, decide five times a second and get a cheap substitute for hearing.

## What it says

- **Purpose (shipped).** Rounds of 30 players took long to fill at quiet hours. The bots should play like average people, not win. The game had about 230,000 users in March 2022, and up to 13,200 bots ran at once.
- **Pictures were the wrong input.** The first version looked at rendered frames, and a 64-core server carried fewer than 1,000 bots. With positions and counts taken from the engine and mapped onto a 64 × 64 field of view, it carried 2,918. After trimming the network it carried 3,307.
- **Hearing without audio.** Rendering sound was too expensive. Instead, gunshots and explosions are written into the same field, fading with distance. Bots then reacted to 82% of sounds behind them. People react to 92%.
- **Being late looks stupid.** A decision is due every 200 ms. With slow inference and mobile networks 14.3% arrived late, and bots looked stiff. Cutting inference from about 104 ms to 30.4 ms reduced that to 0.78%.
- **Two kinds of test.** Counts of shots, hits, jumps, crouches, distance and items were compared with those of 96,812 consenting players. In addition, 34 people labelled short clips: ParliRobo was taken for a person in 73% of cases, real people in 87%, the first version in 39%.
- **Upkeep.** Monthly retraining kept quality within a few percent as the game changed, from late 2021 to April 2023.

## What to do with it

- Feed bots what the engine knows, cut down to what a player could see and hear.
- Make sound an input. Bots that ignore noise behind them give themselves away.
- Measure late decisions as a share, beside the average delay.
- Compare distributions of ordinary actions between bots and people, then ask people to label clips.
- Budget a monthly retraining if the game changes monthly.

## Terms

- **participant bot** — a bot meant to fill a place and play like an average person.
- **biofidelity** — how closely a bot's measured behaviour matches that of people.

## Caveats

- The paper does not say whether players in matches were told that bots take part. Consent is mentioned only for the measurements.
- The game is not named, and the figures are the authors' own.
- Bots still shoot, move and jump less than people on average.
- Training used eight graphics cards. Its cost is not given.
- Dated by the first day of the conference.
