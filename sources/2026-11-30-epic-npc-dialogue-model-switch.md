---
type: source
title: "Introducing a new language model for conversations that reduces latency and makes NPC dialogue more natural"
author: "rhyan.smith (Epic Games)"
publisher: "Epic Developer Community Forums"
url: https://forums.unrealengine.com/t/introducing-a-new-language-model-for-conversations-that-reduces-latency-and-makes-npc-dialogue-more-natural/2875206
published: 2026-11-30
ingested: 2026-12-29
kind: article
read: full
concepts: [voice-agents]
---

# Introducing a new language model for conversations

**In one line:** Epic replaced the hosted model behind talking characters in Fortnite with an open-weights model it tuned for character dialogue, and in its own tests the wait for a reply fell from 1.8 seconds to 1.

## What it says

- **The change.** From 30 November 2026 creators can choose `gemma-4-26b-npc-v1`, which Epic tuned from Gemma 4 26B A4B, a Google model with open weights. It takes over from Gemini 3.1 Flash-Lite.
- **Training data.** Simulated conversations only. Epic says it used no player conversations, no developer tests and no dialogue from its tools.
- **Speed.** In internal tests the median time from the player's speech to the character's reply was 1 second, against 1.8 seconds with Gemini. In live use it depends on where the player is and how busy the service is.
- **Quality.** In simulated conversations it scored higher for natural dialogue and for staying in character, and it repeated itself less. No figures are given for these.
- **Typed output.** The error rate for structured data in test cases fell from 8% to 6%.
- **The move.** Personas, prompts, Verse code and structs carry over unchanged, but a prompt tuned for Gemini can give other results. Gemini is retired on 28 February 2027. On 1 March every island that uses the feature is switched automatically.

## What to do with it

- Expect a hosted model to be replaced under you. Keep a set of test prompts and rerun it on every new model. Here the first model lasted less than eight months, and creators got three to adapt.
- Plan for typed replies that are wrong. A 6% error rate is roughly one reply in 17, so check the fields in code and have a scripted answer ready.
- If players' talk may not be used for training, simulated conversations are one way to tune a character model.

## Caveats

- Epic's own tests, without method, number of samples or hardware. A median hides the slowest replies.
- The post does not say what counts as an error in structured output.
- How the feature works is in [the documentation](2026-12-07-epic-fortnite-llm-conversations.md). It was first offered as an experiment on [16 April 2026](https://forums.unrealengine.com/t/bring-npcs-to-life-with-ai-powered-conversations/2715854).
