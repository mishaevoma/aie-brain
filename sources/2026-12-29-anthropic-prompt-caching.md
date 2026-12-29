---
type: source
title: "Prompt caching"
author: "Anthropic"
publisher: "Claude Platform Docs"
url: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
published: 2026-12-29
ingested: 2026-12-29
kind: docs
read: full
concepts: [context-engineering, real-time-agents]
---

# Prompt caching

**In one line:** The cache matches an exact prefix written at a marker you placed, for five minutes by default, so a loop that calls often stays warm for free, provided everything that changes sits after the marker.

## What it says

- **What is matched.** Tools, then system prompt, then messages, up to a marked block. A change at one level invalidates that level and everything after it.
- **Lifetime.** Five minutes, or one hour at a higher write price. Every hit renews it at no extra charge. The clock runs from the start of a request, so a reply that streams for four minutes leaves about one.
- **Price.** A write costs 1.25 times normal input for five minutes and 2 times for an hour. A read costs 0.1 times, falling to 0.05 on Opus and Sonnet 5.5 and 5.6, and to 0.025 on Fable and Mythos 5.1 and 5.2. For Haiku 5.5 with prompts up to 100,000 tokens, a million tokens cost $0.10 fresh, $0.125 to write and $0.01 to read.
- **Minimum length.** 512 tokens on the current models, but 1,024 on Sonnet 5 and 4,096 on Haiku 4.5. A shorter prompt is processed uncached, with no error.
- **Placement.** Up to four markers. An entry is written only at a marker, and a lookup walks back at most 20 blocks, so a marker on a block holding a timestamp pays for a write every time and never gets a read.
- **What breaks it.** Editing a tool definition clears everything. Switching fast mode clears system and messages. Changing tool choice, adding or removing images, or changing thinking or effort clears at least the messages. JSON keys in unstable order, which some languages produce, also break it.
- **Changing course safely.** Append a system message to the conversation instead of editing the system prompt. On supported models an effort change can travel the same way.
- **Pre-warming.** A request with `max_tokens: 0` and an explicit marker writes the cache and returns without output. Repeat it within the lifetime.
- **Parallel calls.** An entry becomes readable only once the first response starts, so simultaneous first calls all miss.
- **Limits of the effect.** Caching does not speed up output. Hits do not count against rate limits. Entries are never shared between organisations.

## What to do with it

- Order the prompt by rate of change: rules and tools, then character and memory, then an append-only event log, then the current state and clock.
- Keep one tool list for the whole session. Restrict choices in the newest message rather than by editing tools.
- Compare the gap between calls with the lifetime. A character called every few seconds needs only the five-minute cache; one that sleeps for ten minutes needs the hour or a timed warm-up.
- When many characters share a prefix, warm it once before releasing them together.
- Log cache reads and writes for each call, and alert when reads fall to zero.

## Terms

- **Cache breakpoint** — the `cache_control` marker that ends a cacheable prefix.
- **Lookback window** — the 20 positions searched backwards for an earlier write.
- **Pre-warming** — writing the cache before a user is waiting.

## Caveats

- Undated documentation, read on 29 December 2026; the date above is the day it was read. Prices and minimums change with each model.
- It promises better first-token times for long prompts but gives no measurements. Anthropic's own [cookbook](2026-10-16-anthropic-latency-optimization.md) of October 2026 found no gain at about 17,000 tokens.
- One provider only. [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching) and [Google](https://ai.google.dev/gemini-api/docs/caching) set different minimums, lifetimes and write prices.
- The ordering and timing advice for characters is an inference from the rules, not something the page says.
