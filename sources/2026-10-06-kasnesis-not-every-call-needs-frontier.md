---
type: source
title: "Not Every Call Needs a Frontier Model: Per-Call-Site Evaluation of Small Language Models in a Deployed Agentic Home-Automation System"
author: "Panagiotis Kasnesis, Christos Chatzigeorgiou, Lazaros Toumanidis, Amalia Contiero Syropoulou"
publisher: "University of West Attica, Waldiez, ThinGenious; NeurIPS 2026 Workshop on SLMs for Agentic Systems, arXiv"
url: https://arxiv.org/abs/2610.09021
published: 2026-10-06
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation, persistent-characters, tool-design]
---

# Not Every Call Needs a Frontier Model: Per-Call-Site Evaluation of Small Language Models in a Deployed Agentic Home-Automation System

**In one line:** Test each kind of model call on its own: a mid-sized local model matched hosted ones at routing, labelling, acting and planning and lost only at writing code, but several small models act on impossible requests, which average accuracy hides.

## What it says

- **Setting (deployed).** Wactorz, an open-source home-automation system in two buildings. Five call sites: intent, action label, device action (JSON calls against a live device list), plan, code. 280 cases, nine models, 4-bit local builds.
- **Overall accuracy.** Claude Sonnet 5 95.4%, Gemma4 26B 90.7%, Claude Haiku 4.5 89.6%, Gemma4 12B 88.2%, Gemma4 E4B 78.6%, Gemma4 E2B 57.1%, Qwen3.5 2B 53.2%.
- **By site.** On four of the five, the best local model was statistically level with both hosted models. Only code separated them.
- **Bigger is not always better.** At device actions Qwen3.5 4B scored 50.9% and its 2B sibling 62.1%.
- **Two opposite failures.** Asked for a device that the building does not have, Gemma4 E2B acted anyway in 87.2% of cases and Qwen3.5 2B in 66.7%. Qwen3.5 4B did nothing in 72.7% of valid cases. The 0.8B model returned the same empty list every time.
- **Forcing valid output would not fix this.** Of 70 calls made on impossible requests, 53 already named a real device, just not the one that was meant.
- **The biggest bill is not the hardest call.** In the test runs device actions took 81% of what Claude Sonnet 5 cost, because that prompt carries the whole device list (28,122 tokens). They were 116 of the 280 cases. Gemma4 12B, run locally, scored 95.7% there.
- **Live check, judged by a person.** 39 of 43 with everything hosted, 39 of 43 with only planning and code hosted at 28% of the spend, 35 of 43 with everything local.

## What to do with it

- List your call sites (talk, choose an action, plan, summarise) and pick a model for each.
- Test the action menu with impossible and near-miss requests. Report acting when it should and refusing when it should as a pair.
- Keep "do nothing" as a legal answer, and check the target in game code before anything moves.
- Shorten the most expensive prompt first, for example by listing only what is near the character.

## Terms

- **Call site** — one place in the program where a model is called, with its own prompt and output.
- **Over-actuation** — acting when the right answer was to do nothing.

## Caveats

- A home, not a game. One pass per case, answers labelled by the authors, one unblinded person judging the live test.
- The Gemma builds were trained for 4-bit use and the Qwen builds were not, which may explain some of it.
- Local device actions took 2.1 to 14.0 s on a 128 GB machine, too slow for play.
- Two of the three affiliations are companies. Main text read, appendices sampled.
