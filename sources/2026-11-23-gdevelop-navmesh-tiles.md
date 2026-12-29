---
type: source
title: "Build navigation meshes in tiles, so that moving obstacles no longer freeze games"
author: "4ian"
publisher: "GDevelop, GitHub"
url: https://github.com/4ian/GDevelop/pull/9335
published: 2026-11-23
ingested: 2026-12-29
kind: docs
read: full
concepts: [bot-movement-and-sensing]
---

# Build navigation meshes in tiles, so that moving obstacles no longer freeze games

**In one line:** A browser game engine stopped rebuilding its whole navigation mesh whenever something moved, and the slowest frame fell from nearly half a second to about four milliseconds.

## What it says

- **Before** [shipped]. Any moving obstacle triggered a rebuild of the whole mesh in a single frame, at most once per second. Pushing a box froze a game for 200 to 500 ms every second, and the first build took 0.5 to 2.5 s.
- **Change.** The mesh is cut into tiles, and a moved obstacle only refreshes the tiles next to it. The cap is one tile per frame and 40 per second.
- **Noise is ignored.** Movements under half a cell do not count, since physics bodies jitter while they settle.
- **First build in pieces.** It is spread over several frames and starts near characters. A move order builds the tiles it needs at once.
- **Characters keep their paths** when tiles change under them.
- **Benchmark** on a 4096 × 4096 terrain with 5-pixel cells. First frame of the first build: 1,400 ms before, 41 ms after. Ten moving boxes: 371 ms of work per second before, 25 ms after. Slowest frame with those boxes: 480 to 490 ms before, 3.6 to 4.0 ms after.
- **A benchmark hid the fault at first.** The old mesh did nothing on most frames and froze once per second, so its median frame looked fine.
- **What still rebuilds everything:** a larger biggest character, an obstacle that leaves the ground, or obstacles far outside the original area.
- **Test for correctness.** After 100 random changes, every tile must equal the same tile built from scratch.
- **Ready-made alternative rejected.** Recast's own tile cache ignores fine terrain height, which put characters up to 32 pixels too high or low, against 14 here.

## What to do with it

- Rebuild by tile, with a cap per frame and per second.
- Set a minimum movement before a change counts.
- Report the slowest frame. An average or a median hides a freeze.
- Compare the incrementally updated structure with a fresh build in an automated test.

## Terms

- **navigation mesh** — the walkable surface as polygons, on which characters search their paths.
- **tile** — a square piece of that mesh which can be rebuilt alone.

## Caveats

- The developers' own numbers, on a continuous-integration machine without a graphics card. A second automated run in the same thread gives 1,039.7 ms before and 28.6 ms after for the first build.
- Total work at scene start hardly changed (between 45% less and 25% more). It is spread out, not removed.
- In very large levels the first build still takes several seconds.
- Dated by the day the change was merged. It was written with a coding agent, as its commits say.
