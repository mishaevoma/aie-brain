---
type: source
title: "Transforming Integer Grids to Spatial Intuition: Perception, Not Planning, Governs ARC-AGI-3"
author: "Harsidak Singh Banwait"
publisher: "Independent researcher; arXiv"
url: https://arxiv.org/abs/2611.06793
published: 2026-11-04
ingested: 2026-12-29
kind: paper
read: partial
concepts: [world-perception]
---

# Transforming Integer Grids to Spatial Intuition: Perception, Not Planning, Governs ARC-AGI-3

**In one line:** Let code compute what can be measured in a scene and state it as fact, print what can only be guessed as a guess with a one-step test, and keep the two apart in the prompt.

## What it says

- **Test (research).** Puzzle games without instructions, on a 64×64 board of 16 colours. The games wait for the player.
- **Same board, four forms.** Gemini 3.1 Pro, one run on one level. As a table of numbers: 200 to 300 actions and a lost game. As a picture: 12 to 24 actions. With the board explained as well: 12. With code to plan in: 6. A person needs about 10.
- **Facts and guesses.** Code finds the objects, follows each one from frame to frame, and computes what can be reached in how many steps, what encloses what, and which shapes match. This takes about 35 ms per frame. The likely role of each object is printed as a guess with one cheap action that would settle it.
- **Why the line matters.** On 23 games the author had not used, the board was read exactly every time. The guessed roles held in 24% to 50% of checks. A forecast of the next state from a single frame was fully right in one game of 16.
- **Size.** Printing every cell took about 3,500 tokens per frame and earned 3 of 28 points on the author's comprehension test. The short briefing plus a small map took 370 tokens and earned 25.
- **Changes alone mislead.** An agent that receives only the cells that changed misses an effect at the far side of the board and concludes that its action did nothing. The author sends the full view when a level begins, when the context has been cut and on request, and changes in between.
- **Predict, then compare.** The agent sends a list of moves with its own forecast. Code reports the first step where the world differed.
- **Context.** Old turns are dropped by a fixed rule and not summarised by a model. 98.4% of prompt tokens came from cache.

## What to do with it

- Compute reach, distance, containment and identity in code. Never ask the model to work them out from coordinates.
- Label every inferred role as a guess and offer the action that tests it.
- Give each thing an identifier that stays the same over time.
- Pair changes with a full view at fixed moments.
- Keep sentences in the text. Put only short tags in the picture.

## Terms

- **Measured–Guessed Rule** — the author's name for keeping computed facts and inferred roles in separate tiers.
- **perceptual misinduction** — a wrong belief about what a thing is, on which the agent then spends its actions.

## Caveats

- The title claims more than the full runs show. On the 25 public games the briefing raised the score from 59.4 to 63.5. The larger gain on the hidden set came together with changes to memory and context.
- The four-form comparison is a single run. The comprehension test covers two opening frames and was graded by the author, not blind.
- One author, no peer review. Flat boards, not 3D scenes.
- Main text read, appendices not. Dated by arXiv version 1.
