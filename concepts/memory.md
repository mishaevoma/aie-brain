---
type: concept
title: "Memory"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Memory

**Definition:** Knowledge an agent gains from experience and keeps across sessions as readable context. It is not weight updates and it is not the current context window.

## Why it matters

Each session starts blank. Memory is how an agent stops repeating a mistake, and it is the form of "learning" you can add without training a model. On Anthropic's CL-Bench 1.0, a task with fresh sessions and a memory folder, its recent models improved sharply: Opus 5.5 went from 0.655 to 0.838 mean reward. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md) · [Chase, Apr 2026](../sources/2026-04-04-chase-continual-learning-for-ai-agents.md)

## The layers

From bottom to top [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md):

1. **Transcripts**: the searchable record of what happened. Ground truth.
2. **Notes**: what the agent chose to write down.
3. **Representations**: structured artefacts built from notes and transcripts, such as a [wiki](llm-wiki.md).
4. **Injected context**: the small part loaded into every session.

**Dreaming** is an offline pass that moves information between layers: it corrects notes against transcripts, builds representations, and promotes what matters. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md) · [Chase, Apr 2026](../sources/2026-04-04-chase-continual-learning-for-ai-agents.md)

## Design choices

- **When to write**: while working (hot-path memory), or offline over recent traces. [Chase, Apr 2026](../sources/2026-04-04-chase-continual-learning-for-ai-agents.md)
- **Who decides**: the user says "remember this", or the agent decides on its own. [Chase, Apr 2026](../sources/2026-04-04-chase-continual-learning-for-ai-agents.md)
- **Scope**: one agent, one user, a team or an organisation, or several at once. [Chase, Apr 2026](../sources/2026-04-04-chase-continual-learning-for-ai-agents.md)
- **Who maintains it**: the agents that use it, or a separate curator agent on a schedule. For knowledge shared across a company, one position is that working agents only flag what is missing or wrong and the curator makes the change. See [knowledge factory](knowledge-factory.md). [Knowledge factory, Nov 2026](../sources/2026-11-21-chase-how-to-build-a-knowledge-factory.md)

## What to do

- Keep full transcripts or traces. Every kind of learning depends on a record of what the agent did, and notes need something to be checked against. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md) · [Chase, Apr 2026](../sources/2026-04-04-chase-continual-learning-for-ai-agents.md) · [Managed Agents, Apr 2026](../sources/2026-04-08-anthropic-managed-agents.md)
- Give a capable model a memory folder and say what memory is for. Do not prescribe rigid rules: a "record only failures" rule cut the benefit sharply. Older models need explicit steps instead. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md)
- Run an offline pass that checks notes against the record. One wrong note kept trapping an agent until it was corrected. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md)
- Mark notes as claims to be tested, and look at what they contain. In a long game Sonnet 3.5 wrote down what characters had said, 31 files after 14,000 steps. At the same step Opus 4.6 had 10, among them lessons from its own failures. [Harness patterns, Apr 2026](../sources/2026-04-02-anthropic-harnessing-claudes-intelligence.md) · [Vision-only Pokémon, Jul 2026](../sources/2026-07-25-hu-vision-only-pokemon-replication.md)
- Write down at once what cannot be looked up again. That is where a lost note decides success. [Harness decides success, Oct 2026](../sources/2026-10-19-lencevicius-harness-decides-success.md)
- Keep the always-loaded layer to a short index. Preloaded notes cost tokens and spread their errors. Claude Code loads only the first 200 lines or 25 KB of its memory index. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md)
- Select what to recall instead of replaying the whole history. On a chat-memory benchmark, models from four vendors all answered better from the relevant parts than from the full history. The parts were picked by hand, so this is the best case for recall. [Context rot, Jul 2025](../sources/2025-07-14-chroma-context-rot.md)
- Search the original record before you build something that rewrites it into memories. With Qwen3-30B reading, plain search over the raw messages answered 78.0% of questions about the past on one benchmark, the best of six memory systems 64.0%. On a second it was 56.2% against 53.9%. With a weaker embedding model the lead on the first was gone. Written memories did better at noticing contradictions and things that were never said. [Raw history, Oct 2026](../sources/2026-10-17-zhou-explicit-memory-vs-raw-history.md)
- Show standing instructions apart from other memories, at the top of the prompt. In one test the rule was found in all 20 cases and ignored in 13. In a second run with GPT-4.1 mini, listing it separately raised success from 52.6% to 94.7%. [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md)
- Use files before a memory product. [Chase, Jun 2026](../sources/2026-06-30-chase-wiki-memory.md)
- For long tasks, have the agent keep working notes outside the window and read them back after a reset. [Context engineering, Sep 2025](../sources/2025-09-29-anthropic-context-engineering.md)
- Give each concurrent writer its own page. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md)
- Keep the canonical session log and long-term memory in storage you control, in a form another harness could read. What a provider stores or seals for you is the part you cannot take along. [Your harness, your memory, Apr 2026](../sources/2026-04-11-chase-your-harness-your-memory.md) · [Session portability, Jul 2026](../sources/2026-07-30-earendil-session-you-cannot-take-with-you.md)

## A proposed log and current view

In a follow-up to his platform blueprint, Suh proposes an append-only `memory_log.md` and a derived `memory_current.md`, maintained by dreaming agents. He calls this event sourcing. Directories scope memory to a user, organisation, conversation or client, with filesystem access control and search added as the corpus grows. This gives a concrete storage layout to evaluate, while the update and conflict-resolution rules remain unspecified. [Suh, Nov 2026](../sources/2026-11-22-suh-agent-platform-2027.md)

Suh characterizes memory as largely solved, with company-specific dreaming a possible remaining difficulty. Anthropic still lists verification frequency, representation cost and errors as open questions, and Chase describes shared knowledge filling with contradictions. This brain's reading is that simple storage helps implement memory while correctness across writers and scopes still needs evaluation. [Suh, Nov 2026](../sources/2026-11-22-suh-agent-platform-2027.md) · [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md) · [Knowledge factory, Nov 2026](../sources/2026-11-21-chase-how-to-build-a-knowledge-factory.md)

## Risks and open questions

- Memory can be poisoned: instruction files, memory files and state directories are all read back as trusted context. This is listed as an open problem. [Containing Claude, May 2026](../sources/2026-05-25-anthropic-how-we-contain-claude.md) In a test of two open-source assistants on GPT-OSS-120B, one stored 34.25% of the planted texts and later acted on 17.40% of what it had stored. The other stored 66.67% and acted on 64.70% of that. The first has the narrower rule for saving. Record where each memory came from. [Memory poisoning, Jun 2026](../sources/2026-06-03-dash-memory-poisoning.md)
- A model's judgement of what is worth keeping has improved a great deal. An older Claude model, Sonnet 3.7, accumulated 413 files and spent its steps on upkeep, where a recent one, Claude Fable 5, kept 10 small ones and got further. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md)
- The figures on writing notes were measured on Anthropic's models, on tasks Anthropic chose. In those tests the newest models wrote useful notes unaided, and an older one gained little until it was given explicit steps. How well another vendor's models judge what to keep is not measured there, so test the model you run. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md)
- Still open: whether to write during the task or afterwards, how often to re-verify, and what maintaining representations costs in tokens and errors. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md)
- The same author who listed writing during the task as an option in April 2026 argues in November 2026 that, for shared company knowledge, working agents should flag and a background curator should write, because agents busy with their own goals leave the store full of contradictions. No measurement is given. [Chase, Apr 2026](../sources/2026-04-04-chase-continual-learning-for-ai-agents.md) · [Knowledge factory, Nov 2026](../sources/2026-11-21-chase-how-to-build-a-knowledge-factory.md)

## Related

[Characters that remember](persistent-characters.md) · [LLM wiki](llm-wiki.md) · [Knowledge factory](knowledge-factory.md) · [Context layer](context-layer.md) · [Context engineering](context-engineering.md) · [Compounding](compounding.md) · [Managed agent runtimes](managed-agent-runtimes.md)
