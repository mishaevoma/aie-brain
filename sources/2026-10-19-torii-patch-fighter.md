---
type: source
title: "Comparing Experiences of Speech-Driven Game Modification in Solo Play, Paired Play, and Paired Watching Using the Fighting Game PATCH FIGHTER"
author: "Maya Grace Torii, Takahito Murakami, Yoichi Ochiai"
publisher: "arXiv (University of Tsukuba)"
url: https://arxiv.org/abs/2610.26447
published: 2026-10-19
ingested: 2026-12-29
kind: paper
read: full
concepts: [ai-directors, live-parameters]
---

# Speech-driven game modification with PATCH FIGHTER

**In one line:** Two players talk while they play, a model turns the talk into settings for the next round, and code keeps every setting inside its range. People enjoyed this most when they played the changed game against each other.

## What it says

- [demo] The whole behaviour of a two-player fighting game sits in one configuration object with 91 adjustable settings, each with an allowed range.
- After every game a language model reads what was said since the last change, recent statistics and the current settings, and proposes changes.
- After every best-of-three match a second model call rewrites a short directive that steers the first.
- A rule-based step pulls values back into range and rejects unknown settings and wrong types. Applied changes are announced on screen and start with the next game.
- 27 pairs who knew each other tried three forms: alone against the computer, against each other, and together watching two computer fighters. Mean enjoyment was 5.26, 5.75 and 4.96 of 7. Afterwards 43 of 54 people most wanted to replay the paired form.
- In pairs people voiced their opinions more fully. No clear difference appeared in whether the changes went the way they wanted.
- Neither the amount of talk nor the number of changes was clearly linked to enjoyment.
- In interviews, seven pairs said that alone they mostly made themselves stronger. Against a friend an unfair change comes back at you, which pushed some towards balance. Even so, four pairs still played to win or saw one side get stronger, and one said that whoever speaks first wins.
- Watchers could not test a change, and fine numeric changes were hard to notice.

## What to do with it

- Put the rules people may change into a table with ranges. Let the model edit only that table, and validate every edit in code.
- Apply changes at a round boundary and announce them.
- Make people play under the rules they ask for.
- Decide in advance how opposing requests are settled. The paper describes no rule for this.
- Prefer changes that can be seen, such as a new move, to small numbers.
- Do not count changes as success.

## Terms

- **directive** — a short written policy that one model call updates and another follows.

## Caveats

- No condition without editing, so the pleasure of changing the game cannot be separated from that of playing a friend. The authors say this themselves.
- Acquaintances, one game, two people at most. Nothing about strangers, crowds or griefing.
- The higher rating for "my speech was reflected" in paired play depends on the statistical method.
- The model, its delay and its cost are not reported. A size handicap was removed partway through the study.
- Date is arXiv version 1.
