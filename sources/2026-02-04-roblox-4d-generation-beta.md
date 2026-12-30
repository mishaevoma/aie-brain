---
type: source
title: "[Beta] 4D Generation: Unlock New Types of Gameplay"
author: "Roblox"
publisher: "Roblox Developer Forum"
url: https://devforum.roblox.com/t/beta-4d-generation-unlock-new-types-of-gameplay/4331818
published: 2026-02-04
ingested: 2026-12-29
kind: article
read: full
concepts: [live-world-scripting]
---

# [Beta] 4D Generation: Unlock New Types of Gameplay

**In one line:** Roblox lets players of any game make working objects from a prompt while they play, and keeps this manageable by letting the model fill in a schema whose behaviour the developer wrote.

## What it says

- **What it is (shipped as a public beta).** One call turns a player's prompt into a textured object, split into parts and wired to scripts. Everybody on the server sees it and can use it.
- **Two schemas at the start.** A car with a body and four wheels, and any object in one piece. Freely defined schemas are announced for later in 2026.
- **Who writes behaviour.** The schema says how the object breaks into parts. The game's developer supplies the driving or fighting mechanics. A companion text call returns structured JSON, for example plausible settings for the prompt.
- **Time.** Usually 20 to 40 seconds.
- **Limits.** Ten requests a minute for one game at first, growing with the number of players. The size and the number of triangles can be capped.
- **Content rules.** Prompts and results are filtered, protected brands are blocked, and weapons appear only in games rated for them. A game with unlimited conversation with a model gets the platform's most restrictive label.
- **Nothing lasts yet.** Objects disappear with the game server. Saving them is planned.

## What to do with it

- Let a model fill in a form that code already understands: which parts, which sizes, which settings. Keep the verbs in code that people wrote.
- Cap requests per world as well as per person, and cap the geometry of each result.
- Design something for the 20 to 40 seconds of waiting.
- Let generated things expire by default, and make keeping one a separate decision.

## Terms

- **4D generation** — Roblox's name for making 3D objects that also behave.
- **Schema** — here the list of parts that a generated object must have.

## Caveats

- A vendor's announcement. It gives no error rate, cost or share of refused prompts.
- Later posts may have changed limits and schemas. This note describes the state of February 2026.
- The advice on expiry is this note's reading of a gap the vendor plans to close.
