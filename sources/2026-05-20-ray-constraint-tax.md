---
type: source
title: "The Constraint Tax: Measuring Validity-Correctness Tradeoffs in Structured Outputs for Small Language Models"
author: "Jaideep Ray"
publisher: "arXiv"
url: https://arxiv.org/abs/2605.26128
published: 2026-05-20
ingested: 2026-12-29
kind: paper
read: full
concepts: [tool-design]
---

# The Constraint Tax: Measuring Validity-Correctness Tradeoffs in Structured Outputs for Small Language Models

**In one line:** Forcing a very small model into a schema makes every reply parse and can make more of them wrong, so count outputs that are valid but wrong, and let the model settle its answer before you package it.

## What it says

- **Test.** 15,000 replies from Qwen2.5-0.5B, Qwen2.5-1.5B and SmolLM2-1.7B on synthetic tasks with exact answers. JSON requested in the prompt is compared with JSON enforced while the model writes.
- **Average effect of enforcement.** Valid replies rise from 61.5% to 100.0%. Correct answers fall from 19.7% to 11.0%. Replies that are valid but wrong rise from 49.5% to 88.9%.
- **The usable result barely moves in that test** (12.0% against 11.0%), because many correct answers from the prompt-only mode came in broken JSON.
- **A tool call shows the harm.** For calendar requests on Qwen2.5-1.5B both modes were 100% valid, yet 91.5% of prompted calls were right and only 48.0% of enforced ones. Of 104 wrong calls, 102 had nothing wrong but the duration, for example 180 minutes in place of 30.
- **No time is saved.** 1.63 s prompted, 1.69 s enforced.
- **A 3B model has the problem too:** Qwen2.5-3B fell from 39.0% to 23.7%.
- **It is not universal.** SmolLM2 gained from enforcement, because its prompted JSON was poor. Its score also changed with the serving software: 18.7% on vLLM, 25.7% on SGLang.
- **Order helps.** In a smaller study of four models, answer-only schemas gave 26.8% usable results, a short rationale before the answer 36.5%, and solving first and packaging afterwards 40.7%, with every reply valid.

## What to do with it

- Log four numbers for every action call: valid, correct, usable, and valid but wrong. Alert on the last one, since no parser will catch it.
- Try JSON requested in the prompt on your own actions before you enforce a schema.
- Give the model few fields to fill. Let code supply durations, coordinates and ids that it already knows.
- If the choice needs thought, put the reasoning field before the answer, or package in a second step.
- Test again after any change of model, schema or serving software.

## Terms

- **Constraint tax** — accuracy lost when the same model on the same tasks must follow an enforced format.
- **Constrained decoding** — blocking every next token that would break the format.

## Caveats

- One author, an 8-page preprint, invented tasks, and tiny models that score low in every mode. Qwen has released several newer generations since.
- [StructureBench](https://www.ijcai.org/proceedings/2026/0267.pdf) (IJCAI 2026) is more favourable for JSON and tool calls. With Qwen3-0.6B and XGrammar, enforcement repaired 94.8% of invalid replies, and 70.5% of the repaired ones were also right. It counts only replies that were broken to begin with.
- Neither paper has a model choose from a game's action menu.
