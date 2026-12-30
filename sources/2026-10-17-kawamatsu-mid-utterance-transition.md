---
type: source
title: "Mid-Utterance Transition Control for Audio Commentary Generation"
author: Ryota Kawamatsu, Tatsuya Ishigaki, Hiroya Takamura
publisher: "INLG 2026, ACL Anthology"
url: https://aclanthology.org/2026.inlg-long.39/
published: 2026-10-17
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation]
---

# Breaking off a sentence when something more important happens

**In one line:** When an event overtakes what a character is saying, stop at the next phrase boundary, say "ah!" and move on: it takes a third of a second and sounds better than finishing or cutting mid-word.

## What it says

- **The question.** A commentator is mid-sentence and something decisive happens. Finishing makes the reaction late. Cutting at once sounds like a fault.
- **What people do.** In a corpus of human commentary, speakers dropped the sentence at a word or phrase boundary and often added a short interjection.
- **Five ways compared**, on 40 moments from a fast fighting game, judged by two people. The new line was already written. Time from the detected event to its first sound:

| Way | Delay | Overall quality (of 5) | With an interjection |
|---|---|---|---|
| Finish the sentence | 2.96 s | 2.66 | 2.66 |
| Cut at once | 0.08 s | 2.75 | 3.10 |
| Stop at the next phrase boundary | 0.33 s | 3.00 | 3.19 |
| Stop at a break point the model marked in advance | 1.38 s | 2.94 | 2.91 |
| Let a model write a short ending | 1.77 s | 2.54 | 2.61 |

- **Complete sentences are not needed.** Judges accepted broken sentences if the reaction came in time. A surprised voice after the event was over sounded worst.
- **Interjections repair a broken sentence** and add nothing to a complete one.

## What to do with it

- Give each line an importance score and let only the highest interrupt.
- Find phrase boundaries in code, before playback. A model call at the moment of the event is too slow.
- Keep a small set of recorded interjections for the switch.
- Drop an emotional reaction once its moment has passed.

## Terms

- **Mid-utterance transition** — leaving a sentence unfinished on purpose to report something more important.
- **Chunk boundary** — the end of a short phrase, found with ordinary language tools.

## Caveats

- Simulated on recorded matches, in Japanese, with two judges. The best result was not statistically different from the next.
- The character interrupts itself here. Yielding to a person who starts to speak is another problem.
- The authors' [earlier system](2026-06-11-kawamatsu-parallel-commentary.md) (June 2026) always finished a line before starting the next.
- The date is the first day of the conference.
