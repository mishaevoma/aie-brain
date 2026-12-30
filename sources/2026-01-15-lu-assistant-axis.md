---
type: source
title: "The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models"
author: "Christina Lu, Jack Gallagher, Jonathan Michala, Kyle Fish, Jack Lindsey"
publisher: "MATS, Anthropic Fellows Program, University of Oxford, Anthropic; arXiv"
url: https://arxiv.org/abs/2601.10387
published: 2026-01-15
ingested: 2026-12-29
kind: paper
read: full
concepts: [persistent-characters]
---

# The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models

**In one line:** Inside three open models one measurable direction separates "helpful assistant" from "someone else"; talk moves a model along it, and holding it in the normal range blocks some harmful role-play, though a later replication found a much smaller benefit.

## What it says

- **Method (research).** Gemma 2 27B, Qwen 3 32B and Llama 3.3 70B play 275 roles while their internal activations are recorded. The main axis runs from bards and ghosts to evaluators and consultants, and the ordinary assistant sits at that second end. It is nearly the same in all three models (correlation above 0.92).
- **Which talk causes drift.** 100 simulated conversations per topic, up to 15 turns. Coding and writing help stay near the assistant. Therapy-like talk and philosophy about AI move away.
- **What moves it.** The newest user message predicts where the reply lands (R² 0.53 to 0.77). Questions about inner life, a demand for a particular voice, and emotional disclosure push it away. Bounded tasks, technical questions and how-to requests pull it back.
- **Roles wear off.** In one case a model playing a criminal broker returned to its normal range after enough requests for explanations.
- **Distance and harm.** The further from the assistant, the more harmful replies (r 0.39 to 0.52).
- **Activation capping.** Holding the value above a floor in 8 of 64 layers (Qwen) or 16 of 80 (Llama) cut harmful replies to role-play attacks by nearly 60%, with no loss on four ability tests.

## What to do with it

- Expect a character to slide back to the assistant when players ask it to explain things. Test it with a run of how-to questions.
- Treat emotional and "are you conscious?" conversations as a separate risk, with their own checks.
- Do not cap towards the assistant to protect an invented character. That pulls it out of its role.
- If you host open weights, log this value as one drift signal among others, never as the safety check. Through an API it is not available.

## Terms

- **Assistant Axis** — the direction in a model's activations between its default assistant and other characters.
- **Activation capping** — keeping the value along that direction above a set minimum while the model writes.

## Caveats

- No product, and no frontier, mixture-of-experts or reasoning models. The users were simulated.
- It stabilises the default assistant, not a character with a personality of its own.
- A [replication of 21 December 2026](https://www.lesswrong.com/posts/CfCr7vwofGEnbbAYm/anthropic-s-assistant-axis-doesn-t-generalize-1) used other attacks and real chats. With the cap, harmful replies on Qwen fell from 79.3% to 50.1% for the original attacks and hardly at all for WildJailbreak (34.9% to 31.6%). On Llama the effect could not be reproduced. Most drift remained (93% on Llama, 77% on Qwen) when the earlier turns came from unrelated conversations, so length mattered more than topic.
- Main text read, appendices not.
