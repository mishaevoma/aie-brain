---
type: source
title: "Obstacle avoidance for robots of multiple sizes and forms in Horizon Zero Dawn"
author: "Carles Ros Martínez"
publisher: "Guerrilla; Game AI Pro Online Edition 2021, chapter 9"
url: http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter09_Obstacle_avoidance_for_robots_of_multiple_sizes_and_forms_in_Horizon_Zero_Dawn.pdf
published: 2021-12-16
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-movement-and-sensing]
---

# Obstacle avoidance for robots of multiple sizes and forms in Horizon Zero Dawn

**In one line:** Basic velocity obstacles, limited to five neighbours per update, shipped at about 60 µs per robot; the same method made human crowds look wrong.

## What it says

- **Problem** [shipped]. Circles keep long robots too far apart, so the game uses rectangles. Rotation is not modelled. That began as a prototype shortcut and proved good enough, with rare clipping in dense scenes.
- **Neighbours by time, not distance.** Each update considers up to five obstacles, ranked by a rough, worst-case time to collision.
- **Who yields.** An entity ignores obstacles in a 120-degree arc behind it, robots with a lower avoidance priority, and anything beyond its next path point. Large robots keep their line and small ones move aside.
- **Picking a velocity.** If the desired velocity is free, it is used. Otherwise candidates on the edges of the combined velocity obstacle are scored by how far they stray from the desired and the current direction and speed. The weights are tweaks for this game, not a formula to copy.
- **Smoothing.** Obstacle velocities are averaged over the last half second, which removes noise and gives a more natural, slightly late reaction.
- **No valid velocity.** The robot stops. If nothing opens up after a short while, it takes its desired velocity anyway.
- **Walls are ignored.** An entity that avoids into the navmesh boundary just stops. The author accepts this for an open world and advises against it where narrow areas are common.
- **Cost.** On a PlayStation 4 about 60 µs per entity where many are close together, such as a herd of 20 fleeing. That is about a third of movement CPU time, without animation logic.
- **People.** Correct avoidance still looked odd on civilians, because viewers know how people walk. Longer idle stops and a block on 360-degree loops helped. The studio was researching machine learning that imitates real people.

## What to do with it

- Begin with plain velocity obstacles, a small neighbour cap and a priority per type of bot.
- Multiply the cost per entity by your real bot count before you commit.
- Always define what happens when no velocity is valid: stop first, then push through.
- Add navmesh edges as static obstacles if your world has corridors or doorways.
- Judge human-shaped bots by eye, separately from creatures and machines.

## Terms

- **velocity obstacle (VO)** — the velocities that would end in a collision if both sides kept their course.
- **Minkowski sum** — one shape grown by another, which turns two bodies into a point and a shape.

## Caveats

- One figure from one console. There is no comparison with RVO or ORCA on the same scenes.
- The author names an unsolved conflict: path following obeys animation, avoidance obeys velocity, and the two fight.
- No code is included.
- Dated by the file's date on the server, which matches "December 2021" on the site. The PDF was made in November 2021.
