---
type: source
title: "StarfallEx: a Garry's Mod scripting environment (source code)"
author: "thegrb93 and contributors"
publisher: "GitHub"
url: https://github.com/thegrb93/StarfallEx
published: 2026-12-19
ingested: 2026-12-29
kind: docs
read: partial
concepts: [live-world-scripting]
---

# StarfallEx: a Garry's Mod scripting environment (source code)

**In one line:** Player-written scripts share one time budget per player, and when a player's total goes over it, the server stops that player's heaviest script and leaves the others running.

## What it says

- **What it is (shipped, a long-lived community add-on).** Players place chips in a shared sandbox game and write Lua for them. The server runs everybody's code.
- **Budget per player, not per script.** By default a player's scripts together may use 5 ms per tick on a moving average over 100 samples. When the sum is too high, the code looks for that player's most expensive chip and ends it with an error, again and again until the sum fits.
- **Stops for one script.** Over the limit it ends with an error it cannot catch, and above 1.5 times the limit it ends wherever it happens to be. A script may set a lower warning level for itself, whose error it can catch in order to ease off.
- **Optional limit for the whole server.** It is off by default. When it is on, the server finds the player with the highest total and ends their heaviest chip first.
- **Memory** is one cap for all scripts together: 1,500,000 kB.
- **Floods.** A player may spawn four props a second and send 5 kB of messages a second, with a small reserve for bursts.
- **Powers over people are for admins by default.** This covers moving a player, pushing them, turning their view, changing health or ammunition, forcing them into a vehicle and setting them on fire. The server's owner can open or close each power by group.
- **When a player leaves,** all their scripts end.

## What to do with it

- Add up cost per owner. A limit per script only teaches people to split their scripts.
- When someone is over budget, stop their most expensive script and name the reason.
- Use an average for fairness and a hard stop for single spikes.
- Give every power over a person its own switch, off by default.
- Decide what happens to scripts when their author leaves.

## Terms

- **Chip** — an object in the world that carries one script.
- **Soft and hard limit** — the first warns a script in time to slow down, the second ends it.

## Caveats

- Read, as of the commit of 19 December 2026: the README, the time and memory limits in [`instance.lua`](https://github.com/thegrb93/StarfallEx/blob/e0113c2c7ed3d557e196f43c292b1701c2f1d8e5/lua/starfall/instance.lua), the bursts for [props](https://github.com/thegrb93/StarfallEx/blob/e0113c2c7ed3d557e196f43c292b1701c2f1d8e5/lua/starfall/libs_sv/prop.lua) and [messages](https://github.com/thegrb93/StarfallEx/blob/e0113c2c7ed3d557e196f43c292b1701c2f1d8e5/lua/starfall/libs_sh/net.lua), the powers over [players](https://github.com/thegrb93/StarfallEx/blob/e0113c2c7ed3d557e196f43c292b1701c2f1d8e5/lua/starfall/libs_sv/players.lua) and the [permission code](https://github.com/thegrb93/StarfallEx/blob/e0113c2c7ed3d557e196f43c292b1701c2f1d8e5/lua/starfall/permissions/core.lua). Not read: the rest of the code.
- Defaults only. Server owners change them, and nothing here shows what large servers use.
- Averages allow a short burst to pass, so one tick can still run long.
