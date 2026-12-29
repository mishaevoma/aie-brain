---
type: source
title: "Patch 12.1.0/API changes"
author: "World of Warcraft UI Engineering (JHemphill), reproduced on Warcraft Wiki"
publisher: "Warcraft Wiki, from Blizzard Entertainment posts"
url: https://warcraft.wiki.gg/wiki/Patch_12.1.0/API_changes
published: 2026-06-18
ingested: 2026-12-29
kind: docs
read: partial
concepts: [live-world-scripting]
---

# Patch 12.1.0/API changes

**In one line:** hiding values from untrusted scripts was not enough, because the mere presence of an item gives the event away, so the game took over selecting, creating and placing the items and left scripts only the styling.

## What it says

- [shipped] Since the Midnight expansion, World of Warcraft gives player-written add-ons "secret values" during combat. A script may show them but cannot compute with them. The aim is that add-ons present information and do not automate play.
- The interface team says auras (buffs and debuffs) stayed one of the weakest points, with many exploits before and after launch. Knowing that any aura is present is often enough to tell that something important happened, and filters make guessing easier.
- The earlier answer, private auras, hid them from add-ons completely, which blocked customisation and cost designers setup work.
- The new objects are Aura Containers and Aura Buttons. An add-on declares a unit, filters, sorting and appearance. The game tracks, creates, orders and places the buttons.
- Two mechanisms support this. A Forbidden Partition is a part of an object that add-on code cannot reach. Forbidden Aspects switch off abilities, such as running the add-on's own handlers, registering for events, simulating clicks or asking what has focus.
- While auras are secret, the older query functions return secrets, nothing, or an error, and the update event carries only secret data.
- The test cycle kept finding leaks. An exploit that used size-change callbacks to track how many auras a container held was fixed on 4 August 2026. Many functions about a unit's class, race or role became secret too, because combining them let scripts compare hidden units.
- Useful functions came back after they stopped being dangerous, such as the filter for important auras.

## What to do with it

- When a script may display but must not decide, let it declare what to show and let trusted code do the selection and layout.
- Treat existence, count, order, size, timing and focus as data. Each one leaks.
- Block the script's callbacks on protected objects, not only its reads.
- Check combinations of harmless queries, not only single ones.
- Test in public with script authors, and expect several rounds of fixes.

## Terms

- **secret value** — a value a script can pass on and display but not inspect.
- **Forbidden Partition** — the part of an object that is invisible to untrusted scripts.
- **Forbidden Aspect** — an ability that is switched off for untrusted scripts on one object.

## Caveats

- Read: every Blizzard post on the page, 18 June to 4 August 2026. Not read: the long tables of changed functions. The final build is dated 27 August 2026.
- The page is a community copy of official posts. The policy itself is explained in Blizzard's [November 2025 article](https://worldofwarcraft.blizzard.com/en-gb/news/24246290), written before this redesign, and in the [October note](2025-10-23-blizzard-midnight-combat-addons.md).
- The threat is a player automating their own play, not harm to other people.
- No figures are given for exploits, performance or lost add-ons.
