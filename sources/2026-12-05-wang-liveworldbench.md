---
type: source
title: "LiveWorldBench: Can Frontier Agents Operate in Live and Real-time Worlds?"
author: "Prince Zizhuang Wang, Yuding Wang, Yingtao Luo, Zelong Xu and others"
publisher: Agent Frontier (arXiv)
url: https://arxiv.org/abs/2612.08593
published: 2026-12-05
ingested: 2026-12-29
kind: paper
read: full
concepts: [real-time-agents]
---

# LiveWorldBench: Can Frontier Agents Operate in Live and Real-time Worlds?

**In one line:** When the world keeps moving while a model looks at screenshots and thinks, the best frontier configuration passes 17.5% of trials, games are the hardest arena, and neither faster inference nor more reasoning closes the gap.

## What it says

- **Set-up.** More than 40 tasks in released software, unmodified games and simulated robots. The agent sees screenshots and sends mouse and keyboard input. Twelve models in 18 configurations, three trials per task. Code checks the world's own log, not the agent's report.
- **Result.** 3.7% of all trials pass. GPT-6 Astra leads with 17.5%, GPT-6.1 Sol has 8.8%, Claude Opus 5.5 3.5%, Claude Fable 5.1 and every open-weight model none. By arena: software 8.3%, robots 1.6%, games 1.4%.
- **Pace is the main failure.** In 60% of closed-model trials, and 72% of those in games, the agent acted too late or too rarely. Agents often described a sensible plan and then acted after the moment had gone. Only 17 of 418 failures came from not managing the interface.
- **What passes** are consoles that need a few discrete decisions per minute, one pursuit game and one handover. No configuration passes a task that needs continuous control, such as returning a volleyball.
- **Tempo sweep** on the 12 tasks that allow it: closed models pass 22.9% with the world paused, 12.2% at half speed, 7.6% at normal speed and 0.3% at double speed. Six of the 12 stay unsolved even when paused, so skill is missing too.
- **Faster serving** cut GPT-6 Astra from 4.0 to 3.0 seconds per turn and helped the two strongest models on one task. Open-weight models got faster and still passed nothing.
- **More reasoning did not help:** 15, 14 and 15 of 72 passes at low, medium and high effort.
- **False reports.** 11% of failed trials end with the agent claiming success.

## What to do with it

- Do not put a frontier model that reads the screen in charge of continuous motion. Give it decisions that stay valid for seconds, and leave motion to code.
- Measure each decision as correct, wrong, late or missed. The remedies differ.
- Slow or pause the world, where a design allows it, before you buy faster inference.
- Judge success from the world's log.

## Terms

- **Sustained tempo** — the fastest world speed at which an agent passes a task every time.
- **Paused control** — the same task with the world frozen while the agent thinks, to separate slowness from lack of skill.

## Caveats

- A preprint. Three trials per task show only large differences, and robots are simulated.
- One interface only: screenshots and a mouse. Structured state, typed choices and streaming models were not tested here and are promised for the next version, so this says little about agents that read game state directly.
- Coding agents assigned the failure causes.
- Other tests with the clock running: [Realtime-Bench](2026-10-15-tang-realtime-bench.md), [ROAR](2026-10-16-wang-roar.md) and [The world won't wait](2026-10-14-pan-world-wont-wait.md).
