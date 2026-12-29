---
type: source
title: "GroupGPT: A Token-efficient and Privacy-preserving Agentic Framework for Multi-User Chat Assistant"
author: "Zhuokang Shen, Yifan Wang, Hanyu Chen, Yunhang Shen, Wenxuan Huang, Gaoqi He, Jiao Xie, Rongrong Ji, Shaohui Lin"
publisher: "East China Normal University, Xiamen University and University of Nottingham Ningbo; arXiv"
url: https://arxiv.org/abs/2603.01059
published: 2026-03-01
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation]
---

# GroupGPT: A Token-efficient and Privacy-preserving Agentic Framework for Multi-User Chat Assistant

**In one line:** In a group chat, let a small tuned model read every message and say "stay silent" or name a reason to speak, and call the large model only in the second case.

## What it says

- **Design** [demo]. An intervention judge (Qwen-3-4B, tuned with LoRA) reads the last 20 messages after every new one. It answers "stay silent" or one of five reasons, such as emotional support or fact correction. Only then does GPT-4o write, with 50 messages of history and a count of who has spoken how much in the last window.
- **Privacy.** Beside the judge a 3B model rewrites personal details before anything goes to the cloud.
- **Test data.** 2,500 segments from nearly 50 real group chats, collected with consent. GPT-4o proposed the labels, and three people corrected the 500 test cases.
- **When to speak.** The tuned 4B model was right in 83.40% of cases, human evaluators in 86.42%. Prompted large models reached 58.02% (GPT-4o) to 73.66% (Gemini 2.5 Pro), and random guessing 59.26%.
- **Why to speak** is the easy half. There GPT-4o reached 87.16% against 88.59% for people.
- **Bigger was not better.** The tuned 8B version of the same model fell to 53.80%.
- **Cost.** For a chat with 1,500 messages a day the authors project 0.66 billion input tokens a year, against about 2 billion when the large model reads everything.
- **Reply time.** The full design took 4.36 s from a message to the answer, the large model alone 1.42 s.
- **What people noticed.** Without the judge, 30 participants rated its timing 3.11 of 5, and 4.38 with it. Rewriting personal details lowered the average rating slightly, 4.57 against 4.64.

## What to do with it

- Put a cheap gate in front of the writer, and make silence one of its answers.
- Let the gate name its reason and hand that reason to the writer.
- Give the writer a longer history than the gate.
- Tune the gate on your own chats. Whoever labels them decides how talkative the agent becomes.

## Terms

- **intervention judge** — the small model that decides whether, and why, the agent should enter a conversation.

## Caveats

- The labels favour speaking up on purpose, so that chances are not missed. A large model that holds back is therefore marked wrong. A [study from the same month](2026-03-12-bhagtani-speak-or-stay-silent.md) with other labels finds that prompted models talk too much.
- The text says that no large model exceeded 67% on timing. The table shows 73.66% for one of them.
- Text chat only. Several agents in one chat were not tried.
- Reply quality (4.72 of 5) was scored by GPT-4.
- Dated by arXiv version 1; version 3 (9 April 2026) was read.
