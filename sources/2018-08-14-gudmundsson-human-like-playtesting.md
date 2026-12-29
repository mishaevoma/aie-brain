---
type: source
title: "Human-Like Playtesting with Deep Learning"
author: "Stefan Freyr Gudmundsson, Philipp Eisen, Erik Poromaa, Alex Nodet, Sami Purmonen, Bartlomiej Kozakowski, Richard Meurling, Lele Cao"
publisher: "King; IEEE Conference on Computational Intelligence and Games 2018"
url: https://doi.org/10.1109/cig.2018.8490442
published: 2018-08-14
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation]
---

# Human-Like Playtesting with Deep Learning

**In one line:** A bot that copies the most common human move, plus a statistical model that converts its win rate into a human one, predicts how hard a new level will be before anyone plays it.

## What it says

- **Data.** Moves from about 1% of Candy Crush Saga players over about two weeks: 5,500 board-and-move pairs per level for levels 1 to 2,150, nearly 12 million in all.
- **Bot.** A small convolutional network looks at the board and names the move a player would most likely make. It matches the human move about 47% of the time in Candy Crush Saga and 48% in Candy Crush Soda Saga. Training takes about 24 hours on one machine with a K80 graphics card.
- **The second half matters as much.** The bot's win rate is not the players' win rate. A binomial regression maps one to the other, using features of the level. It was fitted on 800 levels and tested on the next 200, which the network had not seen.
- **Accuracy.** Mean absolute error in predicted success rate was 4.0 points with 1,000 attempts per level and 4.9 with 100. A tree-search player with no human data reached 5.4 with 100 attempts. For Soda Saga the errors were 5.7 and 6.6.
- **Overconfidence.** Of the test levels, 11% and 24% fell outside the network's 95% prediction band, against 4% for tree search, whose band was much wider.
- **Speed.** Under a minute per level, compared with seven days of human playtesting for each 15-level episode.
- **In use** [shipped]: more than a year and more than 1,000 new levels, with stable accuracy. The network needs retraining when a level introduces a new game element.

## What to do with it

- Imitate typical players if you want to predict players.
- Never report raw bot win rate as difficulty. Calibrate it against levels that real players have already finished.
- Check how often real results fall outside the predicted range, not only the average error.
- Give a bot trained on player data a retraining trigger: any new mechanic.
- Expect a rougher bot before launch. On an unreleased game with little playtest data King got a usable agent, but a much noisier one.

## Terms

- **success rate** — wins divided by attempts; the paper's measure of how hard a level is.
- **prediction band** — the range in which a new level's true result should fall 95% of the time.

## Caveats

- Two match-3 puzzles with one move at a time. Nothing here shows that it carries over to real-time or social play.
- The bot learns one average player. The authors name separate player types as future work.
- Players' actual success rates are withheld as sensitive, so readers cannot judge the errors against the spread of difficulty.
- King's own [2026 study](2026-11-19-smirnov-human-agent-divergence.md) found that such a bot still differs from people in particular kinds of level even when win rates look similar.
- Read from a [public copy](https://www.gwern.net/doc/reinforcement-learning/imitation-learning/2018-gudmundsson.pdf) of the conference paper. Dated by the first day of the conference, 14 August 2018.
