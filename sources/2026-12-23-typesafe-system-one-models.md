---
type: source
title: "Introducing System One Models & Jev"
author: "Diogo Almeida"
publisher: TypeSafe AI
url: https://typesafe.ai/blog/introducing-system-one-models-and-jev
published: 2026-12-23
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# Introducing System One Models & Jev

**In one line:** A vendor's launch post for a model that cannot write text at all: it takes a state and a set of typed questions, and returns choices with probabilities in 70 to 500 milliseconds at a small fraction of a chat model's price.

## What it says

- **Interface.** Untyped state goes in; answers of types that you defined come out, all in one pass, each with a probability. No string output, so nothing to parse and no answer outside the schema.
- **Vendor figures.** Input $0.042 per million tokens, output free, 70 to 500 ms end to end. The headline "193.6x faster, 444.6x cheaper" comes from the company's own four workflows, and the post says to expect less in most real use.
- **How it was compared.** The reference answers are the average of GPT-6 Astra and Claude Fable 5.1, not ground truth. The team rates it as roughly equal to GPT-5.6 Terra on this kind of question.
- **Game demo.** Doom played from structured state, not pixels, at ten queries a second, at about $7 per hour. The post admits that a bot without AI would play better; the point was that it follows instructions.
- **Limit on options.** Up to 255 per question. Longer lists need a first pass that scores and shortens them.
- **Intended uses:** routing, scoring, extraction, guardrail checks, and decisions inside a real-time application.

## What to do with it

- For the "pick a ready-made action or line" step, test a typed-choice model or a constrained small model before a chat model.
- Use the probability: act above a threshold, otherwise keep doing the current thing or ask a larger model.
- Keep text for players on another model.

## Terms

- **Decision model** — a model that returns a typed choice with a probability instead of text.

## Caveats

- Vendor launch post, early access. No independent accuracy test in it.
- In an outside benchmark the same model answered in under a second yet solved few tasks reliably ([Realtime-Bench](2026-10-15-tang-realtime-bench.md)); paired with a planner it did much better ([JEV-Star](2026-09-23-ma-jev-star.md)).
- Calibration, meaning that stated probabilities match how often it is right, is claimed and not shown in the post.
