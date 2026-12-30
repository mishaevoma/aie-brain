---
type: source
title: "GARP: Real-Time Generative Agents on Local Hardware in a Game Engine"
author: "Piero Molino, Patrick John Chia, Federico Bianchi and others"
publisher: "Studio Atelico, Together AI; arXiv"
url: https://arxiv.org/abs/2611.11064
published: 2026-11-08
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation, persistent-characters]
---

# GARP: Real-Time Generative Agents on Local Hardware in a Game Engine

**In one line:** Townspeople with plans, moods and memories can run on one computer with a 3B model, if the game picks the candidates, starts each decision early, and keeps commitments in rules, not in the model's memory.

## What it says

- **Set-up (demonstration by a game studio).** Characters live in continuous time in the Godot engine. Llama 3.2 3B runs on the same machine (Apple M1 Max). Each character plans its day, feels, remembers, talks and has six needs that grow with time.
- **The price.** About 130 chat calls and 80 embedding calls per character per simulated day. One call takes about 13 s, so ten characters would need about 4.7 hours in sequence. By default a day lasts under five minutes.
- **Hiding the wait.** The next activity is chosen 20 real seconds before the current one ends. When the model is overloaded, characters carry on with what they were doing. The game loop never waits.
- **Filter before asking.** Code scores the 50 or more actions within reach and passes 3 to 8 on. An answer then took about 8 s instead of 20. Code validates the choice and falls back to a random valid action.
- **Personality needs numbers.** Trait words changed the tone of dialogue, but two versions of one character still passed their evenings alike. Behaviour changed once traits also set need rates, the chance to start a chat, and how fast a relationship moves.
- **Names beat numbers.** Asked for a number, the model called a stranger a likely thief and moved the relationship by −0.05. Offered named steps, it chose "much colder", which code turns into a fixed change.
- **Commitments get lost.** In four of 11 birthday parties a guest who remembered the invitation left it out of the day's plan. Repeated notes about coffee outweighed one about the party. A time passed on by hearsay blocked the host's correction, until the host's word was given priority.
- **Examples leak.** A sample invitation in the prompt turned up in an unrelated story and was saved as a commitment.
- **Checks.** 25 of 27 scripted runs passed automatic checks of the logs.

## What to do with it

- Start a decision before the current action ends, and measure the lead in real seconds.
- Let code cut the options and check the answer. Keep a valid default for every call.
- Express personality as parameters as well as text.
- Let the model choose among named steps, and let code hold the numbers.
- Put appointments into the schedule by rule. Do not trust recall to carry them into a plan.
- Reserve both speakers for the length of a conversation, saving included.

## Terms

- **affordance** — an action that an object in the world offers.
- **urgent thoughts** — a short list of important memories added to every conversation prompt.

## Caveats

- No human raters, no test of each part alone, no comparison of model sizes. The authors sell this technology.
- The largest scene has about 20 characters, and its frame rate was not measured. No player takes part in the reported tests.
- The cost table compares different set-ups and is an estimate: about $0.04 per character and simulated hour with GPT-4.1 nano in the cloud. At the default speed, 300 times real time, a simulated hour lasts 12 real seconds. A character would then cost about $12 per real hour (this note's arithmetic).
