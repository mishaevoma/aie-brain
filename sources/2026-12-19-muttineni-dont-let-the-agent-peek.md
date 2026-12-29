---
type: source
title: "Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests"
author: "Venkata Muttineni, Maureen Gager"
publisher: "arXiv"
url: https://arxiv.org/abs/2612.31884
published: 2026-12-19
ingested: 2026-12-29
kind: paper
read: full
concepts: [live-parameters]
---

# Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests

**In one line:** let the model read the test plan before it sees any numbers, let code judge the numbers against that locked plan, and give the model no power to overrule the code.

## What it says

- [simulation] 630 experiments with known truth, about 35,000 users per arm. Four of seven kinds hold a trap: a lucky early look, a broken split, a side metric significant by chance, or a user mix that reverses the result.
- **Plain prompt, small open models (1.5 to 7 billion parameters):** 45% to 100% of trapped experiments were shipped.
- **A checklist in the prompt** was unreliable. Qwen2.5-3B shipped fewer traps, but its rate on real improvements fell from 0.761 to 0.239. On traps Qwen2.5-7B got worse, 0.447 to 0.578.
- **Frontier models erred the other way.** With a plain prompt, neither Claude Opus 5.5 nor GPT-6.1 shipped a trap, but they shipped only 46.7% and 47.5% of real improvements. DeepSeek V4 Pro shipped 23.3% of traps, mostly broken splits.
- **The guard.** The model extracts main metric, length, significance level and split from the brief. Code then checks split, user mix, a stricter threshold for early looks, and the main metric only.
- **Enforced,** it held shipped traps to 0.6% or less for every model, and frontier models shipped 92% to 98% of real improvements.
- **Advice is not enough.** Told by a senior person to ignore the checks, small models that only read the guard's report shipped up to 99% of traps.
- **Cost.** DeepSeek with the guard cost $1.71 per 1,000 decisions at 99.5% accuracy; Opus without it cost $7.99 at 84.0%.
- The weak point is reading the plan. One small model found the main metric in only 77% of paraphrased briefs.

## What to do with it

- When an agent proposes a live change, make it state metric, duration, threshold and split first. Store it where the agent cannot edit it.
- Compute the verdict in code and block any launch the plan does not allow.
- An agent that polls a dashboard is peeking. Use a threshold made for repeated looks.
- Have a person confirm the extracted plan when the test is set up.
- Send a person the wins that code cleared but the model declined.

## Terms

- **peeking** — stopping a test at the first look that seems significant.
- **sample ratio mismatch** — arm sizes that differ from the planned split, a sign of broken assignment or logging.

## Caveats

- A preprint, dated by its first arXiv version. Simulated data only; each trap appears alone and is visible on the dashboard.
- Frontier models saw 420 of the 630 cases, at low reasoning effort. Three pre-registered criteria were not met, which the authors report.
- 35,000 users per arm is far beyond a small game, and no guard can create missing evidence.
