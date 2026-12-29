---
type: source
title: "Latency Optimization on the Claude API"
author: "Anthropic"
publisher: "Claude Cookbook"
url: https://platform.claude.com/cookbook/latency-optimization-latency-optimization
published: 2026-10-16
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# Latency Optimization on the Claude API

**In one line:** Latency is calls times first-token wait, plus output tokens divided by writing speed, plus everything outside the model; most levers move one term, so decide which wait your users feel before you pull any.

## What it says

- **Evidence.** The vendor ran one invented insurance agent on 154 tasks, with simulated tools that answer instantly, under 33 configurations of Claude Opus 5.5, Sonnet 5.5 and Haiku 5.5.
- **Prompt length is a small term.** An uncached one-token reply took about half a second at 17,000 prompt tokens and about one second at 200,000, on all three models.
- **Caching saves money first.** At 17,000 tokens it cut cost per task by 85% and left the waits unchanged. At about 146,000 tokens the second turn fell from 1.7 to 0.5 s. Warming the cache beforehand took a first turn from 1.0 to 0.8 s.
- **Upload is a hidden term.** With 16 scanned pages, keeping the conversation on the server (message threads) shrank each request from 22.3 MB to 0.3 KB and halved the first-token wait, from 1.27 to 0.63 s.
- **Fewer round trips.** Fetching the always-needed first lookup in code cut the median task time by 13%, and larger result pages by 10%. Handing three lookups to parallel Haiku subagents took 5.7 s, against 9.5 s when Opus did them in turn. Summarising history in the background kept the longest wait at 4.9 s instead of 21.4 s.
- **Less output.** Asking for two lines cut one decision from 46.4 to 4.9 s, with less thinking as well.
- **Fast mode** cut median and p90 task time by 53% to 59% for about twice the cost. It speeds writing, hardly the first token.
- **A faster model gains less than its speed suggests.** Haiku 5.5 wrote 581 tokens a second against 153 for Opus 5.5, but at medium effort it needed 2,492 output tokens a task against 856. Its median task took 4.0 s against 6.2 and its p90 12.2 s against 11.8, with 96.0% correct against 98.4%. Turning its thinking off cost 24 points of accuracy.
- **Two products, two loops.** The phone agent chose Opus 5.5 at low effort in fast mode: p90 of 0.65 s to the first visible token, 98.8% correct. The chat agent added prefetching and larger pages for a 2.3 s median task. Prefetching delays the first token, because the first call then has to think.

## What to do with it

- Name the metric first: first word for speech, first usable action for a body, last token for a finished result.
- Repair the loop before changing the model: prefetch, enlarge pages, run independent lookups together.
- When silence is the problem, keep thinking out of the first call.
- Append changing state and the clock to the newest message, so the cached prefix survives.
- Cap calls, tokens and seconds in code, and warn the model before its last call so it still answers.
- Choose a smaller model by seconds per task on your own evaluation, not by tokens per second.

## Terms

- **TTFT** — time to first token.
- **TTLT** — time to last token, the whole reply.
- **OTPS** — output tokens per second between the two.
- **Stop and signal** — a limit enforced from outside the model, against a counter shown to it so that it can plan.

## Caveats

- A vendor measuring its own models on a synthetic workload. Network, queues and slow tools are left out, and those often dominate a live product.
- Many demonstrations are medians of a few runs, and only the 5.5 models were tested. The authors trust the direction of an effect more than its size.
- No author is named. The date is the one the text gives for its prices.
