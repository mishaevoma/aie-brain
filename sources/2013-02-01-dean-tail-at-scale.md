---
type: source
title: "The Tail at Scale"
author: "Jeffrey Dean, Luiz André Barroso"
publisher: "Communications of the ACM"
url: https://doi.org/10.1145/2408776.2408794
published: 2013-02-01
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# The Tail at Scale

**In one line:** When one response depends on many parts, rare slow parts become the normal experience, so build a service that tolerates slowness, chiefly by asking a second replica after a short delay, instead of trying to remove every cause.

## What it says

- **Amplification.** Take servers that usually answer in 10 ms but need a second once in a hundred requests. If one user request touches 100 of them, 63% of user requests take over a second. With one slow answer in 10,000 and 2,000 servers, almost one in five still does.
- **Real numbers.** In one Google service a single leaf had a p99 of 10 ms, while waiting for every leaf had a p99 of 140 ms. Waiting for 95% of the leaves had 70 ms, so the slowest twentieth caused half of the tail.
- **Reduce the causes.** Put requests with a waiting person ahead of batch work, keep low-level queues short, split long jobs so they do not block short ones, and throttle or synchronise background work. Caching does not directly cure the tail.
- **Hedged request.** Send one request and, if it is still open after the p95 time, send a second elsewhere; keep the first answer and cancel the other. That adds about 5% load. In a benchmark reading 1,000 keys from 100 servers, hedging after 10 ms cut the p99.9 from 1,800 to 74 ms with 2% more requests.
- **Tied requests.** Queue the request on two servers that cancel each other when one starts. In a storage test this cut the median by 16% and the p99.9 by 38%, for under 1% extra disk use.
- **Longer-term moves.** Many small partitions, extra copies of popular items, and probation for slow machines, which keep receiving shadow requests so that recovery is noticed.
- **Good enough.** Search may answer with slightly incomplete results once most servers have replied. A canary request to one or two servers first protects the rest from a request that crashes them.

## What to do with it

- Budget the whole chain. Several model and tool calls in a row, or characters waiting for one another, meet the p99 often.
- Start a second identical inference call after your own p95, on a different route, and cancel the loser. Do it only for calls without side effects.
- Give every decision a deadline and a good-enough answer: the last plan, a scripted move, a short line.
- Give live turns their own priority over summaries and memory writing.
- Report p95, p99 and timeouts beside the median.

## Terms

- **Hedged request** — a delayed duplicate, sent only when the first is slow.
- **Tied requests** — duplicates that know about each other and cancel on start.
- **Tail latency** — the slowest few percent of responses.

## Caveats

- Written in 2013 about search and storage inside one company's data centres. Applying it to model calls is this brain's reading.
- Hedging works only when replicas are not slow for the same reason. A provider-wide incident slows both calls.
- A duplicated model call costs a full prompt, far more than a duplicated disk read, and can miss the prompt cache.
- The issue is dated February 2013 without a day; the first of the month is used here. The text read was the [author-hosted PDF](https://www.barroso.org/publications/TheTailAtScale.pdf).
