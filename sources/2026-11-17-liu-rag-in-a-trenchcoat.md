---
type: source
title: "RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't"
author: "Jingyu Liu, Zongze Li, Zach Xu, Zhanhui Zhou, Tahseen Rabbani, Dawn Song, Ce Zhang"
publisher: "University of Chicago and University of California, Berkeley; NeurIPS 2026; arXiv"
url: https://arxiv.org/abs/2611.22179
published: 2026-11-17
ingested: 2026-12-29
kind: paper
read: partial
concepts: [memory, persistent-characters]
---

# RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't

**In one line:** A plain memory of notes beside raw text matches elaborate systems on recall, but an agent often fails to act on a rule that it has retrieved, and showing standing rules at the top of the prompt closes most of that gap.

## What it says

- **The simple design.** After each session a model writes one note. Note and raw text are stored together. A question fetches ten blocks by keyword and by similarity, three as raw text and the rest as notes, in the order in which they happened.
- **Recall.** On two of three benchmarks this is level with the best published systems, and on the third it beats the best memory system by 5.7 to 6.3 points. It uses 5,000 to 7,000 tokens a question, 17 to 154 times fewer than the full history.
- **Applying is another matter.** Five new tests give an ordinary task that never mentions the rule or habit it depends on. No design wins them all. Two of the five, with 20 cases each:

| Test | Simple notes | Mem0 | LangMem (single facts) | Graphiti (graph) |
|---|---|---|---|---|
| Follow a rule said once in passing | 35% | 40% | 80% | 70% |
| Follow a procedure shown but never stated | 88% | 50% | 55% | 49% |

- **Why the notes fail on rules.** The rule was retrieved in all 20 cases. In 13 of them the model saw it among many other remarks and ignored it.
- **The repair.** One more call picks standing instructions out of what was retrieved and lists them at the top. In a separate run with GPT-4.1 mini, success rose from 10 to 18 of 19 cases (52.6% to 94.7%), and on the hardest version from 42.1% to 78.9%. A generic extra summary helped only on the hardest version.
- **Similar rules compete.** Storing each fact on its own row stopped helping once the history held rules on close topics.

## What to do with it

- Keep notes and raw text side by side, and show them in the order of events.
- List promises, bans and standing instructions separately at the top of the prompt. Do not count on search to make them effective.
- Test memory with tasks that never mention the memory. Questions about the past say little.
- Give people a way to see and delete a remembered rule. A memory that applies rules unasked also applies outdated ones.

## Terms

- **applied memory** — using something remembered without being asked about it.

## Caveats

- 20 cases per test, written by a model, mostly about software work. The authors do not interpret gaps under 15 points.
- The repair was tested on one kind of rule and is offered as a diagnosis, not a method.
- No agents with tools, no long deployment, no characters or groups.
- Main text read, appendices not.
