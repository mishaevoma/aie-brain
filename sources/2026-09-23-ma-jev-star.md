---
type: source
title: "Think Slow, Commit, Act Fast: Language-Model Plans as Commitments for Real-Time StarCraft II"
author: "Weiyu Ma, Xinyu Cui, Liangbing Zhao, Yongcheng Zeng, Yue Deng, Jian Zhao"
publisher: "Institute of Automation of the Chinese Academy of Sciences and Beijing Zhongguancun Academy; arXiv"
url: https://arxiv.org/abs/2609.27331
published: 2026-09-23
ingested: 2026-12-29
kind: paper
read: full
concepts: [embodied-control, real-time-agents]
---

# Think Slow, Commit, Act Fast: Language-Model Plans as Commitments for Real-Time StarCraft II

**In one line:** Let the slow model's plan remove options from the fast model's menu in code, instead of asking the fast model to follow advice.

## What it says

- **Two speeds, no pause.** In JEV-Star, GPT-6 Astra writes a strategic plan in a median 31.5 seconds. JEV, a hosted low-latency model that only picks one entry from a list, answers in a median 0.375 seconds. Neither was trained on StarCraft II.
- **A plan is a set of filters.** Ordinary code turns it into worker and base caps, a list of allowed spending, one reserved purchase, and an army stance with thresholds and a minimum duration. In the first ten games this cut the options per decision from 9.9 to 4.0 on average. Production order and free text stay advisory.
- **Rules against stale plans.** Replanning starts every 60 game seconds or on events such as an attack or a new threat. A new plan is installed only when no urgent event has overtaken it, it is valid, and what it was based on is no more than 60 seconds old. Action choices based on observations older than four seconds are dropped. Legality and plan version are checked again just before execution.
- **The rules were used.** Of 151 returned plans, 36 were discarded as overtaken and three as inconsistent. Forty-four actions were dropped because the plan changed in the meantime.
- **First comparison, ten games each against the strongest built-in opponent that does not cheat.** JEV-Star won nine. JEV alone won none, the plan as mere advice two, and Astra choosing every action none, at 9.9 seconds per action.
- **Controlled study, ten games each.** The full system won seven. Without the spending filter it won three and expanded its economy in two games instead of ten. When action choices waited for the planner it won three, with a longest silence of 47.3 seconds instead of 10.6. A fixed rule choosing from the same menu won none.
- **A fixed schedule won all ten.** Seven earlier plans, enforced through the same interface with no live planning, were enough here.
- **Evidence level: demo.**

## What to do with it

- Compile plan fields into checks on each candidate action. Do not rely on a prompt that says "follow the plan".
- Give every plan a version, an observation time, an expiry, and a list of events that cancel it.
- Keep the last valid plan in force while the next one is written, and throw late plans away.
- Write emergency exceptions in code, so that defence can break the budget.
- Test a small set of prepared plans as the baseline before paying for live planning.

## Terms

- **commitment** — a plan field that code enforces by removing options.
- **reservation** — a future purchase whose cost other purchases may not touch.
- **dispatch age** — time from requesting an action to executing it.

## Caveats

- Ten games per condition, one map, one matchup, a built-in opponent. No difference in wins is significant after correction (smallest adjusted p = 0.078).
- The advice version also differed in prompts, checks and transport. Seven against three is the cleaner test of enforcement.
- A follow-up on replanning, other opponents and other maps stopped after 23 of 130 games. In four of those with the same opening plan, the version that could replan won twice and the frozen one lost twice. The system won neither of its two games against an early rush. The authors do not take the ten wins of the fixed schedule as proof that replanning is unnecessary: a single plan kept for the whole game lost both times.
- JEV cost USD 1.40 for ten games. The cost of GPT-6 is not given; the abstract on the arXiv page still names USD 3.56 a game from the first version. JEV belongs to a vendor, so repeating the work depends on that service.
- Figures are from version 2 (10 December 2026). The arXiv listing keeps the first title, "JEV-Star: Fast, Low-Cost StarCraft II Control with Language-Model Planning". Dated by version 1.
