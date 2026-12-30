---
type: source
title: "『ストリートファイター6』“人間らしいAI”と“成長の楽しみ”が対人戦ハードルを下げる。「Vライバル」ができるまで【CEDEC2025】"
author: "ハル飯田"
publisher: "Game Makers (ゲームメーカーズ)"
url: https://gamemakers.jp/article/2025_08_05_113962/
published: 2025-08-05
ingested: 2026-12-29
kind: article
read: full
concepts: [believable-bots]
---

# 『ストリートファイター6』“人間らしいAI”と“成長の楽しみ”が対人戦ハードルを下げる。「Vライバル」ができるまで【CEDEC2025】

**In one line:** Street Fighter 6 gives everyone a same-strength opponent by replaying short clips of real players' inputs in matching situations, and keeps their mistakes because likeness matters more than strength.

## What it says

A report of a talk by Capcom planner Naohiro Yasuhara about V-Rival, added in September 2024 [shipped].

- **Why.** Beginners face a cliff between the solo modes and ranked matches. One hurdle is technique. The other is psychological: some feel sorry for their opponent and hide in training mode.
- **Data.** Online matches already store key inputs for replays. These are cut into snapshots: a short stretch of input plus the situation in seven items, namely action, airborne or not, rounds won, gauges, projectiles, position and distance. Numbers are quantised.
- **Playing.** In a fight the system scores stored snapshots against the current situation and replays the inputs of the closest one. If the attack turns out to be blocked or dodged, it chooses again.
- **Likeness over strength.** Slips are kept. If the source players keep attacking into a block, so does the AI.
- **One match is not enough.** An AI built from a single win with a big finishing move would believe that the move always hits.
- **Scale.** Character, control type and rank (4Gamer adds: the opposing character) give over 50,000 combinations. Each took about a minute to build at first, so they are refreshed about once a week. That also brings in fashionable combos. A trained AI is about 10 MB for complex characters. New characters need about a week of data.
- **After the match.** The game praises about two things and suggests one improvement, from seven checks.
- **Variants.** Players can fight their own double, or that of a named person, such as a developer in February 2025.
- **Cost.** Comparatively low, because it builds on the existing online match loop.

## What to do with it

- Look for behaviour you already record. Replays or input logs may support imitation without training a large model.
- Retrieve whole short actions by situation, and re-select when the outcome differs from what was expected.
- Build opponents per skill band from that band's own data, instead of weakening a strong bot.
- Refresh on a schedule, so that opponents follow how people play now.
- Separate sparring from coaching, and limit advice to one point per session.

## Terms

- **snapshot** — a short input sequence tagged with the situation in which it was used.
- **まねもん (Manemon)** — the game's name for the imitating AI and its mascot.

## Caveats

- A press report in Japanese, read in the original; the talk was not seen. [4Gamer's report](https://www.4gamer.net/games/635/G063504/20250801054/) agrees on the seven items, the weekly refresh and the number of combinations.
- A developer's account, without figures on how many players moved on to ranked matches.
- A [player's review](https://3rdworldgeeks.com/2024/10/01/the-positives-and-the-problems-of-street-fighter-6s-new-v-rival-system) from October 2024 found them fairer than the hardest computer opponents but uneven in strength. A personal double needed at least 10 online matches (50 recommended), and at 10 it did not feel like the reviewer.
- The report does not cover consent. [Another outlet](https://gamermatters.com/street-fighter-6-will-let-you-fight-against-ai-bots-trained-from-online-matches/) says players can agree to the use of their data.
