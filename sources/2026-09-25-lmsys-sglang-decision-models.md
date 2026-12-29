---
type: source
title: "Scaling JEV-like Decision Models with SGLang"
author: "Sundara Raman Ramachandran, Chuanrui Zhu, Qing Lan, Shri Rajamanikandan Vasudevan, Jian Sheng, I-Ting Chen, Fedor Borisyuk"
publisher: "LMSYS Org"
url: https://www.lmsys.org/blog/2026-09-25-sglang-decision-models
published: 2026-09-25
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# Scaling JEV-like Decision Models with SGLang

**In one line:** If code already knows the legal moves, do not let the model write one; read its scores for a few label tokens after the prompt, which takes tens of milliseconds on one data-centre GPU, and choose how the options see each other separately from how the server runs them.

## What it says

- **The idea.** At the point where an answer would begin, a language model already holds a probability for every next token. An application that needs "which of these actions" can read the scores of the labels and skip the prose.
- **Two ways to ask.** Pointwise asks yes or no about each option without showing the others. Setwise shows all options together. They are different questions and need not agree.
- **Two ways to run.** Single-item scoring treats every option as its own sequence. Multi-item scoring computes the shared state once and keeps the options isolated from each other.
- **Measured with 16 options** (p95 per question, one NVIDIA H200): Qwen3-0.6B 18.7 ms with multi-item scoring, against 39.6 ms for one-token generation. Qwen3-8B 20.6 against 54.1 ms. Qwen3.5-4B 55.7 against 84.8 ms.
- **Load matters more than method.** The 0.6B model stays under roughly 100 ms across the plotted range. The 8B model holds near 130 ms up to 90 questions a second and then climbs steeply. At low load plain one-token generation was faster on Qwen3.5-4B.
- **All options in one prompt** costs about the same whichever way the scores are read: 25.5 to 50.5 ms at 16 options, with no consistent winner.
- **Interface traps.** A generation call returns only the top few probabilities and may omit a label you need, so the score endpoint takes the label tokens explicitly. Each label must be a single token, looked up in that model's own tokenizer.
- **Setup limits.** Multi-item scoring needs a supported model and the FlashInfer backend, with prefix caching and chunked prefill switched off.

## What to do with it

- Let game rules build the list of legal actions, and let the model rank it.
- Use pointwise when each option stands alone and setwise when options compete. Test both on your own decisions.
- Compare against plain one-token generation first; it also needs no extra decoding pass.
- Load-test at the peak rate of decisions and read p95 and completed requests, not the offered rate.
- Calibrate scores on your own data before using them as a confidence threshold.

## Terms

- **Decision model** — a model used to return a choice or score instead of text.
- **Pointwise, setwise** — options judged one at a time, or side by side.
- **SIS, MIS** — single-item and multi-item scoring, two ways of running the same pointwise questions.

## Caveats

- Speed only. The authors state that the tests say nothing about decision quality or whether the methods agree.
- Written by engineers of the serving software and LinkedIn. One GPU, one sweep per load level, no confidence intervals. At the highest load the test client itself was a bottleneck.
- The published recipe runs the test client on the GPU host itself, so a real caller adds a network round trip.
- The scores are not calibrated probabilities.
