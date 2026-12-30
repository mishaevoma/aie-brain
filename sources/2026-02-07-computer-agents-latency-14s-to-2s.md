---
type: source
title: "How We Cut Agent Response Time from 14s to Under 2s"
author: "Computer Agents"
publisher: "Computer Agents blog"
url: https://computer-agents.com/blog/how-we-cut-agent-latency-from-14s-to-under-2s
published: 2026-02-07
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# How We Cut Agent Response Time from 14s to Under 2s

**In one line:** When a request has to start a container, a coding-agent process and an empty prompt cache, "say hi" takes 14 seconds. The cure is mostly to have all three running before the person has finished typing.

## What it says

- **The product (hosted, vendor's own account).** A request starts a container, a Claude Code process inside it and a call to Claude. The team put time stamps on each stage.
- **Largest find.** The process read 78 skill files from cloud storage that only looked like a local disk, at 50 to 200 ms each. Copying them into the container's memory saved 5 to 15 seconds of a cold start, by the team's estimate.
- **Warm early.** The container and the process start when the app opens. A throw-away "hi" then fills the prompt cache while the person types. The team measured 10 to 18 seconds for that first fill.
- **Small waits.** Fixed sleeps of 50 to 500 ms, repeated look-ups and database reads done one after another came to nearly a second.
- **Double starts.** Three parts of the page asked for a warm-up on their own, and two agent processes ran side by side. A lock and one shared start function ended that.

| | Before | After |
|---|---|---|
| Cold start | 14.1 s | 10.2 s |
| Warm session | about 3.5 s | about 1.7 s |
| Own overhead | about 700 ms | about 160 ms |

- About 77% of the remaining cold start is the first fill of the prompt cache.

## What to do with it

- Keep one session alive for each user or character. Do not start an agent process for each action.
- Begin warming when a person arrives, not when they speak.
- Time each stage from the button to the first word before you change anything.
- Check that the disk an agent reads at start is really local.
- Allow one start at a time for each session.

## Terms

- **Pre-warming** — doing the start-up work before the request that needs it.

## Caveats

- The title joins two paths. A cold request still takes about 10 seconds; the figure under two is for a warm session.
- The vendor's own measurements on one simple message, without sample sizes. The estimates in the text (5 to 15 seconds saved, 10 to 18 to fill the cache) do not fit the table, where all changes together save 3.9 seconds.
- Ten or more seconds to fill a prompt cache is not explained and may come from their set-up. Anthropic's documentation offers a request that warms the cache without writing an answer.
