---
type: source
title: "When the harness decides success: state that cannot be re-observed"
author: "Raimondas Lencevicius"
publisher: "Microsoft; arXiv"
url: https://arxiv.org/abs/2610.26632
published: 2026-10-19
ingested: 2026-12-29
kind: paper
read: full
concepts: [context-engineering, harness, long-running-agents, memory]
---

# When the harness decides success: state that cannot be re-observed

**In one line:** Cutting old turns is harmless as long as the agent can look the lost fact up again, and ruinous when it cannot, and it is not even cheaper, because it breaks the prompt cache.

## What it says

- **Probe (research).** Short artificial episodes in which a fact is needed later. Either a lookup can show it again or nothing can. The plan was registered before the runs.
- **Result with gpt-6-luna.** With a cut-off window the model was right in 15 of 200 episodes when the fact was gone for good, near chance, and in all 200 when a lookup was possible. With full history it was right every time.
- **Same pattern with Claude Haiku 5.5:** 0 of 200 and 200 of 200. This model gave no answer where gpt-6-luna guessed.
- **Cutting costs more.** The window used fewer tokens and still came to 2.9 to 4.0 times the price of keeping everything with gpt-6-luna, and 3.3 to 3.7 times with Haiku 5.5. Dropped turns break the cache: 48% of input came from it, against 94%.
- **One sentence is a partial cure.** Asking the model to repeat in each reply what it wants to carry forward raised success from 7.5% to 28.5%. When the fact stood in the notes, the model always used it.
- **Interactive puzzle games (ARC-AGI-3), Gemini 3.8 Flash, four games, mean score.** Dropping old turns 9.24. Summarising them, with the note sentence, 63.08. Summarising without it, 36.32. Summarising plus sending the model's own earlier reasoning back, 71.83.
- **Where it shows.** In the benchmark's published runs the two set-ups differ little on early levels (39 of 47 cleared against 47 of 50) and a lot on deep ones (15 of 26 against 63 of 75).
- **A quiet failure.** With hard reasoning switched on, the model spent the whole output budget of a summary request on thinking and returned an empty summary, four times in a row.

## What to do with it

- Sort what the agent learns by one question: can it be looked up again? Write what cannot be into notes or state at once.
- Summarise instead of dropping, and tell the model to restate what it must keep.
- Compare context policies in money and not in tokens.
- Give the summary call a generous output limit, and treat an empty summary as an error.
- Test on long runs. Early stages hide the difference.

## Terms

- **re-observable state** — facts the agent can read again from the world.
- **native reasoning replay** — sending the model's earlier reasoning items back in the provider's own format.

## Caveats

- One counted run per set-up and game, four games chosen because the gap was known to be large. One repeated set-up scored 58.17 and 18.11. The author calls the shares not very firm.
- The replay result hinges on which of two runs counts.
- The probe is artificial. It is built so that the fact gets lost. What it shows is the gap to the version in which the fact could be looked up again.
- The games wait for the player.
- One author. Everything was read except the reference list. Dated by arXiv version 1.
