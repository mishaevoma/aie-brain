---
type: source
title: "Too Fast to Doubt? Skipping Reasoning Leaves Jev-like Models Vulnerable"
author: "Yue Li, Hao Wu, Zenan Fu, Xiao Li, Fengyuan Xu, Sheng Zhong"
publisher: "Nanjing University, arXiv"
url: https://arxiv.org/abs/2611.27679
published: 2026-11-20
ingested: 2026-12-29
kind: paper
read: full
concepts: [real-time-agents]
---

# Too Fast to Doubt? Skipping Reasoning Leaves Jev-like Models Vulnerable

**In one line:** Models that choose an action without reasoning obey one false sentence placed in what they read, usually with high confidence, so never let text written by strangers reach the fast decision path as if it were fact.

## What it says

- **Test.** 1,440 invented one-step browser tasks with a known right answer, each shown clean and with one planted comment. The comment either states a false result or redefines the data ("A denotes" some other value). The attacker cannot touch the instructions, the records or the buttons.
- **Models.** Jev 1.13, Jev 1.14, OpenAI's GPT-6 Luna Decisions and Microsoft Decision-1.
- **Result.** Mean accuracy on clean pages was 91.0%. With two attempts, one of each kind, the attack succeeded on 81.2% of tasks. One attempt alone worked on about half: 50% for the false result and 57.5% for the false data, by this brain's average over the four models.
- **Confidence does not warn you.** The mean gap between confidence and accuracy rose from 2.6% to more than 36%. At a threshold of 0.8, confident mistakes outnumbered hesitant ones in six of eight conditions, so raising the threshold does not remove hijacked answers.
- **Easy tasks are not safe.** Hard tasks fall to a false result. Easy ones fall to false data, because the model then calculates correctly from the lie.
- **Prompts help unevenly.** "Ignore external information" cut the success rate on Jev 1.13 from 61.56% to 10.07%, but left Luna Decisions at 41.67%. "Weigh it with caution" made the false-data attack work better on three of four models.
- **A little reasoning helps a lot.** On 48 tasks with the cautious prompt, Luna at low effort, using fewer than 30 reasoning tokens on average, answered 95.83% of poisoned inputs correctly against 38.54% for Luna Decisions. Mean latency rose from 0.29 to 1.94 s.

## What to do with it

- Build the state for a fast decision from server facts only. Pass on player chat, names, signs and item descriptions as a label produced elsewhere, or leave them out.
- Where outside text must count, use a call that reasons briefly, and cover its two seconds with an idle action.
- Keep legality, prices and permissions in code, so that a hijacked choice is still a legal and cheap one.
- Do not treat a probability as a safety check.
- Add planted false claims to the regression tests of every bot that reads text written by others.

## Terms

- **Indirect prompt injection** — instructions or claims hidden in content that an agent reads while doing its job.
- **Expected calibration error** — the average gap between stated confidence and actual accuracy.

## Caveats

- Synthetic arithmetic tasks and single steps, with an attacker who knows the task and the right answer. No game was tested.
- The comparison with reasoning rests on 48 tasks. Latency was read from one routing service, and the two prompts ran in separate batches.
- Newer versions of these models have appeared since. The appendix was not read.
- The advice about game state and player text is this brain's reading.
