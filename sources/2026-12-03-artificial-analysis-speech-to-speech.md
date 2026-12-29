---
type: source
title: "Speech to Speech AI Model & Provider Leaderboard"
author: "Artificial Analysis"
publisher: "Artificial Analysis"
url: https://artificialanalysis.ai/speech-to-speech
published: 2026-12-03
ingested: 2026-12-29
kind: article
read: full
concepts: [voice-agents]
---

# Speech to Speech AI Model & Provider Leaderboard

**In one line:** In blind live calls, a chain of separate speech and language models ties with the best model that listens and talks at once. Neither speed nor more reasoning reliably buys preference.

## What it says

- **What is compared.** Native speech models and complete voice-agent platforms. In the [arena](https://artificialanalysis.ai/speech-to-speech/arena) a person carries out one of 35 everyday tasks, such as booking a dentist, with two hidden systems and must then prefer one.
- **Top of 41 entries.** Gemini Live Duplex 1 with 1105 ± 28 points and Cartesia's platform with 1102 ± 19. The latter is a cascade: recognition, language model, synthesis. Labelled cascades stand at ranks 2, 3, 17, 32 and 35.
- **Time to first audio** on spoken reasoning questions: Gemini 4 Live 0.41 s, ElevenLabs Realtime v1 Max 0.57 s, Gemini Live Duplex 1 0.58 s, Inkling Interaction 0.63 s, Nova 2 Sonic 1.14 s, GPT-Realtime-2.1 1.21 s, GPT-Live-1.2 1.40 s. The median of the 48 models with a figure is 1.13 s (this note's calculation).
- **Speed and preference go together only weakly.** Across the 33 models with both figures the rank correlation is −0.37 (this note's calculation).
- **More thinking often cost points.** Gemini 3.8 Live scored 1050 as it is and 896 with extended thinking. Inkling Interaction scored 1037 alone and 965 with its backend model. For GPT-Realtime-2 the setting made no clear difference (953 and 940).
- **Finishing the task is a separate matter.** Success ranged from 30.7% to 95.8%. Gemini 3.1 Flash Live came fourth in preference with 74.3%.

## What to do with it

- Choose the architecture by what you must control, such as checking text before it is spoken, and not by a belief that one kind sounds better.
- Test whether extra reasoning helps your talking agent. Give hard work to a background job and keep the voice loop light.
- Measure task success and preference side by side.
- Compare first-audio times only within one benchmark.

## Terms

- **cascaded system** — recognition, language model and synthesis chained by an orchestrator.
- **time to first audio (TTFA)** — seconds until the first piece of audio is produced.

## Caveats

- A living page. Its metadata says 3 December 2026, but it already lists a model of 17 December. Read on 29 December 2026.
- Calls between one person and one agent about errands. Nothing about games, groups, characters or background noise.
- The first-audio test uses synthetic voices and puzzles, so it includes thinking time and leaves out the user's network.
- Each platform was tested with its vendor's default or requested settings.
