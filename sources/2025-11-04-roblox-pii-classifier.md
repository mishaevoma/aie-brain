---
type: source
title: "Open Sourcing Roblox PII Classifier: Our Approach to AI PII Detection in Chat"
author: "Naren Koneru, Sean Bian and others"
publisher: "Roblox Newsroom"
url: https://about.roblox.com/newsroom/2025/11/open-sourcing-roblox-pii-classifier-ai-pii-detection-chat
published: 2025-11-04
ingested: 2026-12-29
kind: article
read: full
concepts: [public-character-safety]
---

# Open Sourcing Roblox PII Classifier: Our Approach to AI PII Detection in Chat

**In one line:** On a game platform's own chat, a small classifier trained on that chat scored 94% where general guard models scored under 28%, which makes training data from your own players the part worth paying for.

## What it says

A company's report on a filter it has run since late 2024 [shipped, own figures].

- **The task.** Find chat in which someone asks for or gives personal contact details, so that nobody is lured to another platform.
- **Why name detectors fail.** Players spell around them, swap letters or hint at an app without naming it. The signal is the intent of the conversation, not a phone number in one line.
- **Result.** F1 of 94.34% on more than 47,000 English samples from Roblox chat, at the best threshold for that test set. Llama Guard 3 8B reached 27.73%, Llama Guard 4 12B 26.55%, NemoGuard 8B 26.29%, a detector for names and numbers 13.88%. Recall was 98% at 1% false positives.
- **It does not travel either.** On a public data set the same model scored 45.48%, still best of the group.
- **Training data.** Hand-labelled chat first. Then two ways to choose more: lines the model was unsure about, and lines sent right after a blocked one, where people look for a way round.
- **Made-up data** filled rare cases, such as less common apps.
- **Attack tests.** Moderators and language models rewrote known violations, and every miss went into training. The same attacks compare two versions once the normal test set no longer separates them.
- **Load.** An average of 6.1 billion messages a day, a peak above 200,000 requests a second, 90% answered in under 100 ms. The base is XLM-RoBERTa-Large, an encoder, not a chat model.

## What to do with it

- Test ready-made guard models on lines from your own game before trusting them.
- Collect what people send right after a block. It shows the next way round the filter.
- Read a player's last few lines together, not one at a time.
- Keep a set of attacks and replay it on every new version.

## Terms

- **PII** — personally identifiable information, such as a phone number or an account name elsewhere.
- **F1** — one score that joins how much is caught and how often an alarm is right.

## Caveats

- The company measures its own model on its own data and definition. The guard models were not built for this rule, so the gap shows a mismatch of task as much as of quality.
- One kind of violation, and English results only.
- Human chat, not lines written by an AI character.
- Dated by the page's metadata, which also shows a later edit.
