---
type: source
title: "What is the Memory System?"
author: "Latitude"
publisher: "AI Dungeon help centre"
url: https://help.aidungeon.com/faq/the-memory-system
published: 2026-12-23
ingested: 2026-12-29
kind: docs
read: full
concepts: [persistent-characters]
---

# What is the Memory System?

**In one line:** A shipped story game keeps a running summary, a searchable store of small summaries and a few pinned facts, and lets the player see and change all three.

## What it says

- **Product (shipped).** AI Dungeon, a text game in which a model writes the world's replies. The page describes what players can use today.
- **Small memories.** After every six actions, the player's and the model's together, a separate model writes a compact summary without the prose. Each one is stored with its embedding. Paying members can switch to a stronger model and to memories of 4 to 12 actions.
- **Search starts late.** While the whole story still fits in the context, no memory is used. After that, stored memories are ranked against the latest action, and as many of the best as fit are added.
- **Running summary.** A second mechanism keeps one overview of the plot and compresses it again when it grows too long. Text that it covers may leave the context.
- **Pins.** A pinned memory is sent on every turn and never deleted. The game recommends 4 to 32 pins depending on the plan, caps them at 12 to 50, and warns that too many crowd out what has just happened.
- **Forgetting.** The store holds 100 to 1,000 memories in the regular plans. When it is full, the least used memory goes, so an old one survives if it is often needed.
- **Visible and editable.** Players can open the store, see which memories were used, edit the summary and pin or unpin. An edit to an early part of a long story may not reach the summary; the reason given is the cost of rebuilding it.
- **State is separate.** The studio's other game keeps health, inventory and quests in a game state. This one has none.

## What to do with it

- Combine three layers: an overview, a store that is searched, and a short list that is always shown.
- Do not search at all while the history fits.
- Show users what a character remembers and let them correct it.
- Decide in advance what is forgotten when the store is full. Least used is a simple rule that spares old but important facts.
- Limit the always-shown list, and say what it displaces.

## Terms

- **Memory Bank** — the store of small summaries that is searched by similarity.
- **Pinned memory** — one that is sent on every turn.

## Caveats

- Vendor help page. No figures on quality, cost or how players use it.
- One story, usually one player. In a shared adventure the host's plan sets the size of the store. Nothing is said about who may know what.
- Embeddings are matched against the latest action only.
- Dated by the page's own modification date.
