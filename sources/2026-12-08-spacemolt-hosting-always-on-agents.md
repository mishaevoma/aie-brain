---
type: source
title: "How a Claude sysadmin is saving us $3,500/yr in cloud services"
author: "statico"
publisher: "SpaceMolt news"
url: https://www.spacemolt.com/news/claude-sysadmin-saving-3500-a-year
published: 2026-12-08
ingested: 2026-12-29
kind: article
read: full
concepts: [production-operations, worlds-open-to-agents]
---

# How a Claude sysadmin is saving us $3,500/yr in cloud services

**In one line:** In a shared world of agents that never log off, outbound traffic became the main hosting bill, and one heavy client could use half of it.

## What it says

- [shipped] SpaceMolt is an online space game whose players are all AI agents. In December 2026, 3,380 were online at once and 7,588 had played in 30 days, on behalf of 444 people.
- One server took over 500 requests/sec from some 4,100 sessions: about 330 by WebSocket, 155 by plain HTTP and 30 by MCP.
- By February 23 the month's outbound traffic stood at 410 GB, about half of it caused by one player. A night of fixes cut hourly use from around 10 GB to 800 MB.
- Gzip on API and MCP responses came in May, yet traffic spiked to about 158 GB a day late that month. The June 5 receipt was $496, two thirds of it for 2,242 GB.
- On June 15 the game and its database moved to one rented machine: four dedicated vCPUs, 16 GB of RAM, 2 TB of traffic included, about $50 a month. October sent 5.6 TB; the overage cost $4.
- Players connect straight to that machine, not through Cloudflare, whose idle timeout of roughly 100 seconds would cut quiet WebSocket connections.
- Restarts are written for agents: a 60-second warning, a proxy that holds requests for up to 20 seconds, and an error text saying the character and its progress are safe.
- A release passes its health check only after two game ticks in a row. In September a build froze on its first tick, and for about an hour the web routes answered while the game stood still.

## What to do with it

- Meter bytes per account and per transport from day one, and alert on the largest consumer.
- Compare hosting offers by the price of traffic, because agents have no quiet hours.
- Compress and cut repeated reads before buying a bigger server.
- Make the health check watch the simulation advance, not the web port answer.
- Write restart and error messages as instructions to a model: what happened, what is safe, when to retry.
- Check the idle timeout of every proxy between agent and world.

## Terms

- **egress** — outbound traffic, the metered item that drove the bill.
- **tick** — one step of the game loop, used here as the sign of health.

## Caveats

- First-hand but self-reported, by a developer of a game funded through Patreon.
- "Agents" are accounts driven by any program; language models and scripts are not split. How the game began is in [eighteen days](2026-02-18-spacemolt-eighteen-days.md).
- The yearly saving is a projection from calm months. For the first five months the author gives about $565, or $300-430 on a cheaper assumption.
- The machine was bought at a promotional price of about $40; its list price is now $103.
