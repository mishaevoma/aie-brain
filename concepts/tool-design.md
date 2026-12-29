---
type: concept
title: "Tool design"
updated: 2026-12-29
reviewed: 2026-11-17
status: settled
---

# Tool design

**Definition:** Designing the functions an agent can call (names, descriptions, parameters, outputs and errors) for a caller that is a model, not a program. Also called the agent-computer interface (ACI).

## Why it matters

An agent may call a tool, skip it or misuse it, and it decides from the description alone. Small wording changes in tool descriptions have moved benchmark results, and most of the design effort in an early state-of-the-art coding agent went into its tool interfaces. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md) · [SWE-bench scaffold, Jan 2025](../sources/2025-01-06-anthropic-swe-bench-sonnet.md)

## What to do

**Shape**

- Offer fewer, higher-level tools built around tasks, not thin wrappers over API endpoints. Prefer `search_contacts` to `list_contacts`. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md)
- Give each tool a distinct purpose. If an engineer could not say which tool applies, the agent cannot either. [Context engineering, Sep 2025](../sources/2025-09-29-anthropic-context-engineering.md)
- Group tools under shared prefixes by service or resource, and test which naming form your model handles best. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md)
- Treat a tool call as a proposal. The model emits structured output, and your code decides whether and how to act on it. [12-Factor Agents, Mar 2025](../sources/2025-03-30-humanlayer-12-factor-agents.md)
- Mark each tool as a read-only action or a write action. The write actions are where approval has to be decided. See [permissions and sandboxing](sandboxing-and-permissions.md). [Huyen, Jan 2025](../sources/2025-01-07-huyen-agents.md)

**Choosing the set**

- Settle the tool set by experiment. More tools give more capability and are harder to use well. Remove one tool at a time, and drop any that the results do not miss. [Huyen, Jan 2025](../sources/2025-01-07-huyen-agents.md)
- Log every tool call with its parameters and output, and watch which tools are called and in what order. Tools that usually run together are candidates to merge. A tool the agent keeps misusing is a candidate to replace. [Huyen, Jan 2025](../sources/2025-01-07-huyen-agents.md)

**Inputs**

- Write descriptions as you would brief a new hire: formats, jargon, how resources relate. Use unambiguous parameter names such as `user_id`. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md) · [Building effective agents, Dec 2024](../sources/2024-12-19-anthropic-building-effective-agents.md)
- Make mistakes hard to make (poka-yoke). Requiring absolute paths ended a whole class of errors. [Building effective agents, Dec 2024](../sources/2024-12-19-anthropic-building-effective-agents.md) · [SWE-bench scaffold, Jan 2025](../sources/2025-01-06-anthropic-swe-bench-sonnet.md)
- Check the arguments yourself. A function-calling API can guarantee that the function exists, not that the parameter values are right. [Huyen, Jan 2025](../sources/2025-01-07-huyen-agents.md)
- Keep "none of these" as a legal answer and test it. In a home-automation system Gemma4 E2B acted on 87.2% of requests for a device that did not exist, while Qwen3.5 4B did nothing on 72.7% of valid ones. Report both failures, over-actuation and needless refusal, as a pair, and check the target in code. [Model per call, Oct 2026](../sources/2026-10-06-kasnesis-not-every-call-needs-frontier.md)
- Make an empty or missing filter an error, never "everything", and return how many objects a bulk call will touch. At Cloudflare a clean-up job that named a flag without a value got the whole list back, and withdrew about 1,100 address ranges of customers. [Empty filter, Feb 2026](../sources/2026-02-21-cloudflare-empty-filter-prefix-outage.md)
- Do not take a valid call for a right one. Qwen2.5-1.5B got 91.5% of calendar calls right when the format was only requested and 48.0% when it was enforced, and every call was valid. SmolLM2-1.7B gained from enforcement, so test your own model. Give small models few fields, and let code supply ids, durations and positions. [Constraint tax, May 2026](../sources/2026-05-20-ray-constraint-tax.md)
- Let the model name a target by its label, not by its position. On pictures from one puzzle game, Claude Sonnet 4.6, Gemini 3 Flash and GPT-5.2 chose the right label in 80.4% to 83.9% of cases and the right pixel in 4.5% to 68.8%. When a request fits several targets, have the tool ask which one is meant. [GPTNT, Jun 2026](../sources/2026-06-26-parekh-gptnt.md)
- Add one to five realistic example calls for conventions a schema cannot express. In Anthropic's internal tests this raised accuracy on complex parameters from 72% to 90%. [Advanced tool use, Nov 2025](../sources/2025-11-24-anthropic-advanced-tool-use.md)

**Outputs**

- Return what the model can use: readable names over opaque identifiers, and a concise or detailed mode. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md)
- Paginate, filter and truncate by default, and say how to narrow the request when output is cut. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md)
- Make errors and denials say what to do next. A refusal the model can read lets it find another route. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md) · [Loams, Oct 2026](../sources/2026-10-18-loams-coding-agent-harnesses.md) · [Auto mode, Mar 2026](../sources/2026-03-25-anthropic-claude-code-auto-mode.md)
- Fail loudly on a malformed call, and stop repeats in code. An agent sent the same broken call 842 times, about 3.5 hours, because the harness ignored it without an error. [Continual Harness, May 2026](../sources/2026-05-11-karten-continual-harness.md)
- When an action takes effect later, answer that it was accepted and report the outcome as its own event, tied to the request. One game's guide warns agents not to take "accepted" for "done". [StarCraft II protocol, Nov 2017](../sources/2017-11-13-blizzard-sc2-api-protocol.md) · [Agentic Kingdoms, Dec 2026](../sources/2026-12-12-agentickingdoms-ai-player-guide.md)
- Give a refusal a stable code, a sentence and the amount that is missing, so that code can branch on it and a model can plan with it. [Agentic Kingdoms, Dec 2026](../sources/2026-12-12-agentickingdoms-ai-player-guide.md)

**File edits**

- Use exact string replacement that must match once, with enough surrounding context to anchor it. Avoid line numbers. Return a readable failure so the model can retry. [SWE-bench scaffold, Jan 2025](../sources/2025-01-06-anthropic-swe-bench-sonnet.md) · [Loams, Oct 2026](../sources/2026-10-18-loams-coding-agent-harnesses.md)

**Large tool sets and large data**

- Count your tools. Choosing among them gets harder as the number grows, and sooner on small models, so pick a tool loadout per task. In one paper DeepSeek-v3 needed its tools narrowed above 30 and almost always failed beyond 100. In another, Llama 3.1 8b failed a benchmark with 46 tools and passed with 19. [How to fix your context, Jun 2025](../sources/2025-06-26-breunig-how-to-fix-your-context.md)
- Use deferred tool loading once definitions pass about 10K tokens: the model searches for tools and loads only the ones it needs. The threshold is Anthropic's guidance for its own tool-search feature. [Advanced tool use, Nov 2025](../sources/2025-11-24-anthropic-advanced-tool-use.md)
- Do not have a model copy long text exactly. Pass it by reference or move it in code. In one test of copying, fidelity fell as the text grew in every model scored. [Context rot, Jul 2025](../sources/2025-07-14-chroma-context-rot.md)
- Use programmatic tool calling when results are bulky or calls depend on each other: the model calls tools from code and returns aggregates. [Advanced tool use, Nov 2025](../sources/2025-11-24-anthropic-advanced-tool-use.md) · [Code execution with MCP, Nov 2025](../sources/2025-11-04-anthropic-code-execution-with-mcp.md)

**Improving tools**

- Evaluate tools with realistic tasks that take many calls, and keep a held-out set. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md)
- Have an agent read the transcripts and rewrite the tools. Tools optimised this way beat hand-written ones internally, and a tool-testing agent cut later task time by 40%. [Writing tools for agents, Sep 2025](../sources/2025-09-11-anthropic-writing-tools-for-agents.md) · [Multi-agent research system, Jun 2025](../sources/2025-06-13-anthropic-multi-agent-research-system.md)

## What changed

A dedicated no-op "think" tool helped in policy-heavy tool use in early 2025. Since December 2025 the recommendation is to use extended thinking instead. [Think tool, Mar 2025](../sources/2025-03-20-anthropic-think-tool.md)

## Related

[MCP](mcp.md) · [Context engineering](context-engineering.md) · [Evals](evals.md) · [Agents and workflows](agents-and-workflows.md) · [Worlds open to agents](worlds-open-to-agents.md) · [Showing a world to a model](world-perception.md)
