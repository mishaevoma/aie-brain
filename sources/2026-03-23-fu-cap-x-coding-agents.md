---
type: source
title: "CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation"
author: "Letian Fu, Justin Yu, Karim El-Refai, Ethan Kou, Haoru Xue, Huang Huang, Wenli Xiao, Guanzhi Wang, Dantong Niu, Fei-Fei Li, Guanya Shi, Jiajun Wu, Shankar Sastry, Yuke Zhu, Ken Goldberg, Linxi Fan"
publisher: "NVIDIA, UC Berkeley, Stanford and Carnegie Mellon; ICML 2026, arXiv"
url: https://arxiv.org/abs/2603.22435
published: 2026-03-23
ingested: 2026-12-29
kind: paper
read: partial
concepts: [embodied-control, world-perception]
---

# CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation

**In one line:** When a language model writes the control program, success depends heavily on the functions people gave it; feedback over several turns, in text, wins back much of what is lost when those functions are taken away.

## What it says

- **The question.** Code as Policies (2022) showed that a model can write robot programs from a few examples, using high-level functions made by people. CaP-X measures how much of the success was due to those functions.
- **The test.** Twelve models, seven core manipulation tasks in simulation, 100 trials per setting, with either ready-made high-level functions or raw perception and motion calls.
- **Scaffolding matters.** Success rises steadily as the functions become more high-level. No model matched human-written programs (88.5% on average) in a single attempt.
- **Text feedback helps, raw images hurt.** Returning printed output and error traces over several turns improved most models. Adding camera images to the same loop lowered success. Having a vision-language model describe in words what changed worked best.
- **What closes the gap.** Gemini 3 Pro with low-level functions rose from 24% to 55% with several turns and described changes, to 59% with nine helper functions collected from successful runs, to 66% with nine parallel drafts merged into one, and to 68% with drafts from three models. The final agent equalled or beat human code on four of the seven tasks.
- **Training a small model.** Reinforcement learning on Qwen2.5-Coder-7B raised simulated cube lifting from 25% to 80% and stacking from 4% to 44%. On a real arm the figures were 24% to 84% and 12% to 76%.
- **It is slow.** In a cube-stacking test, writing the code took 6.8 to 23.8 seconds, and a multi-turn trial with described changes 113.6 seconds.
- **Evidence level: demo.** Simulation plus laboratory robots.

## What to do with it

- Invest in the function library first. Clear signatures and short usage examples in the documentation helped almost every model.
- Return errors and state as text, and describe visual changes in words instead of attaching frames.
- Collect helper functions from successful runs, review them, and add them to the library.
- Write code between actions, never inside the control loop. A program should cover a whole manoeuvre and then run without the model.
- Budget for several attempts and an explicit check that the goal was reached.

## Terms

- **code as policy** — a program written by a model that reads perception results and calls control functions.
- **visual differencing** — a second model describes in text what changed between two images and whether the task is done.

## Caveats

- The human programs were refined over many trials, for hours or up to three weeks per task. A model's single attempt was not, so the two are not alike.
- The authors call the approach brittle where continuous feedback is needed, such as insertion or pouring, and suggest leaving that motion to a learned policy.
- The sandbox gets little attention. The 2022 paper is clearer: reject imports, double-underscore names, `exec` and `eval`, and expose only approved functions.
- Version 2 (July 2026) read: main text and the appendices on limits, timing and human effort. Most prompts, code listings and per-task tables skipped. Dated by arXiv version 1.
