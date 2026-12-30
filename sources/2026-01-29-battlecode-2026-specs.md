---
type: source
title: "Battlecode 2026 Specs"
author: "Battlecode organisers"
publisher: "Battlecode (releases.battlecode.org)"
url: https://releases.battlecode.org/specs/battlecode26/1.2.6/specs.pdf
published: 2026-01-29
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-world-scripting]
---

# Battlecode 2026 Specs

**In one line:** give every bot a fixed number of instructions per turn, and when it runs out, pause it and continue from the same point next turn instead of killing it.

## What it says

- [shipped] A programming contest in which each robot runs its own copy of a team's code. A match is 3 games of up to 2,000 rounds.
- The budget is counted in Java bytecodes: 17,500 per turn for ordinary units and 20,000 for leader units.
- Counting instructions was chosen over measuring time, because time makes results vary. The same match between the same bots replays exactly, which helps debugging.
- Overrunning freezes the code in place, and it resumes on the next turn. The danger is a stale check: a tile seen as empty before the pause may be taken after it. The advice is to end a turn deliberately with `Clock.yield()`.
- Prices close loopholes. Creating an array costs its length, each thrown exception costs 500, and common library classes are counted like the player's own code.
- A second limit covers what instruction counts miss. Total run time per team is capped, and exceeding it forfeits. Memory is limited to 8 Mb per robot.
- The language is trimmed by lists of allowed and banned classes. Thread waiting and loading classes by name are banned.
- Robots cannot share variables. They talk through 64 shared numbers from 0 to 1023 that only leaders may write, and one short message per turn.
- Python bots are supported with their count multiplied by 3, which the authors call imperfect.
- Power over another body is bounded. A carried unit can still sense and signal, is dropped after 10 rounds, and cannot be grabbed again by the same carrier until two turns after it lands.

## What to do with it

- Meter agent-written scripts in instructions if you need fair turns or replays. Keep a wall-clock limit behind it.
- Decide what an overrun means. Pausing is kinder than killing, but scripts must check the world again after every resume.
- Show scripts their remaining budget, and give them a way to end a turn cleanly.
- Charge for memory and errors, not only for steps.
- Limit how long one character may control another, and add a cooldown before the same one may do it again.

## Terms

- **bytecode limit** — the number of compiled instructions a robot may run per turn.
- **`Clock.yield()`** — ends the turn at a point the author chooses.

## Caveats

- A turn-based contest, not a live world. Nobody waits on a frame while bots think.
- The specification is dated by the file's Last-Modified header. Version 1.0.3 of early January has the same budgets.
- The per-team time cap is not given. Method prices are in separate files that were not read.
- The document states rules. It gives no data on how often bots hit them.
