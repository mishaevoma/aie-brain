---
type: source
title: "Voyager: An Open-Ended Embodied Agent with Large Language Models"
author: "Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke Zhu, Linxi Fan, Anima Anandkumar"
publisher: "NVIDIA, Caltech, UT Austin, Stanford, UW Madison; arXiv"
url: https://arxiv.org/abs/2305.16291
published: 2023-05-25
ingested: 2026-12-29
kind: paper
read: partial
concepts: [embodied-control]
---

# Voyager: An Open-Ended Embodied Agent with Large Language Models

**In one line:** An agent can learn without training if it writes its actions as code, keeps only the programs that a separate check confirms, and looks them up by description when a harder task comes along.

## What it says

- **Set-up (research demo).** `gpt-4-0314` writes JavaScript for the Mineflayer library and the program plays Minecraft. GPT-3.5 handles cheap text jobs such as describing a skill.
- **Curriculum.** The model proposes the next task from the agent's state and its record of done and failed tasks, with the instruction not to pick something too hard.
- **Skill library.** Each verified program is stored under the embedding of its description. The five closest programs go into the prompt for the next task, so new code can call old code. On 309 samples the right skill was first in 80.2% of cases and among the first five in 96.5%.
- **Repair loop.** The program runs, and the next prompt receives game feedback, execution errors and the verdict of a second GPT-4 call that judges success and says what is missing. After four failed rounds the agent takes another task.
- **Results.** 63 different items in 160 prompting iterations, 3.3 times the baselines. Diamond tools were reached in one of three runs, after 102 iterations.
- **Transfer.** In a fresh world with an empty inventory, four new tasks succeeded in three of three attempts, in 18 to 21 iterations. Without the library it took 26 to 36. The library also helped AutoGPT.
- **Ablations.** A random curriculum cut items by 93%, removing self-verification by 73%. Without the library, progress flattened late in the run. GPT-4 found 5.7 times as many items as GPT-3.5.
- **Failures.** The curriculum asks for items that do not exist (a copper sword), code uses cobblestone as fuel or calls functions that the API lacks, and the verifier sometimes misses a success.

## What to do with it

- Save a skill only after a check that is separate from the code that wrote it. That check mattered most among the feedback types.
- Feed back the reason for a failure ("needs two more planks"), not only the fact.
- Put a limit on repair rounds and move on.
- Validate item and function names against the real registry before running generated code.
- Write skills offline or in a test world, then ship them. The transfer result shows that a finished library is useful without further learning.

## Terms

- **skill library** — verified programs indexed by the embedding of their description.
- **automatic curriculum** — the model's own choice of the next task, based on what the agent has and has done.
- **self-verification** — a second model call that decides whether the task succeeded and criticises the attempt.

## Caveats

- Progress is counted in prompting iterations. The paper gives no run time and no dollar total; it says that GPT-4 cost 15 times as much as GPT-3.5.
- Easier than live play: text state instead of vision, and the inventory survives death.
- Nothing describes how a skill is corrected or removed later. [Programmatic Skill Networks](2026-01-07-shi-programmatic-skill-networks.md) (January 2026) reports that a flat library like this one loses earlier skills as it grows.
- In the tool-progress table the library made little difference up to iron tools (21 against 29 iterations, with wide spread).
- Generated code runs with the rights of the process. The paper does not discuss sandboxing in its main text.
- Main text of version 2 (October 2023) read in full, appendices sampled. Dated by arXiv version 1.
