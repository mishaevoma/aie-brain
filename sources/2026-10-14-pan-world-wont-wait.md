---
type: source
title: "The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock"
author: "Ningxin Pan, Hanyu Li, Yeqing Shen, Ning Ding, Yehui Tang, Wentao Zhang"
publisher: "Peking University and Samsung Research; arXiv"
url: https://arxiv.org/abs/2610.20665
published: 2026-10-14
ingested: 2026-12-29
kind: paper
read: partial
concepts: [real-time-agents]
---

# The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock

**In one line:** A strong model that is far too slow to play can still help: between games it studies a fast model's mistakes, tries corrections and writes short rules, and the fast model plays almost twice as well without calling it.

## What it says

- **Test (research demo).** Six small games (Mario, Snake, Tetris, an obstacle runner, a river shooter, a flapping bird) that keep running while the model thinks. The model gets a text description and a list of legal actions. Scores run from 0 to 100 for progress.
- **Slow and strong loses live.** GPT-6.1-sol beat the decision model Jev in five of six games with the clock paused. Live it scored 1.51 at about 19 seconds an answer, and Jev 13.51 at 0.52.
- **Fast is not enough either.** The best untrained model averaged 16.62.
- **The method.** Jev plays practice tasks live. The strong model reads the logs, tries other moves from saved states, and has Jev try the draft rules at its real speed. It then writes guidance: general advice, advice per action, and if-then rules on what can be observed.
- **A gate.** New guidance replaces the old only if the score on separate validation tasks is strictly higher. Test tasks never decide.
- **Result.** Two rounds took Jev from 13.51 to 24.19, better in all six games, for $24.39 of model fees. The second round's guidance was rejected in two games.
- **Both kinds of practice together did best,** though their budgets were not matched. Guidance from reading failures alone scored 13.08. Practice by the strong model alone gave 14.14, by the fast one alone 13.07, by both 19.35 after one round.
- **It carries over in part.** The same text raised three other models. One of them got worse in two games.

## What to do with it

- Put the strong model between sessions, not in the loop. Its product is short rules on observable conditions.
- Save game states, so that a correction can be tried from the moment of failure.
- Try every rule at the speed of the model that will follow it.
- Keep a set of tasks that only decides whether new guidance goes live, and leave the old in place on a tie.
- Expect guidance to be specific to one game.

## Terms

- **action age** — time from observation to the moment the action takes effect.
- **decision model** — a model that picks one of the offered options and writes no text.

## Caveats

- 24 out of 100 is still weak play. The paper shows a gain, not a good player.
- Ten test tasks per game, three runs each. Budgets were not matched with the methods it was compared with.
- Other tests with the clock running: [Realtime-Bench](2026-10-15-tang-realtime-bench.md), [ROAR](2026-10-16-wang-roar.md) and [LiveWorldBench](2026-12-05-wang-liveworldbench.md).
- Structured text only, no pictures. It needs states that can be saved and replayed.
- Read: main text and the first appendix tables. The page header carries an older date; dated by the first arXiv version.
