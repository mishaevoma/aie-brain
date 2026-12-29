---
type: source
title: "Mindcraft v0.2.0 | Beat The Game"
author: "MaxRobinsonTheGreat and Mindcraft contributors"
publisher: "GitHub, mindcraft-bots/mindcraft"
url: https://github.com/mindcraft-bots/mindcraft/releases/tag/v0.2.0
published: 2026-12-14
ingested: 2026-12-29
kind: docs
read: partial
concepts: [live-world-scripting, sandboxing-and-permissions]
---

# Mindcraft v0.2.0 | Beat The Game

**In one line:** an open-source project that lets a model write JavaScript for a live Minecraft bot had a sandbox that was silently switched off for 17 months, and that handed the generated code the real bot object anyway.

## What it says

- [shipped] Mindcraft bots mostly use ready-made commands. An optional command lets the model write new code, run it and correct it.
- The release notes warn of critical holes in the earlier code sandbox.
- The commit history shows two separate failures. First, generated code ran in an SES compartment from October 2024, but a refactor in June 2025 wrapped the step that freezes the built-ins in a function of the same name. It called itself and did nothing until the fix of 20 November 2026.
- Second, the code received the real bot, including its network client. A first wrapper was not enough: code could plant its own function on the bot, a plugin or a shared prototype, and the host would call it with the real object.
- The fix is a two-way membrane. Everything passed in either direction is wrapped, class prototypes are read-only, and twelve bot properties are blocked, such as the raw client and the session.
- Tests now replay the known escapes, and another searches the object graph of a connected bot for a path to the real client.
- Before a run, the code is linted and checked for unknown functions, and stop checks are inserted. Errors go back to the model, for at most five attempts.
- An action that ignores a stop request for 10 seconds ends the process.
- Code writing is off by default. The README says not to use it on public servers and recommends Docker, without promising safety.

## What to do with it

- Test that the sandbox is on. At start-up, run a known escape and refuse to continue if it works.
- Give generated code a wrapper, never the live object, and wrap what it hands back.
- Prefer a list of allowed functions. The block list here was chosen for freedom and needs constant testing.
- Check that the functions a script calls exist before running it.
- Keep the kill switch outside the process that runs the code.

## Terms

- **SES compartment** — a JavaScript context that gets only what the host passes in.
- **lockdown** — the step that freezes the shared built-ins, without which compartments isolate little.
- **membrane** — wrappers that stop bare objects from crossing between two sides.

## Caveats

- The research built on this framework is in [MineCollab](2025-04-24-white-minecollab.md).
- Read: release notes, README, the sandbox, membrane, coder and action-manager files, and the related commits. Not read: the rest of the code.
- The release notes do not explain the holes. The account above comes from the diffs and the [membrane commit](https://github.com/mindcraft-bots/mindcraft/commit/af356c66d980be66beff28c25120ff32299fbdfa). No real attack is reported.
- There is no time limit by default. By our reading, a loop that never waits would also block the timer meant to stop it.
- The sandbox protects the host computer. It sets no rules on what a bot may do to other players.
