---
type: source
title: "AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?"
author: "AAAWorld Team (Pengfei Zhou, Yixing Ma, Weidong Tang and others)"
publisher: "arXiv"
url: https://arxiv.org/abs/2611.38800
published: 2026-11-28
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation, eval-validity]
---

# AAAWorld

**In one line:** An automatic checklist tells you that a generated game runs. It says almost nothing about whether people like it, and an agent that improved its games against the checklist made them worse for players.

## What it says

- [demo] Each task asks a coding agent for a small playable browser scene modelled on a commercial game. The main study has 979 playable versions from eight models.
- 63 screened players gave 11,794 ratings, at least ten per version, always after playing. The median session lasted 73 seconds.
- The automatic score comes from an agent that drives a browser through six gates and 41 checks. Its average was 84.84 of 100. Players put the same games at 39.86% of the quality of the reference game.
- The two correlate at 0.174, and at 0.025 among the 715 versions with an automatic score of 80 or more.
- The best model depends on the yardstick. On easy tasks Opus 5.5 led the automatic score (86.75 against 81.95) and GPT-6 Astra the player rating (46.61 against 40.94).
- Fifteen tasks went through four rounds in two coding harnesses. Player scores and comments raised the player rating by 5.19 and 4.93 points, and notes from developers by 3.88 and 2.55. Fixed prompts changed little.
- Feeding back the automatic report lowered the player rating by 3.72 and 2.97 points, while the automatic score went up.
- Of the four rated qualities, playability weighs most in the overall rating, ahead of visuals.
- A reviewer model trained on player ratings missed them by 7.45 points on unseen tasks, against 24.82 for an untrained frontier model. The two ranked games about equally well (0.383 and 0.381).

## What to do with it

- Use automatic checks as a gate for broken builds, and never as the target of an improvement loop.
- Give the revising agent players' scores and comments on the last build.
- Have several people play each version before release, even for a minute.
- Rate playability, stability, visuals and feedback separately, and repair the weakest first.
- Test the revision on people who did not give the feedback.

## Terms

- **Reference Attainment** — player-judged quality as a percentage of a named commercial game.
- **Obj-RSI** — the loop in which an agent revises its game from the automatic report.

## Caveats

- Small scenes, played briefly. Nothing here measures retention, multiplayer or a full game.
- The revision result rests on 15 tasks and GPT-6 Astra alone. Some final raters had also given feedback. Without them the lead over the automatic loop is 3.67 and 5.01 points.
- A famous game is a harsh yardstick, so read the 40% as relative.
- No contradiction with [GameGen-Verifier](2026-05-08-jia-gamegen-verifier.md) (May 2026), which checks whether rules work. This paper asks how good the game is.
- Version 2 (16 December 2026) was read: main text in full, most of the appendix. Dated by version 1.
