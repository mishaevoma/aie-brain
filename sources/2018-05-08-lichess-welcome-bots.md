---
type: source
title: "Welcome Lichess Bots"
author: Lichess
publisher: lichess.org blog
url: https://lichess.org/@/lichess/blog/welcome-lichess-bots/WvDNticA
published: 2018-05-08
ingested: 2026-12-29
kind: article
read: full
concepts: [believable-bots, worlds-open-to-agents]
---

# Welcome Lichess Bots

**In one line:** An open chess site let programs play its members by giving them their own kind of account: marked, free to challenge people, and kept out of everything competitive.

## What it says

- **A separate account type.** [shipped] A bot may play casual and rated games, send and accept challenges, and follow people. It may not enter tournaments, join the pools that pair strangers, or appear on leaderboards.
- **Rated games count half for people.** A person wins or loses half the usual rating points against a bot. They still count something, because an earlier attempt to rate the built-in computer levels failed: people do not play seriously when nothing is at stake.
- **No competition between bots.** It would only show who owns the biggest computer.
- **Why only bot accounts got the playing interface.** The site finds cheats in two places, on the server and in its own client. Opening the interface to ordinary accounts would give up the signals from the client. Later edits to the post say that a separate Board API now covers people who play through other hardware.
- **Same rules otherwise.** Cheating against a bot is still cheating, and using a bot to raise a rating is treated like the same trick with a person.
- **Expected scale.** Below 0.1% of new accounts, the site expected no visible effect on ratings.

## What to do with it

- Give automated players their own account type if results between people matter. Decide what they may enter, not only how fast they may act.
- Keep a real but smaller stake in contests between people and bots. With none, neither side's results mean much.
- Before you open a control interface to everyone, list the abuse signals your own client gives you today.

## Terms

- **Bot account** — an account that may be driven by a program and is labelled as such.

## Caveats

- Chess has one hidden risk, engine help, and no chat-driven economy or world to disturb. The case for separate standing is weaker where nobody is ranked.
- An announcement at launch, with later edits. It gives no results.
