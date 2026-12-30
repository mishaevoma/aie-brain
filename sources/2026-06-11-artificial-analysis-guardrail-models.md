---
type: source
title: "Benchmarking guardrail models for safety, refusal, and latency"
author: "Artificial Analysis"
publisher: "Artificial Analysis, with NVIDIA"
url: https://artificialanalysis.ai/articles/guardrail-safety-benchmark
published: 2026-06-11
ingested: 2026-12-29
kind: article
read: full
concepts: [public-character-safety]
---

# Benchmarking guardrail models for safety, refusal, and latency

**In one line:** Ready-made filter models caught between 39% and 94% of unsafe prompts, and wrongly blocked 3% to 18% of safe ones. The small ones that answer directly took under 70 ms on data-centre hardware.

## What it says

- **Test.** 20 configurations of guard models sorted the same 7,232 text prompts from three public sets (WildGuardTest, ToxicChat, XSTest). Only prompts were judged, never replies.
- **Catch rate.** Qwen3Guard 8B 94%, WildGuard 89%, Llama Guard 3 8B 66% (an F1 score of 0.813), Llama Guard 4 12B 63%, OpenAI's hosted moderation 53%, ShieldGemma 9B 39%.
- **False alarms** on safe prompts: 3% to 18%. Models that catch more tend to block more. WildGuard was the exception, with 4%.
- **Delay.** Small models answered in 18 to 69 ms on average on a B200-class GPU, one request at a time. Letting a guard model reason first raised it to between 230 and 1,314 ms.
- **Reasoning did not help.** Within the same model family the versions that think first scored about the same or lower.
- **Which way to lean.** The authors would accept some misses on social and creative products, and more false alarms where children or medicine are involved. They value the catch rate on your own kind of harm above the average score.
- **What is missing from such tests,** they say: whole conversations, tool calls, sound and images, and rules supplied at run time.

## What to do with it

- Pick by catch rate and false alarms on your own lines. Use this table only for a shortlist.
- Prefer a small model that answers directly on every line. Reserve a reasoning judge for the few that look wrong.
- Budget tens of milliseconds, not hundreds, for the first check.
- Test the reply as well. This comparison did not.

## Terms

- **guardrail model** — a classifier that reads a text and says whether it breaks a rule.
- **over-refusal** — blocking something harmless.

## Caveats

- NVIDIA was a partner, and eight of the configurations are NVIDIA models. Artificial Analysis says it worked independently.
- WildGuard comes from the institute that built one of the three test sets.
- Single prompts to a chatbot. Nothing here resembles game talk, slang or role play.
- Values were read from data embedded in the page's charts.
- Such lists age within months.
