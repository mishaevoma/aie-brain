---
type: concept
title: "Long-running agents"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Long-running agents

**Definition:** Agents that work for hours, or across many context windows, on one task. They need state kept outside the model and a way to tell real progress from the appearance of it.

## Why it matters

Given only a high-level goal, a strong model fails in predictable ways over long runs. It builds too much at once and runs out of context mid-feature, or a later session sees partial progress and declares the job done. [Long-running harnesses, Nov 2025](../sources/2025-11-26-anthropic-harnesses-long-running-agents.md) It also rates its own mediocre work highly, and passing tests can pass for finished work. [Harness design, Mar 2026](../sources/2026-03-24-anthropic-harness-design-long-running-apps.md) · [C compiler, Feb 2026](../sources/2026-02-05-anthropic-building-c-compiler.md)

## What to do

**Keep state on disk**

- Start with a setup session (the *initializer agent*) that writes a run script, a progress log, an initial commit and a machine-readable feature list with everything marked failing. [Long-running harnesses, Nov 2025](../sources/2025-11-26-anthropic-harnesses-long-running-agents.md)
- Let the agent change only the pass/fail field of each item, never rewrite the list or the tests. [Long-running harnesses, Nov 2025](../sources/2025-11-26-anthropic-harnesses-long-running-agents.md)
- Open every session the same way: read the log and history, pick the next failing item, start the app, run a smoke test. Close it with a commit and a progress note. [Long-running harnesses, Nov 2025](../sources/2025-11-26-anthropic-harnesses-long-running-agents.md)
- Write for a reader with no memory: progress files, terse console output with detail in logs, one-line errors that can be searched. [C compiler, Feb 2026](../sources/2026-02-05-anthropic-building-c-compiler.md)

**Check the real thing**

- Count something as done only after exercising it like a user, through the running interface. [Long-running harnesses, Nov 2025](../sources/2025-11-26-anthropic-harnesses-long-running-agents.md)
- Use a separate, sceptical evaluator, agree on "done" with it before each stage (a *sprint contract*), and calibrate it with scored examples. Out of the box a model is a lenient tester. [Harness design, Mar 2026](../sources/2026-03-24-anthropic-harness-design-long-running-apps.md)
- Give agents a fast test mode. They have no sense of time, so offer a sampled run (1% or 10% of the tests) for quick feedback. [C compiler, Feb 2026](../sources/2026-02-05-anthropic-building-c-compiler.md)

**Build for interruption**

- Keep the full session log outside both the context window and the sandbox, make the loop stateless, and resume from the log. [Managed Agents, Apr 2026](../sources/2026-04-08-anthropic-managed-agents.md)
- Make waiting an ordinary state. Give the model outputs for asking a person and for declaring itself done, store the run as one serialisable thread of events, and resume it from a webhook when the answer comes. [12-Factor Agents, Mar 2025](../sources/2025-03-30-humanlayer-12-factor-agents.md)
- Treat sandboxes as disposable. A dead container should be a tool error the agent can work around. [Managed Agents, Apr 2026](../sources/2026-04-08-anthropic-managed-agents.md) Two vendors disagree and keep a durable machine that is snapshotted and woken. [Code And Let Live, Jan 2026](../sources/2026-01-09-fly-code-and-let-live.md) · [Cognition, Apr 2026](../sources/2026-04-23-cognition-what-we-learned-building-cloud-agents.md)
- Do not keep a process alive through a long wait. Start the outside job, store its id, release the compute and resume when the result or the person's answer arrives. [Project Think, Apr 2026](../sources/2026-04-15-cloudflare-project-think.md) · [Building LangGraph, Sep 2025](../sources/2025-09-04-langchain-building-langgraph.md)
- Cap loops: stop after repeated identical calls, and hand back to a person after a set number of denials. [Loams, Oct 2026](../sources/2026-10-18-loams-coding-agent-harnesses.md) · [Auto mode, Mar 2026](../sources/2026-03-25-anthropic-claude-code-auto-mode.md)

**Lessons from agents that play games**

Most of these come from agents that play video games, some of them over thousands of steps. The first comes from an artificial test. Most of the games wait while the model thinks, so they teach what a harness should keep, not how fast it must be.

- Ask of every fact whether it can be looked up again. With old turns cut off, gpt-6-luna was right in 15 of 200 episodes when a fact was gone for good, and in all 200 when it could look it up. Write down at once what will not be shown twice. [Harness decides success, Oct 2026](../sources/2026-10-19-lencevicius-harness-decides-success.md)
- Summarise old turns, do not drop them. On four puzzle games Gemini 3.8 Flash scored 63.08 with summaries and 9.24 without, both told to take notes. Compare policies in money too: for gpt-6-luna dropping used fewer tokens than keeping everything and cost 2.9 to 4.0 times as much, because it broke the prompt cache. [Harness decides success, Oct 2026](../sources/2026-10-19-lencevicius-harness-decides-success.md)
- Keep the raw record outside the context, with a tool to look again. On puzzle games without instructions this step raised GPT-5.6 Sol's score from 70.05 to 94.10 out of 100, in a comparison without repeats. [VISTA, Oct 2026](../sources/2026-10-01-han-vista-visual-harness.md)
- Tell the agent that its own notes are claims to test. A small local model wrote that all movement failed and believed it for more than 1,800 turns. [Vision-only Pokémon, Jul 2026](../sources/2026-07-25-hu-vision-only-pokemon-replication.md)
- Let code list what is unexplored and can be reached, because a model judges badly whether it is stuck. In one Pokémon run the list helped only once the prompt put exploring above the main goal. That made the agent explore compulsively, and a looser rule later worked as well. [Gemini Plays Pokémon, Aug 2025](../sources/2025-08-13-zhang-making-of-gemini-plays-pokemon.md)
- Give a search problem to a helper with a clean context, or to an ordinary algorithm. A helper that saw only the map and the rules for its tiles solved at the first attempt a maze that had held up the main agent for days. [Gemini Plays Pokémon, Aug 2025](../sources/2025-08-13-zhang-making-of-gemini-plays-pokemon.md)
- Expect errors and plan for recovery. In successful runs of a factory game 56% of steps raised an error, and typed messages let the agent carry on. [Factorio, Mar 2025](../sources/2025-03-06-hopkins-factorio-learning-environment.md)

How a run is recorded and resumed, and what each way of doing it costs, is on [durable execution](durable-execution.md). Where the loop and its sandboxes run is on [agent platforms](agent-platforms.md).

## Scaffolding expires

- Per-feature chunking and context resets (a fresh agent plus a written handoff) were needed for one model generation, partly to counter context anxiety, and were removed for the next. A planner and a final evaluation pass stayed. [Long-running harnesses, Nov 2025](../sources/2025-11-26-anthropic-harnesses-long-running-agents.md) · [Harness design, Mar 2026](../sources/2026-03-24-anthropic-harness-design-long-running-apps.md) · [Managed Agents, Apr 2026](../sources/2026-04-08-anthropic-managed-agents.md)
- A game needed resets too. A summary and a fresh context every 100 turns ended the loops of Gemini 2.5 Pro, which set in above roughly 100,000 tokens. Whether later models still need them there was not tested. [Gemini Plays Pokémon, Aug 2025](../sources/2025-08-13-zhang-making-of-gemini-plays-pokemon.md) In one of Anthropic's own agents such resets had become dead weight by Opus 4.5. [Harness patterns, Apr 2026](../sources/2026-04-02-anthropic-harnessing-claudes-intelligence.md)
- An evaluator earns its cost only when the task is beyond what the model does reliably alone. [Harness design, Mar 2026](../sources/2026-03-24-anthropic-harness-design-long-running-apps.md)
- So at each model release, remove one piece of scaffolding at a time and keep what still carries load. [Harness design, Mar 2026](../sources/2026-03-24-anthropic-harness-design-long-running-apps.md)

## What it costs

- One game-maker build took 20 minutes and $9 solo and did not work at its core. With a planner, generator and evaluator it took 6 hours and $200 and did. [Harness design, Mar 2026](../sources/2026-03-24-anthropic-harness-design-long-running-apps.md)
- A compiler built by 16 parallel agents took nearly 2,000 sessions and just under $20,000. [C compiler, Feb 2026](../sources/2026-02-05-anthropic-building-c-compiler.md)

## Related

[Harness](harness.md) · [Showing a world to a model](world-perception.md) · [Verification](verification.md) · [Context engineering](context-engineering.md) · [Multi-agent systems](multi-agent-systems.md) · [Durable execution](durable-execution.md) · [Agent platforms](agent-platforms.md) · [Background agents](background-agents.md) · [Running agents in production](production-operations.md)
