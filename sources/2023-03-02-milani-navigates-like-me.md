---
type: source
title: "Navigates Like Me: Understanding How People Evaluate Human-Like AI in Video Games"
author: "Stephanie Milani, Arthur Juliani, Ida Momennejad, Raluca Georgescu, Jaroslaw Rzpecki, Alison Shaw, Gavin Costello, Fei Fang, Sam Devlin, Katja Hofmann"
publisher: "CHI 2023, arXiv 2303.02160"
url: https://arxiv.org/abs/2303.02160
published: 2023-03-02
ingested: 2026-12-29
kind: paper
read: partial
concepts: [believable-bots, bot-evaluation]
---

# Navigates Like Me: Understanding How People Evaluate Human-Like AI in Video Games

**In one line:** Viewers judge a game character human mainly by how smoothly it moves, so three small penalties and finer turning made a learned agent hard to tell from a person when task skill alone did not.

## What it says

- **Setting** [demo]. Walking to one of 16 goals in a commercial four-against-four combat game, seen from behind the character. All agents end at about 60 steps, so skill does not explain the differences.
- **What gave earlier agents away.** Wild camera swings and sudden turns, frequent wall collisions, and moving too slowly at times.
- **The fix.** One learned agent got reward penalties for camera changes above a threshold, for touching walls (-0.05) and for covering too little ground (-0.01). Its action set grew from 8 to 14, with turns of 18, 36, 45, 54, 72 and 90 degrees to each side.
- **The test.** Paid crowd workers saw six pairs of videos, chose the more human one, explained why and rated their certainty. An agent passes if the 95% confidence interval of median accuracy includes 0.5.
- **Result.** Judges scored 0.83 against each of the two older agents (50 judges per agent) and 0.50 against the new one (92 judges). Only the new one passes.
- **Reasons.** In 395 coded explanations, smoothness made up about 40% of the codes for human-like movement and 49% for the opposite. Goal direction and reacting to surroundings followed.
- **Judges mislead themselves.** Certainty did not track accuracy, and neither did familiarity with games. Less accurate judges expected AI to be smoother than people.
- **The question is ambiguous.** Of 53 sampled answers, 40 did not show whether the judge meant a real person walking or a player with a controller. A brief bump into a wall read as a distracted player.
- **Intent.** The authors want convincing characters. They say they do not want players to believe that an agent is a person.

## What to do with it

- Fix movement first: limit turn speed, offer finer turn angles, and penalise wall contact and dawdling.
- Track human-likeness separately from task success. The second does not imply the first.
- Write the test question precisely: "controlled by a player" or "moves like a real person".
- Use a forced choice against real human clips with a pass rule fixed in advance. Do not rely on stated confidence.
- Test on video first, then in play, where judging competes with playing for attention.

## Terms

- **Human Navigation Turing Test (HNTT)** — people pick which of two navigation videos looks more human.
- **reward shaping** — adding small rewards or penalties for how a task is done, not only for finishing it.

## Caveats

- The main text was read in full, the appendices were not.
- One proprietary game, one simple task, short clips, no combat, no interaction. The authors expect game experience to matter in fuller settings, and a [2021 study](https://www.frontiersin.org/articles/10.3389/fcomp.2021.774763/full) of shooter bots found that people who usually play shooters or action games judge best. How often they play showed no significant link.
- Passing means the judges could not tell, not that players liked the agent more.
- The paper gives a step as about 5 seconds and also 60 steps as about 12 seconds. Both cannot be right.
- Dated by arXiv version 1.
