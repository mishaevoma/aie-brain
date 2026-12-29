---
type: source
title: "MP-Bench: Evaluating Voice Agents as a Multiparty Conversation Participant"
author: "Yi-Jen Shih, Shih-Yun Shan Kuan, Guan-Ting Lin, Kai-Wei Chang, et al."
publisher: "University of Texas at Austin, National Taiwan University and others; arXiv"
url: https://arxiv.org/abs/2609.13076
published: 2026-09-11
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation, voice-agents]
---

# MP-Bench: Evaluating Voice Agents as a Multiparty Conversation Participant

**In one line:** In a four-way game every voice agent tested was at chance on whether it was its turn to speak, while a text model that was told who said each line was right 98% of the time.

## What it says

- **Setup.** 927 tasks built from 256 synthetic dialogues between three simulated people and one agent. In Discussion the agent is called by name at the end. In the Turn-based Game nobody names it: it must work out its turn from the rules, and in half the cases it should stay silent.
- **When to speak.** Most agents reply when named. In the game all 12 scored between 46.09% and 52.73%, against 50% for guessing.
- **Labels solve it.** Gemini 3.1 Pro, given a perfect transcript without speaker labels, scored 49.22% on the game. With anonymous labels (Speaker1, Speaker2) it scored 98.44%.
- **Following the talk.** The best real-time agent, Covo-Audio, answered 32.60% of questions about a discussion. Gemini 3.1 Pro, listening without a real-time limit, answered 73.30%.
- **The rules were not the problem.** With one human player instead of three, GPT-Realtime reached 76.0% and Gemini 2.5 Live 68.0%.
- **Prompting did little.** Adding a line that several people may be present left game timing near chance.
- **Voices that sound alike make it worse.** On a small subset, Covo-Audio's understanding fell from 40% to 4% when the three voices were similar.

## What to do with it

- Keep one audio track per player and write the player's name on every transcript line. A game already knows who is speaking; mixing the room into one stream throws that away. (This note's inference.)
- Decide whether to speak from the labelled text and the game state, as its own step before writing a reply.
- Make "say nothing" the right answer in half of your test cases.
- Do not pick a model for group use on one-to-one scores, or on tests where the agent is always named.

## Terms

- **explicit, implicit and negative turns** — the agent is named; the context makes it the agent's turn; it is someone else's turn.
- **speaker diarization** — working out from audio who spoke when.

## Caveats

- The gap between 49% and 98% is partly built in. Dialogues were kept only if a language model could name every speaker with labels and could not without them.
- Synthetic voices, no overlap, no noise, one decision at the end of each clip. Barge-in and listening signals are not tested.
- GPT-5 graded the answers; agreement with people was substantial (κ 0.646).
- The paper reports delays of 5.9 to 8.7 seconds for the GPT and Gemini real-time models. They were read from transcripts in its own streaming set-up and are far above other measurements, so do not plan with them.
- A preprint. The full-duplex products of late 2026 are not included.
