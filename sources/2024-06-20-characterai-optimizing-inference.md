---
type: source
title: "Optimizing AI Inference at Character.AI"
author: "Character.AI"
publisher: "Character.AI research blog"
url: https://research.character.ai/optimizing-inference/
published: 2024-06-20
ingested: 2026-12-29
kind: article
read: full
concepts: [persistent-characters]
---

# Optimizing AI Inference at Character.AI

**In one line:** Long chats are what a character product pays for, so shrink the stored attention state until it can be kept between turns, and send each conversation back to the server that holds it.

## What it says

- **Scale (shipped).** More than 20,000 requests per second.
- **Where the cost sits.** The average message arrives with 180 earlier ones, too many to re-read each turn. The size of the key-value (KV) cache also decides how many chats one GPU serves at a time.
- **A smaller cache by design.** Three choices in the model shrink it more than 20 times, without a loss of quality by the company's account. Multi-query attention gives a factor of 8 over the grouped-query kind in most open models. Most layers look back only 1,024 tokens, and one layer in six sees everything. Neighbouring layers share a cache, another factor of 2 to 3.
- **State kept between turns.** The cache for each prompt prefix and reply moves to ordinary server memory, indexed by a rolling hash of the tokens. The least recently used entries go first, and a partial match still helps.
- **Sticky sessions.** A dialogue returns to the server that holds its state. The reported cache rate is 95%.
- **int8 throughout.** Weights, activations and cache use 8-bit integers, and the models are trained that way.
- **Result, by the company's account.** Serving costs fell by a factor of 33 from late 2022. Commercial APIs would have cost at least 13.5 times more. A [companion post](https://blog.character.ai/optimizing-ai-inference-at-character-ai/) puts the cost at under one cent per hour of conversation.

## What to do with it

- Treat history as the main cost of a persistent character. Measure cached tokens per turn before you look for a cheaper model.
- Append to the history and leave the top of the prompt alone. A summary rewritten near the top on every turn throws the cache away.
- If you host the model, route by conversation and keep its state in server memory between messages.
- If you call an API, use its prompt cache and compare the lifetime of an entry with the pause between a player's messages.

## Terms

- **KV cache** — the attention state a model keeps for text it has already read.
- **Inter-turn caching** — keeping that state after a reply, for the next message.
- **Sticky session** — sending every request of one conversation to the same machine.

## Caveats

- Company figures, without latency, hardware or quality data.
- The attention changes require training your own model. Routing, state reuse and append-only prompts do not.
- The company later stopped building its own foundation models. A [court filing of October 2026](2026-10-13-characterai-first-day-declaration.md) says that it moved to open-weight models and cheaper GPUs, and that compute was still its largest cost.
- The original address now shows a blog index, so the [Internet Archive copy](https://web.archive.org/web/20240625000000/https://research.character.ai/optimizing-inference/) was read. Dated by the page's metadata.
