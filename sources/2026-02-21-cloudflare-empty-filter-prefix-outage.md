---
type: source
title: "Cloudflare outage on February 20, 2026"
author: "David Tuber, Dzevad Trumic"
publisher: "Cloudflare blog"
url: https://blog.cloudflare.com/cloudflare-outage-february-20-2026/
published: 2026-02-21
ingested: 2026-12-29
kind: article
read: full
concepts: [live-parameters, tool-design]
---

# Cloudflare outage on February 20, 2026

**In one line:** an automated clean-up job sent a filter with no value, the server read that as "everything", and the job deleted live customer configuration until a person stopped it.

## What it says

- [postmortem] The job was meant to find customer address ranges marked for deletion and remove them. It replaced a manual process and was itself part of a programme to make changes safer.
- The request named the flag `pending_delete` but gave it no value. The server only applied the filter when the value was non-empty, so it returned every range, and the job took the whole answer as its delete list.
- About 1,100 ranges were withdrawn between 17:56 and 18:46 UTC, 25% of the customer-owned ranges Cloudflare announces. The incident lasted 6 hours and 7 minutes, most of it spent restoring.
- The code was merged on 5 February and released on 20 February. Damage began ten minutes after release. An engineer stopped the job 50 minutes later.
- The job worked through its list step by step, so it was halted before it reached every customer.
- Tests covered the path a customer takes. They did not cover a background job changing customer data with no explicit input, and the mock data in staging did not expose the fault.
- Recovery depended on how much was gone. Customers who had lost only the announcement could switch it back on themselves. About 300 ranges had also lost their service settings, which had to be pushed to every edge machine again, finishing at 23:03.
- Planned fixes: a stricter API schema; configured state kept apart from running state; snapshots released gradually under health checks; and a breaker that halts changes that are too fast or too broad.

## What to do with it

- Make an empty, missing or malformed filter an error in every tool an agent can call. Never let it mean "all".
- Return the number of objects a bulk action will touch, and refuse above a small limit unless a person confirms.
- Put a rate and breadth breaker outside the agent, in the service that applies changes.
- Mark for deletion first and delete later, so undo means flipping a flag.
- Keep a snapshot of what was last applied, separate from what is wanted.
- Test each tool as the agent will call it: unattended, with odd arguments, on data shaped like production.

## Terms

- **health-mediated deployment** — a rollout that continues only while health signals stay good.

## Caveats

- The company's own account, dated the day after. The fixes are plans; a [later post](2026-05-01-cloudflare-fail-small.md) (1 May 2026) declares the wider programme complete.
- The job was ordinary code, not a language model. I think the lesson carries over, because both act at machine speed through loosely typed calls.
- Counting objects before a bulk action, and delayed deletion, are my additions.
