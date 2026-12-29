---
type: source
title: "I replicated the vision-only Pokémon run Anthropic showcased on the Fable 5 launch page — then I read its thinking chains"
author: "Qingze Hu"
publisher: "DEV Community"
url: https://dev.to/qingze_hu_c4c251c1b353ede/i-replicated-the-vision-only-pokemon-run-anthropic-showcased-on-the-fable-5-launch-page-then-i-35ah
published: 2026-07-25
ingested: 2026-12-29
kind: article
read: full
concepts: [long-running-agents, memory, world-perception]
---

# I replicated the vision-only Pokémon run Anthropic showcased on the Fable 5 launch page — then I read its thinking chains

**In one line:** A 2026 frontier model can play from raw screenshots with about 800 lines of harness, but part of what looks like seeing is remembering the walkthrough.

## What it says

- **The claim tested.** Anthropic's launch page says Fable 5 finished Pokémon FireRed with a minimal harness that used only screenshots. No steps, cost, attempts or code were published. [vendor]
- **The harness.** Each turn the model received one screenshot, enlarged 2×, and its own notes. It had two tools: press buttons and overwrite the notes. No game memory, map, grid, critic or walkthrough. The emulator ran in real time and never paused.
- **Memory.** Every 20 turns the model's own summary replaced the history, images included. The prompt told the model to treat its notes as guesses to test again.
- **Why that rule exists.** In an earlier run a small local model noted that all movement failed, then believed the note for more than 1,800 turns.
- **Result.** One run on 13 July 2026 lasted about 6 h 45 min. The first gym badge came at turn 1,785 for $65.40. The 2,000-turn cap was reached at $73.50, about 3.7 cents per turn. [demo]
- **Cost details.** A typical turn read 18,683 cached tokens and wrote 1,071. Leaving the tool list out of one kind of call broke the cache, a mistake that cost 24% of a run.
- **Memory posing as vision.** At turn 78 the notes already named an item that the game handed over 141 turns later, although the prompt forbade remembered knowledge.
- **Control.** The same model and harness on Pokémon Crystal did not get past one early route in 763 turns.
- **Survey.** Of nine open-source Pokémon harnesses the author read, one showed the model nothing but screenshots.

## What to do with it

- Start with the smallest harness that can run: screen, actions, notes, summary. Add a part only after a logged failure.
- Mark notes as claims to be checked, never as facts.
- Keep the tool list and prompt prefix identical on every call, summaries included.
- Before you credit perception, test on content the model cannot have read about: a new level, a changed map, a lesser-known title.
- When you read "vision only", check whether positions or dialogue come from game memory.

## Terms

- **vision-only harness** — the model sees only frames of the game and text it wrote itself.
- **notes as hypotheses** — a prompt rule that makes the agent test its stored beliefs again.

## Caveats

- One run, one model, one badge of eight. The estimate for a full game (tens of thousands of turns, low four figures in dollars) is an extrapolation.
- The Crystal control is weak: 763 turns spread over three plays from the beginning, ended when credits ran out.
- The game was a Chinese fan translation, which is harder to read.
- The author infers Anthropic's harness from public clues. The launch page could not be opened for this note.
- It pulls against [The Making of Gemini Plays Pokémon](https://blog.jcz.dev/the-making-of-gemini-plays-pokemon) (August 2025), where text from game memory was judged necessary. The models are over a year apart.
- Dated from page metadata.
