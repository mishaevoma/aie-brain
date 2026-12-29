---
type: source
title: "Canarying Releases"
author: "Alec Warner, Štěpán Davidovič, Betsy Beyer, Kyle Smith, Matt Duftler"
publisher: "Google; The Site Reliability Workbook, chapter 16 (O'Reilly)"
url: https://sre.google/workbook/canarying-releases/
published: 2018-07-26
ingested: 2026-12-29
kind: article
read: full
concepts: [live-parameters]
---

# Canarying Releases

**In one line:** expose a small part of the service to a change, compare it with the rest on a few signals users would feel, and decide by rule whether to go on or roll back.

## What it says

- **Why** [shipped]. In Google's experience most incidents are triggered by pushing a binary or a configuration.
- **What is needed:** a way to deploy to a subset, a way to judge the result, and a release process that obeys the judgement.
- **Split the metrics.** In the worked example the new version fails 20% of requests on 5% of traffic. The service as a whole shows 1% errors, which is easy to miss. Broken down by version, the fault is obvious.
- **One canary at a time.** Overlapping canaries contaminate each other's signals and make the state hard to follow under stress.
- **Size and duration** follow from traffic, variety of requests, time of day and release rhythm. A handful of requests proves nothing. An off-peak canary hides load problems.
- **Few metrics.** Rank them by how well they show harm to users and keep perhaps a dozen at most. Errors and latency beat CPU use. Noisy metrics teach people to ignore the canary or switch it off.
- **Before-and-after comparison is risky,** because time itself is one of the largest causes of change. Monday differs from the weekend.
- **Go in stages.** Start small and watch the plainest signs, such as crashes and failed requests. Use subtler metrics once the population is larger.
- **Isolation is never perfect.** Canary and control share back ends, so both can get worse together. Check absolute targets as well as the difference.
- **Match the window.** A metric computed per hour gives a muddied verdict on a 30-minute canary.
- **Substitutes have limits.** Synthetic load covers code but not accumulated state, and is dangerous where actions have real effects. Copying traffic works poorly in stateful systems. Blue-green deployment makes rollback trivial but needs twice the resources.

## What to do with it

- Tag every event with the rule version it happened under before you let an agent change rules.
- Fix signals, thresholds, duration and rollback action in the change request, before the change goes live.
- Allow one live experiment by the agent per world at a time.
- In a small world, begin with crashes, errors, tick time and stuck players. Leave retention to longer tests.
- If everyone shares one world, you are forced into before-and-after comparison. Compare the same hour and weekday, and treat a small difference as unknown.

## Terms

- **canary** — the part of a service that receives a change first, for a limited time.
- **control** — the rest of the service, used for comparison.
- **SLO** — a target level for a measure users care about, such as the share of successful requests.

## Caveats

- Written for stateless request traffic at Google's scale. It avoids statistics on purpose and gives no minimum sample.
- Games add effects between players: people under the new rule affect people under the old one. The chapter mentions shared infrastructure, not shared play.
- The actions listed above are my translation of the chapter to agents and games.
- Dated by the publisher's page for the book, 26 July 2018. The web version carries only the year.
