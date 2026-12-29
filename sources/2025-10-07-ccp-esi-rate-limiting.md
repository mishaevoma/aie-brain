---
type: source
title: "Hold your horses: introducing rate limiting to ESI"
author: The ESI Development Team
publisher: EVE Online developer blog (CCP Games)
url: https://developers.eveonline.com/blog/hold-your-horses-introducing-rate-limiting-to-esi
published: 2025-10-07
ingested: 2026-12-29
kind: article
read: full
concepts: [production-operations, worlds-open-to-agents]
---

# Hold your horses: introducing rate limiting to ESI

**In one line:** An online game measured how much its outside programs really ask for, set the limit just above what 99% of them use, and charged extra for requests that fail.

## What it says

- **Why now.** ESI is the interface through which player-made tools read EVE Online. Some called a status route ten times a second although its answer is cached for 30 seconds. On another route, traffic rose to 100 times normal at every full hour.
- **How it counts.** Each request costs tokens by outcome: 2 for a success, 1 for a redirect or an unchanged answer, 5 for a client error, 0 for a server error. Tokens come back after 15 minutes.
- **Who shares a budget.** Each combination of route group, application and character has its own. One noisy program cannot use up another's.
- **How the limit was chosen.** For one group of routes, 90% of applications used under 200 tokens in 15 minutes, 99% under 1,000 and 99.9% under 1,800. Limits go between the last two figures, so about 0.1% of applications notice.
- **How it is announced.** Remaining budget travels in the response headers and in the machine-readable description of the interface. An exceeded limit returns code 429 with the number of seconds to wait.
- **Rollout** went one route group at a time over about two months. [shipped]

## What to do with it

- Meter first, then set limits from the measured spread of use.
- Charge more for a client's errors than for successes, and nothing for your own server's. A client that retries a bad request in a loop then stops itself.
- Put the remaining budget in every answer, where a program or an agent can plan with it.
- Give each actor its own budget, and introduce limits route by route.

## Terms

- **Floating window** — a limit in which each spent token returns a fixed time after it was used.

## Caveats

- A read interface for tools, not a channel for playing the game.
- The post announces the plan. It reports no results.
