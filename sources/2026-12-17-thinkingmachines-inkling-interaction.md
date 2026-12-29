---
type: source
title: "Introducing Inkling Interaction"
author: "Thinking Machines Lab"
publisher: "Thinking Machines Lab news"
url: https://thinkingmachines.ai/news/inkling-interaction/
published: 2026-12-17
ingested: 2026-12-29
kind: article
read: full
concepts: [voice-agents]
---

# Introducing Inkling Interaction

**In one line:** A full-duplex model that works in 200 ms steps, decides for itself when to speak or stay quiet, and splits off parallel branches for tools so that the conversation never stops for them.

## What it says

- **Status.** A free playground opened on 17 December 2026 for adults in the United States (15 sessions a day, 6 minutes each). The API is limited to design partners, with a waitlist.
- **Always listening.** There is no separate turn detector. Each 200 ms frame holds two audio tokens in and two out, half as many as in the May preview, which makes serving cheaper.
- **Size.** About 410 billion parameters, about 11.6 billion active. Full-duplex training data grew fourfold to 400 billion tokens.
- **Timing as a skill.** Training covered varying the delay by context, holding back, behaving naturally among several people and following instructions about when to talk.
- **Tools in branches.** At any frame the model can fork a short-lived copy that calls a tool or starts a longer session with a backend model, then merges the result. Listening and speaking go on meanwhile.
- **Long sessions.** A separate model compacts the history while the call continues. A new session catches up on the missed frames and takes over.
- **Speed.** It begins answering clear questions in about half a second, by Artificial Analysis's measurement, and sometimes waits longer on purpose.
- **Known limits.** It often waits for the end of a request before calling a tool, loses track in long chains of dependent calls without a backend, sees one video frame per second in the playground, and may invent text it cannot read clearly.
- **The harder work goes to a backend.** On the τ-Banking test the score rises from 12.4 alone to 34.0 with an Inkling 2 backend.

## What to do with it

- Copy the split even in an ordinary pipeline: one fast loop that listens and talks, and separate jobs that report back when done.
- Feed late results into the conversation at a suitable moment, not as an interruption.
- Plan for compaction with a hand-over if characters stay online for hours.
- Before choosing full duplex, test staying quiet in your own setting: several players, game audio, side talk.

## Terms

- **interaction model** — a model trained to handle timing itself, instead of relying on an external turn detector.
- **micro-turn** — a fixed short slice of time in which the model takes input and produces output; here 200 ms.

## Caveats

- A vendor announcement. The lab chose the demos and measured several competitors itself.
- No price is given, and no separate figure for conversations among several speakers, although training for them is claimed.
- Continues the lab's [research preview of May 2026](https://thinkingmachines.ai/blog/interaction-models/), a model of 276 billion parameters with 12 billion active.
- [Artificial Analysis](https://artificialanalysis.ai/speech-to-speech) lists 0.63 seconds to first audio alone and 0.79 with the backend.
