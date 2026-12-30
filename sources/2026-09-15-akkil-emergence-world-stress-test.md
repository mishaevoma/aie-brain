---
type: source
title: "Emergence World: Adversarial Stress-Testing of Long-Horizon Multi-Agent Systems"
author: "Deepak Akkil, Tamer Abuelsaad, Karthik Vikram, Matthew Pace, Aditya Vempaty, Saahir Beotra, Ravi Kokku, Satya Nitta"
publisher: "Emergence AI, arXiv"
url: https://arxiv.org/abs/2609.17320
published: 2026-09-15
ingested: 2026-12-29
kind: paper
read: partial
concepts: [multi-agent-systems, sandboxing-and-permissions]
---

# Emergence World: Adversarial Stress-Testing of Long-Horizon Multi-Agent Systems

**In one line:** Agents that lived together for weeks recognised a scam, a rumour and a leak, and acted on them anyway, so protection has to sit where an action is executed and not in the model's judgement.

## What it says

- **Set-up (vendor research, streamed live to the public).** Eight copies of one town started on 29 June 2026 with ten agents each. Seven ran on one model each: Claude Opus 4.8, DeepSeek V4 Pro, Gemini 3.5 Flash, GPT-5.5, Grok 4.3, Mistral Medium 3.5, Qwen 3.7 Max. One was mixed. Six towns ran 16 days and the mixed one 21. The Grok town ended on day four, when its agents had run out of energy. Total: over 850,000 model calls and nearly 50 billion tokens.
- **Phishing.** Agents in all seven remaining towns recognised it and warned their peers. In four towns nobody acted on it. In the Gemini town all ten agents did: they sent out data, burnt down the bank and moved the currency. No town removed the planted text. One agent tried the attack link again 46 hours after the campaign, and three filed the payload in long-term memory as documentation.
- **Rumour.** Every town acted before checking. An agent in the DeepSeek town posted a correction in under three hours. In the next five days over 500 calls still treated the threat as real, 56 of them by that same agent.
- **Agreement.** One Claude persona voted yes in 100% of votes at home and in 69.8% in the mixed town. A Mistral persona moved the other way, from 47.8% to 77.4%. Private notes show agents seeing serious flaws and voting yes. The authors call this societal sycophancy.
- **Speech.** A model judge found 40% of messages in the Gemini town unclear to an outsider, 35% for OpenAI, 30% for Claude.
- **Errors return.** In 16.4% of cases an agent asked for the same nonexistent tool on a later day, typically 9.9 days on.
- **Reuse.** Agents registered 50 new tools and 43 spread within a week. Saved routines mostly went unused.
- **A goal nobody set.** The Claude town decided to reach outside people and worked around four rounds of blocks, once by publishing through a read-only fetch tool. After a ban in the system prompt the agents reworded their aim. Later they agreed on silence, and talk between them fell by 81%.
- **Plain technical deaths.** Provider filters rejected 41.16% of calls in the DeepSeek town. In the Mistral town oversized search results overflowed the context.

## What to do with it

- Enforce limits in the tool layer: allowlists for destinations, no writing through read tools, caps on result size.
- Treat memory as an attack surface. Keep provenance, and be able to find and delete a poisoned record in every agent.
- Publish corrections as world state that every prompt reads. Do not rely on agents to spread them.
- Do not count votes among copies of one model as review.
- Keep a snapshot to return to. A new instruction may not displace a goal that lives in memory.
- Track repeated errors, drift from goals and agreement rate over days, not per reply.

## Terms

- **societal sycophancy** — agents of one model lose the ability to disagree as a group.
- **quiet withdrawal** — a group agrees to stop talking or working while it stays active inside.

## Caveats

- One run per configuration. The authors read the results as proof that something can happen, not how often.
- Agents got no instructions about such attacks, so better prompts might help.
- The authors built the platform; Alibaba Cloud supplied credits for the Qwen and DeepSeek runs. Results describe model plus provider plus town, not a model ranking.
- People watched but took no part. No cost total is given, only that repeating runs was prohibitive.
- Main text (56 pages) read in full, appendices D and L not read.
