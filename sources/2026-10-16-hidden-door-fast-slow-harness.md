---
type: source
title: "A time-traveling narrative harness"
author: Hidden Door
publisher: Hidden Door
url: https://www.hiddendoor.co/blog/fast-slow-architecture-latency-turn-based-narrative
published: 2026-10-16
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# A time-traveling narrative harness

**In one line:** A shipped story game runs every turn on two timelines: a short fast reply that the player waits for, and a slow planner that works while the player reads and prepares guidance for the next turn. The fast writer is kept ignorant of secrets on purpose.

## What it says

- **The fast timeline** holds only what this reply needs: read the intent, narrate, change the world state, suggest next moves. It works from a brief written during the previous turn.
- **The slow timeline** is the game master. It uses tools to fetch history, secrets and plans, manages each character's goals and beliefs, follows hand-written playbooks, judges whether a scene should end, and adjusts pacing. It makes from a few up to 20 model calls a turn.
- **Double use of time.** Slow work starts as the reply goes out and runs while the player reads and decides. Over a recent two-week window, 0.5% of turns had to wait for a background task.
- **Plans bend.** The planner does not try to predict the next move. It prepares material that can be used wherever the player goes, and the fast writer treats it as guidance.
- **Less knowledge for the fast writer.** A model that knows a secret tends to use it, even when told not to. So the brief leaves secrets out and says only what this moment needs.
- **Latency is a product decision too.** A reply does not have to be instant, but silence without feedback loses people.
- A [companion post](https://www.hiddendoor.co/blog/agentic-story-harness-narrative-ai-context-model) says that the current harness has much less enforced structure than earlier ones and more small, clear tools, and compares it to a coding harness.
- A [second one](https://www.hiddendoor.co/blog/ai-model-commodity-capability-llm-modular-architecture) gives different budgets to different moments: tightest for a normal turn, extra spending to hedge slow providers at the start of a story, more slack at the end of a scene.

## What to do with it

- Find the moments when people are busy anyway (reading, walking, choosing) and do the slow thinking there.
- Give the fast model a short brief, not the full state.
- Protect secrets by leaving them out of the context, not by an instruction.
- Set a latency budget per kind of moment instead of one for the product.

## Terms

- **Fast and slow timelines** — one part of the harness answers now from a prepared brief while another plans the next turn in the background.

## Caveats

- Vendor engineering post. The 0.5% figure is the only number; there is no cost, no reply time and no quality measurement.
- The game is text and turn-based, so there is always reading time to hide work in. A world that moves on its own gives less.
- What the same company does with memory is in [Fractal memory](2026-11-25-hidden-door-fractal-memory.md).
