---
type: source
title: "Learning to Move Like Professional Counter-Strike Players"
author: "David Durst, Feng Xie, Vishnu Sarukkai, Brennan Shacklett, Iuri Frosio, Chen Tessler, Joohwan Kim, Carly Taylor, Gilbert Bernstein, Sanjiban Choudhury, Pat Hanrahan, Kayvon Fatahalian"
publisher: "Computer Graphics Forum 43(8), Symposium on Computer Animation 2024; arXiv"
url: https://arxiv.org/abs/2408.13934
published: 2024-08-25
ingested: 2026-12-29
kind: paper
read: full
concepts: [learned-game-agents]
---

# Learning to Move Like Professional Counter-Strike Players

**In one line:** clone only the part that is hard to script, here team movement, leave aiming to rules, and the learned part fits on one server CPU core.

## What it says

- **Split of work (demo).** The MLMOVE bot for CS:GO uses a small transformer to choose where all players move. A rule module turns that into key presses and handles aiming and firing.
- **Data.** Training uses 123 hours of professional play on one map: over 17,000 rounds from 2,292 players, sampled at 16 Hz and filtered from 1,156 hours of logs.
- **Size and training.** The model has 5.4M parameters, takes 21 MB, and trains in 1.5 hours on one RTX 4090 machine.
- **Runtime.** One prediction covers all players and takes 8 ms on a single Xeon core. It runs every 125 ms, so the cost spreads to about 0.5 ms per game tick. The authors put the budget of commercial shooters at a few milliseconds on one core, and say an earlier pixel-based cloning bot needed 800 times more than that.
- **Human-likeness.** Fifteen evaluators ranked clips. By TrueSkill, MLMOVE came out 16% to 59% more human than two baselines: the game's own bots, and a rule-based bot that a skilled player had built over several months.
- **Measured from logs too.** Over 1,430 self-played rounds, its map-occupancy distance from human play was 8.2, against 14.7 for the rule bot and 15.2 for the game's bots.
- **History hurt.** Adding past states made the bot repeat its last move and scored worse on three of four measures.
- **Faults that experts saw.** Too aggressive when trading kills, too passive in support, rechecking cleared areas, jitter.

## What to do with it

- Clone the behaviour that rules handle badly, and keep rules where you need control.
- Predict for all agents in one call at a human-scale interval, cache the result, and let cheap code fill each tick.
- Read game state, not pixels, when you own the game.
- Compare distributions (positions, lifetimes, kill locations) between bots and real players in automated self-play, then confirm with human rankings.
- Test with and without history before assuming that more context helps.

## Terms

- **inertia problem** — a cloned policy learns to repeat its previous action because that is usually right in the data.
- **earth mover's distance** — how much work it takes to turn one distribution into another; lower means closer to human play.

## Caveats

- One map and one practice mode. The authors say each new shooter needs a dataset of similar size and its own rule module.
- An academic prototype with industry co-authors, not shipped. A small study in which experts played with the bots was inconclusive.
- The game's own bots matched human round lifetimes better than MLMOVE did.
- The supplement was not read. Date is arXiv version 1.
- Later open models feed long histories and report gains, so the history result may not hold at larger scale.
