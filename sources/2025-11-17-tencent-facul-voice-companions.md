---
type: source
title: "F.A.C.U.L.: Language-Based Interaction with AI Companions in Gaming"
author: "Wenya Wei, Sipeng Yang, Qixian Zhou, Ruochen Liu, et al."
publisher: "Tencent Games, Zhejiang University and Tencent AI Lab; AAAI 2026, arXiv"
url: https://arxiv.org/abs/2511.13112
published: 2025-11-17
ingested: 2026-12-29
kind: paper
read: full
concepts: [voice-agents]
---

# F.A.C.U.L.: Language-Based Interaction with AI Companions in Gaming

**In one line:** Let a small classifier handle the spoken orders it is sure about and send only the doubtful ones to a language model; a behaviour tree carries out both.

## What it says

- **Setting.** Voice-commanded squadmates in Arena Breakout: Infinite, a tactical shooter. The authors integrated a full version into the game and invited players to try it.
- **Pipeline.** After speech recognition, BERT-FID (104M parameters) splits an utterance into orders, tags targets and picks from 25 intent categories. If it is unsure, a fine-tuned Qwen2-1.5B writes a short Python program that calls atomic functions such as move, attack or open door. Those functions are behaviour-tree tasks.
- **Trained to doubt.** The classifier learns to spread its probabilities on requests it cannot support, so that low confidence is a usable routing signal. Of 2,550 test commands, 2,148 stayed with it and 402 went to the language model.
- **Finding "that tree".** Map assets carry labels, position, orientation, size and cover points. Text similarity proposes candidates, a fine-tuned CLIP model helps when text is not enough, and distance and direction from the player decide.
- **Results.** The full system reached 87.2% accuracy at 916 queries per second and about 613 ms. Sending everything to the language model gave 89.2% at 210 queries per second. The fastest version gave 73.9% at 2,050.
- **Tuning beat size.** On instruction parsing the tuned 1.5B model scored 0.908, an untuned 7B model 0.807 and the untuned 1.5B model 0.642.
- **Data loop.** Players give a thumbs up or down during play. At least two annotators correct the failures, which become test and training data.
- **Known failures.** Orders missing from the tree, slang such as "the richest building", and spatial descriptions such as the second window from the left. Some refusals are deliberate, for example an order to attack a teammate.

## What to do with it

- Route by confidence when most requests are routine. Measure the share that escalates, because it sets your serving bill.
- Train the small model on out-of-scope requests, or its confidence will mean nothing.
- Label the world for language: names, facing and cover points.
- Answer every unsupported order aloud, and log it as a request for a new action.

## Terms

- **fuzzy intent** — an order that is unsupported, depends on context or needs inference, and so should leave the fast path.
- **entity retrieval** — matching a spoken description to one object in the live scene.

## Caveats

- Written by the game's publisher. The paper does not say that the feature is open to everyone.
- The user study has 24 regular players who already knew the system.
- The two stages are listed at 470 ms and 363 ms, more than the 613 ms total. The paper does not explain this, nor say whether speech recognition and synthesis are included.
- The advertised 77% cost saving matches the throughput ratio (210 against 916). That is this note's reading, not a measured bill.
- Dated by arXiv version 1; version 2 was read, with its appendix.
