---
type: source
title: "The Making of Gemini Plays Pokémon"
author: "Joel Zhang"
publisher: "blog.jcz.dev (author's blog)"
url: https://blog.jcz.dev/the-making-of-gemini-plays-pokemon
published: 2025-08-13
ingested: 2026-12-29
kind: article
read: full
concepts: [long-running-agents, world-perception]
---

# The Making of Gemini Plays Pokémon

**In one line:** An agent finished a game that took hundreds of hours because its builder turned each recurring failure into one harness part: live state as text, a context reset every 100 turns, a map that persists, and a clean-context helper for mazes.

## What it says

- **Setting.** The builder's own account of a public livestream: Gemini 2.5 Pro playing Pokémon Blue in an emulator. Run 1 ended on 2 May 2025 after about 813 hours, with the harness still changing. Run 2 ended by 9 June 2025 after about 406 hours, with a fixed harness and no manual intervention.
- **Observation.** Each turn the model received a marked-up screenshot and a text readout of the game's memory: object positions, tile properties, what is walkable. The author judged the model's reading of 2D pixel art too unreliable to stand alone.
- **Long context became loops.** The window held 1 million tokens, but above roughly 100,000 the model began repeating itself. It once circled an open yard for about 8 hours. The fix: every 100 turns, write a short summary, start a new context, and put three standing goals (primary, secondary, tertiary) back in.
- **Live data beat instructions.** The model insisted that restored moves were used up. Telling it to check the screen did not help. Adding the current values from memory to every prompt did.
- **Critic.** A second instance reviewed recent play. It helped overall, but sometimes invented directions.
- **Map memory.** The harness recorded every tile seen and listed unexplored tiles that could be reached. Ranking exploration above the main goal nearly ended false claims of being stuck, but caused compulsive exploring. A looser rule later worked as well.
- **Clean-context helper.** A pathfinder instance that received only the map and the rules for its tiles solved, first time, a maze that had blocked the main agent for days. Gemini 2.5 Flash often failed on the same tasks.
- **Side effects of prompts.** Told to act like a new player, the model misread what one item does and lost about 100 hours.
- **The next version did less.** For Yellow Legacy the author removed the built-in helpers and most hints, and gave tools to define agents, run code, place map markers and keep notes. A world graph maintained by the model was dropped, because it kept adding nodes without checking for duplicates.

## What to do with it

- Read state from the engine and inject it every turn. Do not rely on the model to remember it or to look for it.
- Reset context on a schedule, then restore goals and live state.
- Compute the list of unexplored options in code, and say in the prompt how much exploring is worth. The list alone did not stop the model from calling itself stuck.
- Hand search problems to a helper with a clean context, or to an ordinary algorithm.
- Test each new prompt rule over a long run, because its side effects appear late.

## Terms

- **map memory** — a text record of every tile seen, stored outside the context window.
- **reachable unseen tiles** — unexplored cells that code has shown the agent can walk to.
- **model panic** — reasoning that degrades when the team's health is low; the agent forgets its tools.

## Caveats

- One builder, one game, no control runs. The value of each part was judged by watching, and the author asks readers not to treat the stream as a benchmark.
- API access was free, so there is no cost figure.
- The post does not discuss latency.
- The critic's walkthroughs came from the model's training data, so the run does not show play in an unknown game.
- Later accounts favour leaner harnesses for newer models.
- Dated from page metadata. An October 2026 update replaces the emulator bridge described here.
