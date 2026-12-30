---
type: source
title: "Collaborating Action by Action: A Multi-agent LLM Framework for Embodied Reasoning"
author: "Isadora White, Kolby Nottingham, Ayush Maniar, Max Robinson, Hansen Lillemark, Mehul Maheshwari, Lianhui Qin, Prithviraj Ammanabrolu"
publisher: "University of California San Diego, Latitude Games, Emergent Garden; arXiv"
url: https://arxiv.org/abs/2504.17950
published: 2025-04-24
ingested: 2026-12-29
kind: paper
read: partial
concepts: [multi-agent-systems]
---

# Collaborating Action by Action: A Multi-agent LLM Framework for Embodied Reasoning

**In one line:** In a shared world, more agents made the result worse, not better, because telling each other the plan and staying out of each other's way cost more than the extra hands brought.

## What it says

- **MINDcraft.** An open-source framework (shipped, popular with players before the paper) in which a model controls a Minecraft character through 47 tools such as `!givePlayer`. A tool covers a whole small job: find the player, walk there, drop the item. A separate command lets the model write its own code when no tool fits.
- **Observation.** The model asks for what it needs through query commands and reads text. In early tests, screenshots did not change results much.
- **Conversation manager.** Only two agents talk at a time. If one of them is acting, replies are slowed; if both are, the talk pauses until the actions finish.
- **MineCollab.** Crafting, cooking and building tasks for two to five agents. Crafting and cooking count success; building is scored by closeness to a blueprint.
- **Scores (crafting, cooking, building).** Claude 3.5 Sonnet 0.47, 0.64, 0.36. GPT-4o 0.17, 0.40, 0.31. Llama 3.3 70B 0.16, 0.36, 0.19. Llama 3 8B scored almost nothing until it was tuned on successful runs: 0.28, 0.18, 0.20.
- **Team size.** Going from two to five agents, success fell from as much as 90% to below 30%.
- **Cost of telling.** Having to explain a detailed plan to a partner lowered success by about 15%.
- **What the prompt parts bring (crafting, Llama 70B).** Full 36%; without memory 12%; without examples 12%; without communication 0%. Memory here is a summary written for the goal every 15 steps.
- **Typical failures.** Agents tear down blocks that a partner just placed, do the same job twice, never ask for the recipe that the partner holds, or ignore the plan they were given.

## What to do with it

- Start with one agent per job. Add a second one only when a test shows that it helps.
- Give agents finished tools for frequent actions and retrieve a few worked examples for the current situation.
- Slow or pause chat between agents while their bodies are busy.
- Hold the shared plan, claims on tasks and recipes in game state that every agent can read, not in chat.
- Protect work in progress: refuse to break blocks that a teammate placed for the same goal.

## Terms

- **MINDcraft** — the framework that connects models to Minecraft through tools and queries.
- **MineCollab** — the set of collaborative tasks built on it.

## Caveats

- Models of 2024 to early 2025, and agents only. People did not play in the measured runs.
- The abstract says "as much as 15%", the main text "over 15%". Building with three or more agents was not run on closed models because of the budget.
- No token, money or time figures.
- The live project has moved on; its code sandbox has [a note of its own](2026-12-14-mindcraft-code-sandbox.md). [Release 0.2.0](https://github.com/mindcraft-bots/mindcraft/releases) (December 2026) no longer contains MineCollab or the commands for conversation between bots, and code written by the model is [off by default](https://github.com/mindcraft-bots/mindcraft).
- Main text and most appendices read. Dated by arXiv version 1.
