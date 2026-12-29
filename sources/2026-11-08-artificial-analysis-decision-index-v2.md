---
type: source
title: "Introducing the Artificial Analysis Decision Index v2"
author: "Artificial Analysis"
publisher: "Artificial Analysis"
url: https://artificialanalysis.ai/articles/decision-index-v2
published: 2026-11-08
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# Introducing the Artificial Analysis Decision Index v2

**In one line:** Hosted models that return a choice with a probability answer in 56 to a few hundred milliseconds, where small language models that think take 11 to 33 seconds, but errors pile up when one decision rests on many answers, so check that and check the confidence before you trust them.

## What it says

- **What is compared.** Decision models take a state and fixed options and return one option with a probability for each. Language models get the same tasks as structured output and must supply probabilities too. An independent benchmarking firm ran both.
- **Speed.** Median time per task: Celeris-1.1 56 ms, Elephant 9B 70 ms, Jev 1.14 92 ms, Drex Max v1.1 275 ms. Claude Haiku 5.5 at maximum effort took 32.65 s and GPT-6 Luna at maximum 11.34 s.
- **Cost of a million tasks.** $14 for Celeris, $102 for Drex Max, $859 for Clef; $1,530 for Luna and $6,240 for Haiku. Token price misleads: some services bill the input once for all questions about a document, others once per question, which made GLiDE v1.2 nearly 8 times as expensive as Drex Max.
- **Score.** Three decision models reached 72 to 73. The two language models led with 76 and 77.
- **Errors compound.** Drex Max got 97% of single answers right on documents with 15 questions, yet only 63% of documents entirely right. Haiku managed 99% and 92%.
- **Wording changes answers.** When options were reordered or questions negated, Mammoth 27B kept its choice on 99% of questions, Drex Max on 91%, GLiDE on 88% and Clef on 67%.
- **Confidence is part of the score.** A sure and correct answer earns most, a sure and wrong one least. Celeris matched the more accurate Clef on documents because its confidence was more honest.

## What to do with it

- For a character's frequent small choices (attack, follow, ignore, which line to use), test a decision model first and keep a language model for plans and words.
- Do not make one move depend on many chained answers. Ask fewer, broader questions, or let code combine them.
- Shuffle the options in testing. If the choice moves with the order, the model is not deciding.
- Set the hand-over threshold from your own logs, and send unsure cases to a stronger model or to a scripted default.
- Before comparing prices, find out whether the input is billed per question.

## Terms

- **Decision model** — a model that picks from options you supply and returns probabilities instead of text.
- **Decision Score** — a 0 to 100 score for being right and for being honestly confident.
- **Brier score** — the squared gap between stated confidence and the outcome; lower is better.

## Caveats

- The tasks are documents, tool choice and knowledge questions, not games. Speed on short game states may differ.
- The ranking moves fast. The live page for version 2.1, read on 29 December 2026, put six decision models above Haiku at maximum effort (76.5), led by Drex Max v2.5 with 80.7 at 134 ms. Celeris stood at 61 ms.
- Maximum effort is the slowest setting. At low effort the same page gives 3.0 s for Haiku and 4.4 s for Luna.
- The article does not say from where the calls were made. 45% of the index is private data, so outsiders cannot check it.
