---
type: source
title: "How soccer and theater helped Irrational create BioShock Infinite's Elizabeth"
author: "GamesBeat"
publisher: "GamesBeat"
url: https://gamesbeat.com/how-soccer-and-theater-helped-irrational-create-bioshock-infinites-elizabeth/
published: 2014-03-20
ingested: 2026-12-29
kind: article
read: full
concepts: [believable-bots]
---

# How soccer and theater helped Irrational create BioShock Infinite's Elizabeth

**In one line:** Stage a companion like an actor: keep her where the player is looking, one step ahead of them, and use cheap tricks wherever nobody can see them.

## What it says

Two same-day reports of one conference talk by lead programmer John Abercrombie. Points marked GW come from the longer [GAME Watch report](https://game.watch.impress.co.jp/docs/news/640538.html), in Japanese. Everything describes a shipped game.

- **Goal side.** Like a soccer defender, Elizabeth tries to stand between the player and where the player is heading, so she stays on screen and her reactions get noticed. This pathing arrived only in the final year of about four and a half years of work.
- **Rejected early** (GW). A companion living by her own routine, and one who only trails behind.
- **On rails** (GW). She moves along invisible lines, one step ahead of the player. In a demo that turned around suddenly she caught up at an impossible speed and the audience laughed. Normal play hides it.
- **Gaze** (GW). She looks at markers, some placed by hand and some generated: not too far away, visible to the player too, and never for too long.
- **Combat** (GW). Keeping her in view blocked the line of fire and made friendly fire a source of stress. She was moved out of view, then given a role so that she still mattered: tossing useful items and calling out enemies.
- **The toss is faked** (GW). A version that respected terrain and objects kept failing. Because she is off screen, the item simply comes from a good place at a good moment.
- **Spotlight.** When she pointed out threats such as snipers, players missed where she was pointing. An icon on the target fixed it.
- **Quiet teleport.** If the player gets too far ahead, she is moved to the player's side unseen, which also spares her railings and other obstacles.
- **Principle.** Simple solutions and hacks are welcome, because players know only what they see and hear.

## What to do with it

- Design the agent's position and gaze around the user's attention before adding intelligence.
- Decide where the agent goes when the user is busy, and give it a job there.
- Pair every "look at this" from the agent with a marker the user cannot miss.
- Fake what happens out of sight, and test the fake with abrupt, uncooperative movement.

## Terms

- **goal side** — between the player and the player's destination.
- **player facing** — the studio's principle that a character has to express itself towards the player.

## Caveats

- Reports only: neither the recording nor slides were read. The [session page](https://gdcvault.com/play/1020831/) confirms title, speaker and event (GDC 2014).
- GamesBeat says the speaker joined the team in 2013, the year the game shipped, which is probably a slip.
- A linear single-player game with one viewer. Off-screen tricks fail when others watch.
- No player data. The Last of Us chose the opposite on two points: its companion stays beside the player and is not teleported to keep up.
