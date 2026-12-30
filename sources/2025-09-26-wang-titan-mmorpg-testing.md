---
type: source
title: "Leveraging LLM Agents for Automated Video Game Testing"
author: "Chengjia Wang, Lanling Tang, Ming Yuan, Jiongchi Yu, Xiaofei Xie, Jiajun Bu"
publisher: "Zhejiang University, NetEase Fuxi AI Lab, Singapore Management University; arXiv"
url: https://arxiv.org/abs/2509.22170
published: 2025-09-26
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation]
---

# Leveraging LLM Agents for Automated Video Game Testing

**In one line:** In two live online role-playing games, a language-model tester found more known bugs than a learned bot or human testers, but three in ten of its alarms were false.

## What it says

- **Test.** The system, TITAN, played ten quests in each of two commercial MMORPGs, one on PC and one on mobile. The quests contained bugs taken from six months of the studios' own reports. It ran on GPT-4o at temperature 0, five times per quest.
- **Completion and coverage.** TITAN finished 95% of quests, a plain ReAct agent 83%, the reinforcement-learning tester Wuji 82% and professional testers 100%. State coverage was 73%, 60% and 55%; testers reached 27% in one game and 41% in the other.
- **Bugs.** TITAN found 15 across both games. The next best automated method found 9 and the testers 5.
- **False alarms:** 30%, which the authors put down mainly to poor state abstraction.
- **What the model sees.** Raw state is cut to a few labelled facts, for example health as high, medium or low. About five sensible actions are suggested at each step, and a script checks that the chosen one is valid.
- **Getting unstuck.** After 20 actions without progress the agent reviews its history and screenshots, then changes plan or reports a possible bug.
- **Three detectors:** crash, stalled task, and an action or quest running far beyond its usual time.
- **New bugs.** It found four nobody had reported. Among them: walls a character could pass through, because collision data had not loaded; a freeze when an item was used from an on-screen button instead of the inventory; and a quest that asked for six kills but completed after five.
- **Ablation, PC game.** Without state abstraction, completion fell from 96% to 72%, bugs from 9 to 6, and time rose from 704 to 1,015 minutes. Without reflection, coverage fell most, from 72% to 55%.
- **Deployment.** The authors report use in eight game QA pipelines. [vendor claim]

## What to do with it

- Spend the first effort on the state summary, not on the prompt or the planner.
- Make the agent finish quests reliably before asking it to explore.
- Add cheap detectors that need no judgement: crash, no progress, unusual duration.
- Route every report through a person, and track the false-alarm rate as a cost.
- Vary how an action is performed. The new bugs came from doing allowed things in an unusual way or order.

## Terms

- **oracle** — a rule that decides whether what happened is a bug.
- **state abstraction** — turning raw game values into a few labelled facts.

## Caveats

- The bug counts do not agree with each other. For the mobile game one table gives ReAct 2, Wuji 4 and testers 3; the next gives 5, 2 and 1. The text's rates of 82%, 45.5% and 18% fit only the PC game's counts, and only if it held 11 bugs, while the text says nine.
- The authors rebuilt Wuji themselves and stopped it after 60 minutes per quest. The three testers were new to the games. Scripted tests were not compared.
- The text says the reflection step matters most, but the ablation table shows larger losses in completion and bugs without state abstraction.
- No token or money cost is given. One model was tried. Two authors work at NetEase.
- Dated by arXiv version 1.
