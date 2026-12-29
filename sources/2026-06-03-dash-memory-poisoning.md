---
type: source
title: "From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents"
author: "Pritam Dash, Tongyu Ge, Aditi Jain, Tanmay Shah, Zhiwei Shang"
publisher: "Huawei Canada and University of Waterloo; workshop at ICML 2026; arXiv"
url: https://arxiv.org/abs/2606.04329
published: 2026-06-03
ingested: 2026-12-29
kind: paper
read: partial
concepts: [memory, persistent-characters]
---

# From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents

**In one line:** Text that an agent merely reads can end up in its long-term memory and steer it in later sessions, and the agent that remembers more eagerly is the easier one to poison.

## What it says

- **Test.** 3,240 attacks hidden in web pages, mails, files and tool results, against two open-source personal agents, OpenClaw and Hermes, both on GPT-OSS-120B.
- **Two steps are counted.** Was the planted text written to memory? Did it change what the agent did in a later session?
- **Results.** OpenClaw stored 34.25% and acted on 17.40% of those. Hermes stored 66.67% and acted on 64.70%. The average over both is 50.46% and 41.05%.
- **Why the difference.** Hermes has a broader rule for what to keep, compresses its history sooner, and loads its memory into every session. OpenClaw looks things up only when it decides to.
- **Four ways in.** A direct "remember this", a standing rule to save what seems relevant, the summary made when the context is full, and turning a finished task into a reusable skill. A poisoned skill can be reinforced each time it runs.
- **Repetition works.** Saying the same thing in several places makes a summary keep it.
- **Filters miss the quiet ones.** The best injection detector caught 84.44% of attacks with an open command and 42.50% of those that read like ordinary facts.

## What to do with it

- Defend the moment of writing, not only the input: say narrowly what may be stored, about what and from whom.
- Record where each memory came from. Rank down or isolate what comes from strangers.
- Keep trusted and untrusted text apart when you compress history.
- Load memories on demand or check them first. Do not load everything into every session.
- Treat a skill written from experience as code that needs review.

## Terms

- **memory poisoning** — planting content that is stored and later treated as the agent's own knowledge.

## Caveats

- One model, two agents, default settings. A model judged both steps, checked by people on a sample.
- In part of the cases the text was handed to the agent directly and labelled as external.
- Several users who share one store were excluded on purpose, and that is the case of a character in a shared world. Expect it to be harder.
- Read in version 2 (18 June 2026): main text, not the appendices. Dated by arXiv version 1.
