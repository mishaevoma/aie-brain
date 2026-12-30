---
type: source
title: "Realtime-Bench: Can Frontier Models Solve Real-time Interactive Problems?"
author: "Jingyu Tang, Xu Yang, Zhehao Zhang and others"
publisher: University of Texas at Austin (arXiv)
url: https://arxiv.org/abs/2610.22155
published: 2026-10-15
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation, eval-validity, real-time-agents]
---

# Realtime-Bench: Can Frontier Models Solve Real-time Interactive Problems?

**In one line:** On 50 web and game tasks that keep running during inference, the best model succeeds 44% of the time; pausing the clock multiplies most scores by two or more, and a sub-second decision model, tried on the web tasks only, is fast but still fails.

## What it says

- **Set-up.** 30 web and 20 game tasks, one screenshot per second with the clickable elements listed, 12 models. Three clocks: wall time, paused during inference, and a token clock that charges a fixed time per generated token.
- **Wall clock.** The best run reaches 44%, and the best score for passing all three attempts is 36% (GPT-6 Astra, high effort). Most models need more than a second per step.
- **People and agents are good at different things.** On web tasks the best agent reaches 52.2% and people 7.3%. In games people reach 72.0% and the best agent 31.7%. In games people act every 0.87 seconds on average; agents every 2.9 to 11.1 seconds.
- **The clock costs more than half.** At high effort, Claude Opus 5 falls from 70.0% paused to 14.0% on the wall clock, and Gemini 3.8 Flash from 70.0% to 24.0%.
- **Reasoning effort cuts both ways.** It helped all six models tested with the clock paused. On the wall clock, GPT-5.6 Sol dropped from 16.0% to 8.0% with more effort.
- **Fast is not enough.** The decision model Jev 1.13 answers in under a second and passes all three attempts on 8% of tasks. It ran only on the web tasks, as text; the games seem to count as failures. Fast models with fixed effort rarely think too long; more often than the others, they misjudge the moment and move too early or too late.
- **Why runs fail.** 41.0% of failures are about time: deliberating too long (19.0%), acting at the wrong moment (13.0%), or missing a change (9.0%).
- **Harness detail.** History is dropped in blocks, not at every step, so the cached prefix survives.

## What to do with it

- Set reasoning effort by the time that is left, not only by how hard the question is.
- Test an agent paused and live. A large gap points to slow serving or too much thinking. Low scores on both clocks point to missing skill.
- Give games to people or to code for reactions, and to models for rules, plans and talk.

## Terms

- **Token clock** — a test clock that advances with generated tokens, so that slow serving does not hide poor timing judgement.
- **Pass^3** — the share of tasks solved in all three attempts.

## Caveats

- A preprint, in its fifth version by 30 November 2026. The web tasks and the game adaptations were written for the benchmark.
- One frame per second hides fast events from every model.
- Other tests with the clock running: [ROAR](2026-10-16-wang-roar.md), [The world won't wait](2026-10-14-pan-world-wont-wait.md) and [LiveWorldBench](2026-12-05-wang-liveworldbench.md).
- A model labelled the failure causes. The human study had 27 people.
