---
type: concept
title: "Agent filesystems"
updated: 2026-12-11
reviewed: 2026-12-11
status: evolving
---

# Agent filesystems

**Definition:** The directory tree an agent can list, read, search and sometimes write, whatever stands behind it. A *virtual filesystem* answers those calls from something other than a local disk: memory, a database, a search index or object storage. A *workspace* is the tree an agent is given for its work, often with runtimes that can run commands against it.

## Why it matters

Agents are already good with files and shell commands, so a tree of files needs little explaining, and it is also where agents keep notes, memory and results. [bash-tool, Jan 2026](../sources/2026-01-07-vercel-introducing-bash-tool.md) · [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md) What stands behind the tree decides what a session costs to start, who sees what, what survives a crash and whether a change can be undone. A sandbox with a real disk is the most capable answer and the heaviest: Mintlify measured its documentation assistant at about 46 seconds (p90) to start a sandboxed session, and about 100 ms with a virtual filesystem over the search index it already ran. [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md)

## The patterns

Seven designs recur across the sources. The grouping is this brain's reading.

| Pattern | What it buys | What it costs | Seen in |
|---|---|---|---|
| **A view over an existing store**: the tree is built from an index or database the product already runs; reads become queries, writes are refused. | Instant start, nothing new to run or clean up, rights by pruning the tree per user. | Read-only. Grep must be translated into the store's queries. Access rests on metadata kept current in the store. | [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md) |
| **Mounts by path prefix**: one tree, a backend per prefix, each with its own lifetime and write rule. | Per-thread scratch, durable memory, read-only references and an output area side by side. | Rules attach per mount, while a shell walks across all of them. | [just-bash, Oct 2026](../sources/2026-10-14-vercel-just-bash.md) · [Deep Agents backends, Dec 2026](../sources/2026-12-09-langchain-deep-agents-backends.md) · [Mastra docs, Dec 2026](../sources/2026-12-11-mastra-sandboxes-and-filesystems.md) · [OpenAI Agents SDK, Apr 2026](../sources/2026-04-15-openai-next-evolution-agents-sdk.md) |
| **Memory as files under `/memories/`** | Ordinary file operations for the model; the application maps the path to storage per user or tenant and owns retention. | Path checks, size caps and expiry are the application's job. Writable shared files invite injection and lost writes. | [Memory tool, Dec 2026](../sources/2026-12-11-anthropic-memory-tool.md) · [Deep Agents memory, Dec 2026](../sources/2026-12-01-langchain-deep-agents-memory.md) |
| **A shell interpreter without a VM**: bash reimplemented in-process over a pluggable filesystem. | The shell agents know, for the price of a function call; network off unless allow-listed. | No VM boundary, only the commands it implements, WebAssembly memory not reliably capped. Binaries still need a VM. | [just-bash, Oct 2026](../sources/2026-10-14-vercel-just-bash.md) · [bash-tool, Jan 2026](../sources/2026-01-07-vercel-introducing-bash-tool.md) |
| **A database-backed filesystem**: files as rows or chunks in SQLite or Postgres. | Queryable files, an audit table, copy-on-write overlays, snapshots by copying one file; on Postgres, transactions, an operation log, savepoints and undo per agent. | A FUSE or NFS mount to set up. Young projects without performance figures. | [AgentFS, Mar 2026](../sources/2026-03-11-turso-agentfs.md) · [TigerFS, Jun 2026](../sources/2026-06-01-tigerdata-tigerfs.md) |
| **A per-agent workspace in an embedded database**, filled from object storage and git. | Files that outlive every runtime; an isolate or a container works on the same tree. | An early preview. When Think's files moved to new storage tables, existing workspaces came up empty until their files were copied over. | [Cloudflare computer, Aug 2026](../sources/2026-08-03-cloudflare-your-agent-needs-a-computer.md) · [AgentFS, Mar 2026](../sources/2026-03-11-turso-agentfs.md) |
| **Rights checked in the interface**, not by a real mount. | Per-user access in a few lines of filtering, without operating-system users or an image per customer tier. | Binds only the tools that go through the interface: a shell, custom tools or MCP tools that reach the same storage get past it. | [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md) · [Deep Agents backends, Dec 2026](../sources/2026-12-09-langchain-deep-agents-backends.md) · [Mastra docs, Dec 2026](../sources/2026-12-11-mastra-sandboxes-and-filesystems.md) |

## Choosing what backs the tree

This brain's reading, as a first answer to "should my agent get files, and backed by what?":

- It only reads material you already store: a read-only view over that store.
- It needs scratch space for one session: files in memory or in the thread's state.
- Something must outlive the session: a durable store mounted at its own prefix, scoped per user.
- Several agents or people write the same files: transactions and an operation log, or one file per writer.
- It must run real binaries or untrusted code: a sandbox, with the workspace mounted from storage that outlives it.

## What to do

**Choose what stands behind the tree**

- When the agent's work is finding and reading, give it files and a shell before writing a custom tool for each kind of lookup. [bash-tool, Jan 2026](../sources/2026-01-07-vercel-introducing-bash-tool.md) · [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md)
- If the material already sits in an index or a database, put a read-only filesystem view over it instead of copying it into a sandbox for every session. [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md)
- Run file work in an in-process interpreter, and keep a VM or container for binaries, package installs and untrusted code that needs hard memory limits. [just-bash, Oct 2026](../sources/2026-10-14-vercel-just-bash.md) · [Cloudflare computer, Aug 2026](../sources/2026-08-03-cloudflare-your-agent-needs-a-computer.md)
- Keep the workspace in storage that outlives any one sandbox, described declaratively so that every runtime mounts the same paths, and attach compute only when a command needs it. Cloudflare's stated goal is a container for less than 10% of an agent's work. [Cloudflare computer, Aug 2026](../sources/2026-08-03-cloudflare-your-agent-needs-a-computer.md) · [Running durable agents, Oct 2026](../sources/2026-10-15-vercel-running-durable-agents.md) · [OpenAI Agents SDK, Apr 2026](../sources/2026-04-15-openai-next-evolution-agents-sdk.md)

**Lay out the tree**

- Compose it from mounts by path prefix, each with its own store, lifetime and write rule: read-only references, per-thread scratch, durable memory, a writable output area. [just-bash, Oct 2026](../sources/2026-10-14-vercel-just-bash.md) · [Deep Agents backends, Dec 2026](../sources/2026-12-09-langchain-deep-agents-backends.md) · [Mastra docs, Dec 2026](../sources/2026-12-11-mastra-sandboxes-and-filesystems.md)
- Keep memory under its own path on durable storage. Make shared memory read-only to the agent, written by application code or after a person approves. [Memory tool, Dec 2026](../sources/2026-12-11-anthropic-memory-tool.md) · [Deep Agents memory, Dec 2026](../sources/2026-12-01-langchain-deep-agents-memory.md)

**Keep users apart**

- Build each user's tree from their rights before the agent starts and apply the same filter to every query, so the agent cannot even name what it may not read. [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md)
- Scope every durable path to a user, thread or tenant taken from an identity your code trusts, and fail the request when it is missing. One framework's legacy default shared a store among all users of an assistant. [Deep Agents backends, Dec 2026](../sources/2026-12-09-langchain-deep-agents-backends.md) · [Mastra docs, Dec 2026](../sources/2026-12-11-mastra-sandboxes-and-filesystems.md)
- Resolve every path the model sends and reject any that leaves its root. [Memory tool, Dec 2026](../sources/2026-12-11-anthropic-memory-tool.md)

**Know where the rules stop**

- Once the agent also has a shell, custom tools or MCP tools that reach the same storage, path rules on its file tools are only a convenience. Enforce access in the backend, the mount or the sandbox; two frameworks say this of their own rules. [Deep Agents backends, Dec 2026](../sources/2026-12-09-langchain-deep-agents-backends.md) · [Mastra docs, Dec 2026](../sources/2026-12-11-mastra-sandboxes-and-filesystems.md)
- Do not count an in-process interpreter as isolation from hostile code: it shares the host process, and just-bash cannot reliably cap the memory of its WebAssembly runtimes. [just-bash, Oct 2026](../sources/2026-10-14-vercel-just-bash.md)

**Make changes recoverable**

- Where several agents or people write the same files, use storage with transactions and an operation log, or give each writer its own file. [TigerFS, Jun 2026](../sources/2026-06-01-tigerdata-tigerfs.md) · [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md) · [Deep Agents memory, Dec 2026](../sources/2026-12-01-langchain-deep-agents-memory.md)
- Take a savepoint before an agent explores, or let it work in a copy-on-write overlay on a read-only base, so its changes can be undone or discarded on their own. [TigerFS, Jun 2026](../sources/2026-06-01-tigerdata-tigerfs.md) · [AgentFS, Mar 2026](../sources/2026-03-11-turso-agentfs.md) · [just-bash, Oct 2026](../sources/2026-10-14-vercel-just-bash.md)
- To replay or audit a run, keep its files and an append-only record of its tool calls together, in a form you can copy and query. [AgentFS, Mar 2026](../sources/2026-03-11-turso-agentfs.md)

## Where sources disagree

- **Is a lost write to shared memory acceptable?** LangChain's documentation (December 2026) accepts last-write-wins on a shared memory file because the model usually recovers, and suggests one file per topic or background consolidation. [Deep Agents memory, Dec 2026](../sources/2026-12-01-langchain-deep-agents-memory.md) In Anthropic's test (November 2026, on its own models), agents writing to one shared table kept 41 of 57 contract facts, and one page per contract kept all 57. [Agent memory, Nov 2026](../sources/2026-11-06-anthropic-components-of-agent-memory.md) TigerFS (June 2026) keeps shared files in Postgres with transactions and, when history is on, a log of every change, so an overwritten edit can be found and restored. [TigerFS, Jun 2026](../sources/2026-06-01-tigerdata-tigerfs.md)
- **How strong is a boundary drawn in a filesystem?** AgentFS claims copy-on-write isolation that cannot be bypassed, unlike git worktrees. [AgentFS, Mar 2026](../sources/2026-03-11-turso-agentfs.md) just-bash, one of the ways AgentFS runs commands, says running without a VM adds risk and points to a VM for full isolation. [just-bash, Oct 2026](../sources/2026-10-14-vercel-just-bash.md) This brain's reading: they answer different threats. A tree the agent cannot see past keeps it away from other files; it does not contain hostile code in the same process.

## What is changing

- Cloudflare's post says that during 2026 harnesses moved from running inside a container to calling a sandbox through tools. Its own design goes further: the files are the durable part, and the runtime is chosen per command. [Cloudflare computer, Aug 2026](../sources/2026-08-03-cloudflare-your-agent-needs-a-computer.md)
- During 2026 filesystem interfaces appeared over a documentation search index, SQLite and Postgres. They are still young: in October 2026 Cloudflare replaced Project Think's filesystem with a new workspace through a breaking change, and Anthropic's memory tool, in public beta since September 2025, is now listed as stable. [Mintlify, Mar 2026](../sources/2026-03-24-mintlify-virtual-filesystem.md) · [AgentFS, Mar 2026](../sources/2026-03-11-turso-agentfs.md) · [TigerFS, Jun 2026](../sources/2026-06-01-tigerdata-tigerfs.md) · [Cloudflare computer, Aug 2026](../sources/2026-08-03-cloudflare-your-agent-needs-a-computer.md) · [Project Think, Apr 2026](../sources/2026-04-15-cloudflare-project-think.md) · [Context engineering, Sep 2025](../sources/2025-09-29-anthropic-context-engineering.md) · [Memory tool, Dec 2026](../sources/2026-12-11-anthropic-memory-tool.md)
- No source here compares a virtual filesystem, a FUSE mount and a real disk on agent workloads beyond the time to start a session.

## Related

[Memory](memory.md) · [Retrieval](retrieval.md) · [Tool design](tool-design.md) · [Permissions, sandboxing and containment](sandboxing-and-permissions.md) · [Agent platforms](agent-platforms.md) · [Agent identity and tenancy](agent-identity.md) · [Side effects and approvals](side-effects.md) · [Durable execution](durable-execution.md)
