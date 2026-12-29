---
type: source
title: "You Have Thirteen Hours in Which to Solve the Labyrinth: Enhancing AI Game Masters with Function Calling"
author: "Jaewoo Song, Andrew Zhu, Chris Callison-Burch"
publisher: "arXiv (University of Pennsylvania)"
url: https://arxiv.org/abs/2409.06949
published: 2024-09-11
ingested: 2026-12-29
kind: paper
read: full
concepts: [ai-directors]
---

# You Have Thirteen Hours in Which to Solve the Labyrinth

**In one line:** Give a language-model game master a dice tool and tools that change state. Each kind alone fails in its own way, and the two together scored highest on consistency and interest.

## What it says

- [demo] GPT-4 runs scenes from a published tabletop game and also plays the four characters. Scene and player state are Python objects placed in the prompt.
- Rules come in as a hand-made summary of about 50 sentences, whole or with only the relevant ones retrieved.
- One tool rolls dice and returns success or failure. State functions add characters, items and traits. Using an item the player does not own fails in code.
- Six setups were compared on 24 scenes: 1,021 responses and 620 function calls, scored from 1 to 5 by seven people.
- All tools scored 4.388 for consistency, 3.949 for keeping to the rules and 3.765 for interest. Plain chat, which sees the state only at the start and has no tools, scored 3.691, 3.855 and 3.364. The first and third gains are significant, the second is not (p = 0.7400).
- State in the prompt with no tool to change it scored below plain chat on all three.
- Without a dice tool, game master and players could wait for a roll forever, which the authors call a dice roll deadlock.
- State tools alone were called too often and opened new challenges before old ones were settled. Dice alone let unrealistic moves through.
- In 30 tests of single state updates, 0.422 were right with all tools, 0.461 with state tools alone and 0.267 when the model rewrote the state itself.

## What to do with it

- Give the model a tool for every outcome that must be random or final. A missing resolver can stall the session.
- Refuse impossible actions inside the tool, not in the prompt.
- Leave state out of the prompt unless something keeps it current.
- Test state updates one by one. Here the recorded state was wrong more often than right, which a pleasant transcript hides.

## Terms

- **scene state, player state** — the world facts and the character sheets, kept outside the model.
- **dice roll deadlock** — everybody waits for a result that nobody can produce.

## Caveats

- An early GPT-4, simulated players, one light rule set, and functions written by hand for this game.
- Against dice alone no gain is significant, so the dice tool may bring most of the benefit.
- The authors doubt their own measure of rule-keeping: plain chat corrects players often, rightly or wrongly, and raters reward it.
- The gap has not closed by itself. [NCP-Bench](https://arxiv.org/abs/2608.08160) (August 2026) finds that newer models still contradict recorded facts in long stories.
- Date is arXiv version 1. Main text read in full, appendices in part.
