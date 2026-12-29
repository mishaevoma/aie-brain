---
type: source
title: "Code Orange: Fail Small is complete. The result is a stronger Cloudflare network"
author: Cloudflare
publisher: Cloudflare
url: https://blog.cloudflare.com/code-orange-fail-small-complete/
published: 2026-05-01
ingested: 2026-12-29
kind: article
read: full
concepts: [live-parameters, live-world-scripting]
---

# Code Orange: Fail Small

**In one line:** After two global outages caused by changes that reached every machine within seconds, Cloudflare gives configuration the same treatment as code: small first group, health check, automatic rollback.

## What it says

- **The pattern behind both outages.** In November 2025 a generated data file, in December 2025 a flag in the global configuration system. Each spread everywhere at once and hit code that assumed its input was always valid. In the [December outage](https://blog.cloudflare.com/5-december-2025-outage/) the change that switched off an internal test tool used a kill switch that had never been tried on that kind of rule; about 28% of HTTP traffic was affected for some 25 minutes.
- **Configuration is released like software.** A new component, Snapstone, bundles a change into a package, rolls it out step by step, watches health and rolls back by itself. A team can declare anything a "unit of configuration", from a data file to a flag, and gets this by default.
- **Fail stale first.** If new data cannot be read, keep the last known good version. If there is none, decide case by case between running with less function and refusing.
- **Copies by audience.** Independent copies of a service handle different groups of customers. Changes reach the free customers first and the most critical group last and more slowly. The Workers runtime was released this way more than 50 times in seven days.
- **Ways in when the tools are down.** Backup access for 18 key services, and a drill with more than 200 people.
- **Lessons become rules.** Each approved design note produces short rules of the form "if you need X, use Y", which AI reviewers check on every merge request.

## What to do with it

- Treat a changed number, flag or generated file as a deployment. Speed of spreading is the risk.
- Keep the last version that worked in memory, and fall back to it on bad input and also on bad health.
- Give the first exposure to a small group that can tolerate a fault.
- Exercise kill switches on every kind of thing they may have to stop.
- Validate the output of any generator, human or model, before it is loaded.

## Terms

- **Fail stale** — keep running on the last known good configuration when the new one is unusable.
- **Health-mediated deployment** — a rollout that goes on, stops or reverts depending on live health signals.

## Caveats

- The company's own account, published when the programme ended. It shows no failure prevented since.
- A network with many thousands of machines. On one server the first group has to be made another way, for example one room, one copy or one player.
