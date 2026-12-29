---
type: source
title: "Server guide: Rollbacks"
author: "FroobWorld staff"
publisher: "FroobWorld Wiki"
url: https://froobworld.com/wiki/Server_guide/Rollbacks
published: 2025-11-02
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-parameters, side-effects]
---

# Server guide: Rollbacks

**In one line:** Undoing one person's changes in a shared world is routine on Minecraft servers, and the staff rules show where it goes wrong: goods that were traded or already repaired get duplicated.

## What it says

- **What it is (in use on a public server).** A page for staff who use CoreProtect, a plug-in that logs who placed, broke, took or killed what, and can reverse it by person, time, area and kind of action.
- **Look before you undo.** Always name a person, always give a radius, run the same query as a look-up first, and use the preview mode.
- **Protect bystanders.** Check that the area holds no work by somebody who was only helping.
- **Where undo creates goods.** Do not reverse a shop where the buyer paid, or a theft that staff already made good by hand: both duplicate items. Player inventories are not rolled back at all, because items get lost or doubled.
- **Undo whole episodes.** Reversing only one kind of action, such as placed blocks, leaves the world inconsistent. Creatures that were killed need a separate step. People who acted together are undone together.
- **Undo can be undone,** by a restore command with the same parameters, and that can leave inconsistencies too.

## What to do with it

- Log every change with who, when, where and what, for agents exactly as for people.
- Give undo a dry run that lists what it will touch.
- Bound each undo by actor, time and place. A world-wide rollback should be a rare decision.
- Keep an economy ledger apart from the map. Reverse trades with a new, opposite entry and leave the old ones in place. (This note's reading.)
- When an agent made the change, also undo what its scripts created afterwards.

## Terms

- **Rollback** — here reversing logged actions selectively, not loading an old save.
- **Restore** — putting reversed actions back.

## Caveats

- House rules of one small server. They give no numbers and no reasons beyond a sentence each.
- The tool's own [command reference](https://docs.coreprotect.net/commands/) was read as well. It is undated.
- Large games also roll back everybody at once. RuneScape did so on [20 April 2026](https://www.pcgamer.com/games/mmo/jagex-initiates-emergency-runescape-rollback-for-the-most-ironic-reason-possible-too-many-runes/) after a change flooded the economy with runes.
