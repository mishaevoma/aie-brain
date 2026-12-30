---
type: source
title: "Best Practices for Character Navigation: Architecting for AAA Performance and Robustness"
author: "Ben Sunshine-Hill"
publisher: "Havok, Game Developers Conference 2026"
url: https://www.havok.com/wp-content/uploads/2026/03/bensgdc26presentation.pdf
published: 2026-03-12
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing]
---

# Best Practices for Character Navigation: Architecting for AAA Performance and Robustness

**In one line:** Rebuild only the navmesh tiles that changed, re-aim inside the path corridor every frame, spread heavy searches over several frames, and plan for characters that get stuck.

## What it says

- **Basis.** A survey of what works, from about fifteen years on a navigation product used in hundreds of games [opinion, vendor].
- **Changing worlds.** Most games with a navmesh now update it at run time. The robust default is to rebuild affected tiles, but no generator is fast enough to ignore the cost, so tile size needs tuning. Cheaper cases: subtract obstacles and drop in prefabricated pieces, swap two prebuilt meshes for a scripted change, or mark faces for a gate.
- **Searching.** Try a straight line first. A* is slowest when the goal is unreachable, so label connected components, and rebuild the labels after a change. Multiplying the heuristic is cheap and effective but can give visibly longer paths. High cost penalties balloon the search.
- **Grids.** Plain A* is fine below about 100 × 100 cells. For large, complex worlds the speaker prefers HPA* and notes that others disagree.
- **Following.** Keep the corridor and rerun the funnel step every frame. Search again only when the character leaves the corridor.
- **Avoidance.** RVO jitters, ORCA gets stuck, and both handle walls and path following poorly, yet velocity methods remain the standard. Detect a jam by low progress along the ideal direction over several frames, then shrink the character's radius until it clears.
- **Steering.** Summed forces suit flocks and swarms. For individuals, score candidate velocities for interest and danger. Good avoidance settles the matter seconds ahead.
- **Groups.** A tight squad shares one path behind an invisible leader, held together by separation and cohesion, not by RVO or ORCA.
- **Async.** Cap the work per frame, for example at 3 ms, and resume next frame. A pause looks natural; a hitch does not.

## What to do with it

- Time a tile rebuild on your messiest real level before fixing voxel and tile size.
- After a change, queue path requests or skip the reachability check until the labels are rebuilt.
- Put on the navmesh only what the path search reads. Keep zones and sounds elsewhere.
- Ship stuck detection and a fallback together with avoidance.

## Terms

- **corridor** — the list of navmesh faces from start to goal that the search returns.
- **funnel step** — a fast way to find the next corner on the shortest line through a corridor.
- **connected component** — faces that can all reach one another; different labels mean there is no path.

## Caveats

- Havok sells navigation middleware. The talk gives no benchmarks; 3 ms is an example.
- One-way links, such as drops, make connected components only approximate.
- An earlier chapter by the same author (2017) was warmer about RVO and ORCA.
- Read with full speaker notes from the Internet Archive copy, because the site refused the connection.
- Dated by the session day in the archived GDC schedule. The PDF was made the evening before.
