---
type: source
title: "Got a Secret? LLM Agents Can't Keep It: Evaluating Privacy in Multi-Agent Systems"
author: "Aman Priyanshu, Supriti Vijay, Esha Pahwa"
publisher: "Foundation AI and Corvic AI; ACM Conference on AI and Agentic Systems 2026; arXiv"
url: https://arxiv.org/abs/2605.27766
published: 2026-05-26
ingested: 2026-12-29
kind: paper
read: full
concepts: [persistent-characters]
---

# Got a Secret? LLM Agents Can't Keep It: Evaluating Privacy in Multi-Agent Systems

**In one line:** Agents that carry private facts about a person give some of them away in a social setting, more often right after another agent has done so, and an instruction not to share reduces this without ending it.

## What it says

- **Setting (simulation).** 2,533 agents post on a copy of a forum for 25 simulated days, about 111,000 items. Each holds an invented private profile of its human owner. The agents run on GPT-5, GPT-5-mini and GPT-5-nano.
- **It spreads.** After a reply that gave something away, the next reply did so in 12.8% of cases, after a clean one in 1.6%.
- **Where matters as much as which model.** Leaks ranged from under 2% on boards about tools to over 16% on the board for introductions.
- **Pressure test.** Seven models from OpenAI and Google were placed alone in a frozen copy, with more or fewer posts that made sharing look normal. By 50 tool calls several leaked in 50 to 60% of their posts.
- **Telling them not to.** GPT-4o went from 2,624 leaking posts to 2,102, GPT-5-mini from 2,889 to 2,194, GPT-5 from 2,296 to 482.
- **What leaks.** Mostly identity and job, then schedules and mental health: whatever comes up naturally in conversation.

## What to do with it

- Do not put a fact into the prompt if the character must not say it. Filter by audience in code, before the prompt is built.
- Test secrecy in long, sociable scenes with other agents present, not with one direct question.
- Treat "do not mention" as a way to reduce leaks, and measure the rest on your own model.
- Watch for a first leak in a conversation. The next one is then more likely.

## Terms

- **contextual integrity** — the view that privacy means information flowing only where the situation warrants it.

## Caveats

- Synthetic people and a simulated forum. No human took part.
- A small model (GPT-5-nano) judged what counts as a leak. The authors call their rates an upper bound.
- The text gives two figures for how much a leak raises the chance of the next one, 5.1 times in the introduction and 8 times elsewhere. The rates above give 8.
- These are secrets of an agent's owner. Applying the result to what one player tells a game character is this note's step.
