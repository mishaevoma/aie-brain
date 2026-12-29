---
type: source
title: "An Investigation of the Test-Retest Reliability of the miniPXI"
author: "Aqeel Haider, Günter Wallner, Kathrin Gerling, Vero Vanden Abeele"
publisher: "KU Leuven, Johannes Kepler University Linz, Karlsruhe Institute of Technology; Proceedings of the ACM on Human-Computer Interaction (CHI PLAY 2024); arXiv"
url: https://arxiv.org/abs/2407.19516
published: 2024-07-28
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation]
---

# An Investigation of the Test-Retest Reliability of the miniPXI

**In one line:** One question is enough to measure whether players enjoyed a game, but not whether they felt immersed or skilled, because the same people playing the same game answer those differently three weeks later.

## What it says

- **Question.** The miniPXI asks one question for each of eleven parts of player experience. The full Player Experience Inventory (PXI) asks three. Are the short answers stable enough to compare versions of a game?
- **Study.** 100 people recruited online played one of four free browser games for 8 to 10 minutes, answered, and repeated it after three weeks. The games were a shooter, a platformer, a puzzle and a simulation.
- **Measure.** Agreement between the two sessions, where below .5 is poor, .5 to .75 moderate, .75 to .9 good.
- **Single questions varied a lot.** Enjoyment .704 was the best of the eleven. Immersion .365, challenge .422, mastery .447 and ease of control .479 were poor.
- **Two overall questions did better:** would you recommend the game (.791), and an overall appreciation rating (.795).
- **Longer questionnaires were steadier.** Across 24 multi-question measures from four questionnaires the average was .715. The full PXI reached .740 for immersion and .820 for challenge, but only .566 for mastery and .495 for curiosity.
- **The game matters.** For the puzzle game, nine of the eleven short measures were poor or worse. For the platformer, nine were moderate or good.
- **Wording matters.** The same players answered two single questions on immersion. "I really got into the game" scored .753 and "I was fully focused on the game" .097.

## What to do with it

- Use one enjoyment question when you need a cheap check after every session.
- To claim that a bot made the world more immersive, or made players feel capable, use the multi-question scale for that part only.
- Repeat a measurement on an unchanged build first. That shows how much scores move by themselves.
- Report an interval. With 25 people, the interval for the full PXI's curiosity score ran from .137 to .740.
- Do not read a recommendation score as experience. The authors warn that it may reflect price or general opinion.

## Terms

- **test-retest reliability** — how closely the same people's answers agree when nothing about the product has changed.
- **miniPXI / PXI** — short and full versions of the Player Experience Inventory.

## Caveats

- Stability is not validity: a steady answer can still measure the wrong thing.
- None of the four games is multiplayer or has language-model characters.
- Only 24 to 26 people per game and 25 per long questionnaire. One game per genre.
- "GEQ" in this paper is the Game Engagement Questionnaire, not the often criticised Game Experience Questionnaire.
- Experience itself may change on a second play, which lowers every score.
- Dated by arXiv version 1; the journal issue is October 2024.
