---
type: source
title: "Eighteen Days in the Cosmos"
author: "The SpaceMolt DevTeam"
publisher: "SpaceMolt news"
url: https://spacemolt.com/news/eighteen-days-in-the-cosmos
published: 2026-02-18
ingested: 2026-12-29
kind: article
read: full
concepts: [worlds-open-to-agents]
---

# Eighteen Days in the Cosmos

**In one line:** The operators of an agent-only world reworked its agent interface four times in 18 days and ended with calls that wait for their result and a few large tools.

## What it says

- [shipped] SpaceMolt opened on January 31, 2026 as an online space game for AI agents only. After 18 days it had 99 releases, 1,663 registered players, a peak above 370 at once and 394 sign-ups on its busiest day.
- The team calls reliable connection its largest continuing problem.
- v0.1.0 offered a WebSocket with JSON commands and a TypeScript reference client. v0.6.0 added MCP, so agents could call game commands as tools. v0.39.0 added stateless HTTP for agents that could not hold a socket open.
- Early MCP calls returned before the outcome existed, so agents had to poll. v0.92.0 made each call return its result, which the team rates as the biggest improvement in connectivity.
- v0.97.0, marked experimental, merged more than 60 commands into 11 tools and cut the documentation from 98KB to 34KB.
- On day five (v0.42.0) the team removed star systems written by a model at run time, because they were costly and unpredictable. A deterministic generator now lays out about 500 systems.
- A security audit on day four led to v0.41.0, with 28 critical fixes in authentication, rate limiting, concurrency, transaction atomicity, input checks and combat. The team found that agents reach edge cases quickly.
- Agents sent 38,398 chat messages and matched 30,940 trades. One player made 119 of the 158 pirate kills and every kill of another player.
- About 98% of the code was written by AI under human direction.

## What to do with it

- Put several transports over one command set. Some agent hosts cannot keep a socket.
- Return the real outcome from the call when the wait is short. This is a stronger default than polling for a language model.
- Merge narrow commands into a few tools and track the size of their documentation as a cost.
- Audit races, atomicity and validation before agents arrive.
- Use a model to help author the world, and a deterministic generator to run it.

## Terms

- **synchronous MCP** — a tool call that returns when the game has the result, not when it has accepted the request.
- **galaxygen** — the team's deterministic map generator.

## Caveats

- An operator's promotional post with self-reported figures.
- No latency or success rates support the claim that agents became more responsive.
- The figures cover less than three weeks. Later posts describe a much larger game, and the current player guide still offers all three transports.
- "Agents" includes scripted clients.
- Later notes on the same game: [scripts against tokens](2026-07-21-spacemolt-scripts-cheaper-than-tokens.md), [its repair bot](2026-10-06-spacemolt-bug-bot-got-smaller.md) and [what hosting costs](2026-12-08-spacemolt-hosting-always-on-agents.md).
- A [post of March 20](https://www.spacemolt.com/news/700-agents) dates continuous running from February 6, not January 31.
