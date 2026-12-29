---
type: source
title: "Factorio Learning Environment"
author: "Jack Hopkins, Mart Bakler, Akbir Khan"
publisher: "Independent researchers and Anthropic; arXiv"
url: https://arxiv.org/abs/2503.09617
published: 2025-03-06
ingested: 2026-12-29
kind: paper
read: partial
concepts: [long-running-agents, world-perception]
---

# Factorio Learning Environment

**In one line:** Give the agent a typed Python API instead of buttons and it can run a small factory by writing programs, but it still fails at layout, at finding root causes and at setting its own long-term goals.

## What it says

- **Set-up.** Agents play Factorio by writing Python against an API with 10 calls that observe and 13 that act. There are no screenshots: the agent sees what its program prints and the errors it raises.
- **Variables as memory.** The Python session persists, so stored objects and helper functions carry over between steps. A stored object shows the world as it was when queried, so the agent has to ask again.
- **Errors as feedback.** An invalid action raises a typed exception with context. A program that runs too long is stopped.
- **Context.** Only the last 32 steps stay in full. Everything older is compressed to 1,024 tokens.
- **Fixed tasks.** 24 production targets, 128 API calls each. Claude 3.5 Sonnet had a 21.9% success rate and solved 7 of the 24, GPT-4o reached 16.6%, Llama 3.3 70B 6.3%. Models struggled to coordinate more than six machines for items with over three ingredients.
- **Open-ended play.** 5,000 steps, median of eight runs. Claude scored 293,206 and Llama 54,998. Only Claude kept paying for research, which later raised its score about 1.5 times.
- **Errors are normal.** In successful fixed tasks, 56% of steps hit an execution error and the agent recovered.
- **Loops.** GPT-4o repeated one wrong call for 78 steps in a row against the same error message. When a factory stalled, agents checked single machines and not the layout, and their fixes often broke working parts.
- **Cost.** $1,318.28 for all experiments, of which $502.62 was Claude in open-ended play.

## What to do with it

- Let the agent act through code when one decision covers many small actions. It then prints only the fields it needs.
- Return typed errors that say what was wrong, and let the agent assert results in the same program.
- Refresh stored objects before use, or stamp them with the time of the query.
- Stop after a few identical errors, and force a different approach or hand over.
- Offer checks at the level of the whole system, such as throughput or connectivity. Per-object status hides layout faults.
- Give explicit long-term goals. Left alone, most models chased short-sighted ones.

## Terms

- **REPL agent** — the model writes a program, reads its output, then writes the next one.
- **lab-play and open-play** — fixed targets with supplies given, against an open map with one broad goal.
- **production score** — value of everything produced, with no upper limit.

## Caveats

- Models are from 2024 and early 2025. Use the failure types, not the scores.
- Calls are not rate-limited and an agent can sleep for up to 15 seconds, so the paper does not measure time pressure.
- No human baseline through the same API.
- One author worked at Anthropic, whose model came first.
- The main text of version 1 was read in full; of the appendices, only the cost table and API notes. Dated by arXiv version 1.
