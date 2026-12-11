---
type: source
title: "Memory"
author: "LangChain"
publisher: "LangChain Docs"
url: https://docs.langchain.com/oss/javascript/deepagents/memory
published: 2026-12-01
ingested: 2026-12-11
kind: docs
read: full
concepts: [agent-filesystems, memory]
---

# Memory

**In one line:** Long-term memory in LangChain Deep Agents is a set of files the agent reads and edits like any other, so the design questions are where those files live, who can see them, who may write them and when.

## What it says

- **Mechanism.** Memory files are named when the agent is created. They are loaded into the system prompt at start or read on demand; skills, for example, show only their descriptions until a task needs one. The agent changes memory with its ordinary edit tool, during the conversation by default. A [backend](2026-12-09-langchain-deep-agents-backends.md) decides where the files are stored.
- **Scopes.**
  - Agent-scoped memory is shared by every user of an assistant and lets it build up a persona and expertise.
  - User-scoped memory is kept per user.
  - Organisation memory holds shared policy. It is usually read-only and filled by application code, because a writable shared file lets one conversation plant instructions that every other conversation reads.
- **Dimensions to decide:** how long memory lasts, what kind it is (episodic, procedural or semantic), its scope, when it is updated, how it is retrieved, and whether the agent may write it.
- **Episodic memory** comes from the stored conversation threads plus a tool that searches them.
- **Background consolidation**, which the page also calls sleep time compute: a second agent reads recent conversations on a cron schedule and merges facts into memory.
  - Hot-path writes are available at once but add latency and split the agent's attention. Background writes add no latency but need a second agent and appear only in the next conversation.
  - The page calls the hot path enough for most applications.
  - The schedule must match the window the consolidation agent reads (every 6 hours in its example), or conversations are skipped or processed twice.
- **Guidance:** default to user scope, keep shared memory read-only, and require a person's approval before the agent writes to sensitive shared paths, enforced with permission rules or backend hooks.
- **Concurrent writes.** Two threads writing the same file means the last write wins. That is rare for user memory. For agent or organisation memory the page suggests serialising writes through consolidation, or one file per topic. It adds that the model usually recovers from a failed write, so one lost write is "not catastrophic".
- Every memory write shows up as a tool call in tracing, which serves as the audit trail.

## What to do with it

- Give each memory file a scope, defaulting to the user, and make anything shared read-only to the agent.
- If shared memory must be writable, send the writes through a consolidation job or an approval step.
- Match a consolidation job's schedule to the window it reads.
- Split memory into files by topic so that concurrent writers touch different files.

## Terms

- **Sleep time compute** — consolidating memories in the background between conversations.
- **Organisation memory** — memory shared by all users and agents of an organisation, usually read-only.

## Caveats

- Framework documentation, undated in the text. The date above is the page's last-modified date. LangSmith features (cron jobs, tracing, Context Hub) are woven through it.
- "Not catastrophic" is asserted without a measurement. Anthropic measured fact loss when agents wrote to one shared table: see [The components of agent memory](2026-11-06-anthropic-components-of-agent-memory.md).
