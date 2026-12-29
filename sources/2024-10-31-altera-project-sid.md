---
type: source
title: "Project Sid: Many-agent simulations toward AI civilization"
author: "Altera.AL (Andrew Ahn, Nic Becker, Manuel Cortes, Arda Demirci, Melissa Du, Peter Y Wang, Guangyu Robert Yang and others)"
publisher: "Altera.AL, arXiv technical report"
url: https://arxiv.org/abs/2411.00114
published: 2024-10-31
ingested: 2026-12-29
kind: paper
read: partial
concepts: [embodied-control]
---

# Project Sid: Many-agent simulations toward AI civilization

**In one line:** To talk, move and think at once without contradicting itself, an agent runs its modules in parallel over shared state, while one controller that sees only a filtered summary makes the high-level decision and announces it to all of them.

## What it says

- **Two problems named.** A small invention feeds later prompts: an agent that claims to be eating a bagel stops looking for food. And separate outputs drift apart: chat answers "Sure thing!" to a request while the action module goes exploring, so the other agent plans around a tool it never got.
- **PIANO architecture (vendor research).** About ten modules, among them memory, action awareness, goals, social awareness, talking and skills, run side by side as stateless functions that read and write one Agent State. Each has its own speed. Reflexes use small networks without an LLM.
- **Cognitive Controller.** It decides from a deliberately narrowed view of that state and broadcasts the decision. Speech is conditioned strongly on it.
- **Alternative considered.** One model call for speech and action also keeps them aligned, but by the authors' reasoning it does not scale once gaze, face and limbs are added.
- **Action awareness.** A module compares the expected with the observed result of each action. With it, 25 separate agents collected more kinds of items; the full system averaged 17 in 30 minutes, with some below 5 and the best at 30 to 40.
- **Social module.** With 50 agents over more than four hours, perceived likeability tracked true likeability better with the module (r = 0.81, slope 0.37) than without it (0.62, 0.16). In villages of 30, lasting job roles appeared only with it.
- **Rules.** After a vote lowered a tax from 20% to between 5 and 10%, agents paid 9%.
- **Scale.** 500 agents ran for 9,000 seconds. Above 1,000 the Minecraft server was overloaded and agents stopped responding at times.

## What to do with it

- Give one component the right to decide, and make speech report that decision. Do not let chat promise what the action layer has not accepted.
- Run reflexes, talk and planning at separate speeds, so that slow thought never blocks a reaction.
- Compare expected and observed state after every action, and write only the observed state to memory.
- Design the summary that the controller sees. It is where you decide how social or how focused the character is.
- Load-test the game server as well as the model.

## Terms

- **PIANO** — Parallel Information Aggregation via Neural Orchestration: concurrent modules, shared state, one narrow decision point.
- **action awareness** — checking the result of an action against what was expected.

## Caveats

- A company report without peer review. It gives no token, money or latency figures, although real-time play is its goal.
- The agents have no vision and weak spatial sense; the prompt for social goals forbids the role of builder. The authors also name missing inner drives.
- Many scores come from model judges. The culture results rest on one 500-agent run.
- The controller itself was not removed in a test: the baseline keeps it, so its effect on coherence is argued, not measured.
- Models of 2024; the authors say the progress depended on GPT-4o. No follow-up paper was found by December 2026.
- Main text and methods read in full, appendices sampled.
