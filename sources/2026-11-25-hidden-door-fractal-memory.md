---
type: source
title: "Fractal memory: managing knowledge, canon, and secrets at story scale"
author: Hidden Door
publisher: Hidden Door
url: https://www.hiddendoor.co/blog/fractal-memory-narrative-storytelling-ai-context
published: 2026-11-25
ingested: 2026-12-29
kind: article
read: full
concepts: [persistent-characters]
---

# Fractal memory

**In one line:** Store memory at the level where it matters (turn, scene, chapter, world), record who knows each fact and since when, and most forgetting and secret-keeping follows from the structure.

## What it says

- **Nested levels.** A storyline holds chapters, a chapter holds scenes, a scene holds turns. Exact words matter within a turn, the argument matters within the scene, and "she has started to distrust him" matters within the chapter. Each level keeps its own compressed record.
- **State is not a summary.** Inventory, conditions and basic relationships are kept as structured data.
- **Forgetting by scope.** Guidance attached to a scene leaves the context when the scene ends; guidance attached to the world stays. Loose threads are checked and marked as resolved, kept or dropped. No data is deleted.
- **Similarity search is not enough.** Embeddings rank world lore, but the detail that matters most may have little in common, semantically, with the present scene. The plan for the story says what to fetch.
- **Who knows what.** The world state records which secrets exist, who knows them and when they learned them. A background process picks up new revelations.
- **Need to know.** Models are poor at acting on what each character should not know. So each task receives only what it needs: the scene planner knows about the betrayal, the turn writer gets a slow drip.

## What to do with it

- Give each memory a scope (this moment, this session, this relationship, this world) and let it expire with that scope.
- Keep facts that rules depend on in a database, not in prose.
- Tag every fact with who knows it. In a shared world this also keeps one player's confidences away from another.
- Decide what to hide in code, before the prompt is built.

## Terms

- **Fractal memory** — Hidden Door's name for keeping a different summary at each level of a nested story.

## Caveats

- Vendor post with no benchmark or cost figures. The harness around it is in [A time-traveling narrative harness](2026-10-16-hidden-door-fast-slow-harness.md).
- It covers one party of players inside an authored story. A persistent world with many simultaneous players has no single plot to rank relevance by.
- The point about privacy between players is this note's extension.
