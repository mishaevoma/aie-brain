---
type: source
title: "Speak or Stay Silent: Context-Aware Turn-Taking in Multi-Party Dialogue"
author: Kratika Bhagtani, Mrinal Anand, Yu Chen Xu, Amit Kumar Singh Yadav (Purdue University, Ishiki Labs)
publisher: arXiv
url: https://arxiv.org/abs/2603.11409
published: 2026-03-12
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation]
---

# Speak or Stay Silent

**In one line:** Prompted language models talk too much in groups; small models trained on real conversations decide better when to stay out, about as well as people guess it.

## What it says

- **The task.** At each pause in a group conversation, given the transcript, should this participant speak? Labels come from what people did next in design meetings, scripts of the series *Friends* and earnings calls: over 120,000 decision points.
- **Four situations.** Directly addressed; expected without being named; a bystander to other people's exchange; mentioned but not addressed.
- **Prompting fails.** The best of eight models without training, Gemini 3.1 Pro, reached 64.45% balanced accuracy on its best corpus, the earnings calls, and 60.54% on *Friends*. Chance is 50%. Open models stayed near chance, because most lean towards speaking.
- **Being talked about is the trap.** When the participant was mentioned but not addressed, five of the six open models (4B to 8B) correctly stayed silent in only 5% to 25% of the cases. People managed 24% to 30%.
- **Training helps.** LoRA fine-tuning of 4B to 8B models raised balanced accuracy by up to 23 points, to about 72% on the meeting data. The gain comes from learning to stay silent. A one-sentence reason before the decision added another 7 points of plain accuracy in one test.
- **People disagree too.** Three human judges reached 60% to 66% on a sample from *Friends* and agreed only moderately with one another.

## What to do with it

- Do not ask the chat model "should you reply?" and trust the answer. It will usually say yes.
- Use rules first (addressed by name, reply to its own message, a question left open for some seconds), then a small trained classifier for the unclear cases.
- Measure the silent cases separately, above all "mentioned but not addressed".
- Expect a ceiling. Since people disagree, make a wrong interruption cheap: short lines, easy to ignore or mute.

## Terms

- **Balanced accuracy** — the mean of how often the model is right when it should speak and when it should be silent.

## Caveats

- Text transcripts, not audio. The label is what one person happened to do, not what would have been best.
- None of the corpora is a game or a chat room. No latency is reported, and the reasoning variant costs extra time.
- Three of the four authors work at a company, Ishiki Labs.
