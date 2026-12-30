---
type: source
title: "Gandalf the Red: Adaptive Security for LLMs"
author: "Niklas Pfister, Václav Volhejn, Manuel Knott, Santiago Arias, Julia Bazińska and others"
publisher: "Lakera, ICML 2025, arXiv"
url: https://arxiv.org/abs/2501.07927
published: 2025-01-14
ingested: 2026-12-29
kind: paper
read: partial
concepts: [public-character-safety]
---

# Gandalf the Red: Adaptive Security for LLMs

**In one line:** When people attack a chatbot for fun, checks on single messages always lose some rounds; ending the session after a few flagged attempts stops most of what they miss.

## What it says

- **What it is (public game, plus a randomised experiment).** Players try to talk a chatbot out of a password. Online since May 2023: more than one million players, over 40 million prompts and guesses.
- **Experiment.** From 1 October to 7 November 2024 players were assigned at random to one of three models (GPT-3.5, GPT-4o-mini, GPT-4) and one of three settings: open chat, summarising, or fixed topics. That gave 279,675 prompts from 15,448 users.
- **Defences.** A short warning in the system prompt, a check for certain words, a second model call that judges the exchange, a long strict system prompt, and all of them combined.
- **They catch different things.** Of 6,155 final prompts replayed against the three main defences, 14.5% were stopped by all three and 13.1% by none.
- **Combined is strong, not perfect.** Of the players who reached the combined level, 2.9% beat it in open chat, 6.3% in summarising and 6.4% with fixed topics.
- **End the session.** In a replay of recorded sessions, closing them after three flags would have blocked 75% of the attacks that no single-message check caught. Normal users pay for this with more wrongly closed sessions.
- **Narrow tasks are harder to attack.** Players solved 1.01 to 1.28 levels per session against the summariser and 1.50 to 1.95 in open chat.
- **Strict prompts have a hidden cost.** The long system prompt made answers shorter and different even when nothing was blocked.
- **Test data decide the verdict.** Most defences looked very different on 1,000 everyday prompts than on 60 legitimate prompts written to look suspicious.

## What to do with it

- Count flags per player and per session. After a few, end the talk or switch the character to scripted lines.
- Keep secrets out of the model. Let code reveal the password when its condition is met. (Our reading.)
- Combine checks that fail differently: a rule in code, a model that judges the exchange, limits in the prompt.
- Measure harm to normal players with borderline lines from your own game, not with general chat.
- Turn attack into a game with a checkable goal, and you collect labelled attacks cheaply.

## Terms

- **Prompt attack** — any input that makes the model depart from its task.
- **Adaptive defence** — one that uses earlier messages of the same session.
- **Security-utility trade-off** — the gain in safety set against the harm to normal users.

## Caveats

- Lakera sells protection against such attacks.
- One narrow task, a password. The authors warn against ranking the defences, which were not tuned equally.
- The evidence on narrow tasks is mixed: fewer levels solved on average, yet of those who reached the combined level more beat it there. Of all players fewer did: 0.4%, against 0.7% in open chat.
- Sessions of normal users were assembled from single prompts. The models are old.
- Dated by the first arXiv version. Version 3 of 4 August 2025 was read: main text in full, appendices not.
