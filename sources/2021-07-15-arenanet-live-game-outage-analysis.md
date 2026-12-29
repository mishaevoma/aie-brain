---
type: source
title: "Inside ArenaNet: Live Game Outage Analysis"
author: "Robert Neckorcuk"
publisher: "ArenaNet; Guild Wars 2 news"
url: https://www.guildwars2.com/en/news/inside-arenanet-live-game-outage-analysis/
published: 2021-07-15
ingested: 2026-12-29
kind: article
read: full
concepts: [live-parameters]
---

# Inside ArenaNet: Live Game Outage Analysis

**In one line:** an online game lost a weekend of progress when its database switched to a stale copy, and got it back only because a backup and the log of later writes both existed, at the price of 20 hours offline.

## What it says

- [postmortem] In May 2020 ArenaNet moved the European Guild Wars 2 databases to newer cloud machines, after smooth rehearsals in development and staging.
- On the live game the queue of writes from the primary to its mirror drained slowly and then grew over the weekend. The team had seen the slow copying on Friday and judged that it could wait.
- At 2:41 a.m. on Monday 11 May the queue crossed a limit that triggers an automatic switch. The mirror took over without the queued writes, and players' progress since Friday evening vanished.
- The operations team was called at 5:40 a.m., as player reports increased. The game was shut down by about 9:00 a.m. Finding out who had to approve a shutdown, the first since August 2016, took time.
- Recovery loaded the latest backup and then replayed the logged writes up to 2:41 a.m. The two servers finished at 1:37 and 4:30 the next morning. Backups were routine; restoring one was rare.
- Before reopening, the studio started the live game for staff and some partners only, checked it, and let players in at 5:37 a.m., after just over 20 hours.
- The cause was an outdated storage driver. Writes ran at 700 kilobits per second and reached 100,000 after the update. The test systems never carried enough load to show it.
- Follow-up: alerts on database queues and not only on processor and disk, a record of driver versions, and one common package for new servers.

## What to do with it

- Keep both a snapshot and an ordered log of later changes. Neither is enough alone.
- Practise a full restore and time it: that is your real cost of undo.
- Alert on the age of the newest replicated write, and stop automatic failover to a copy that is far behind.
- Decide beforehand who may take the world offline.
- Build a mode in which the live world runs for staff only, and use it after every restore.
- Freeze all agent changes during an incident.

## Terms

- **mirror** — a second database that receives every write and takes over when the first fails.
- **replay** — applying logged writes to a backup to reach a chosen moment.

## Caveats

- An infrastructure fault, not a bad rule change. A bad patch is harder to undo this way, because its damage is also in the log.
- The post does not say what became of play between 2:41 a.m. and the shutdown. It was probably lost (my inference).
- Written by the studio, and dated by the page. The advice on failover, approval and agents is mine.
