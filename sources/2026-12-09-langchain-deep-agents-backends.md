---
type: source
title: "Backends"
author: "LangChain"
publisher: "LangChain Docs"
url: https://docs.langchain.com/oss/javascript/deepagents/backends
published: 2026-12-09
ingested: 2026-12-11
kind: docs
read: full
concepts: [agent-filesystems, agent-identity, sandboxing-and-permissions]
---

# Backends

**In one line:** LangChain Deep Agents' file tools run against a pluggable backend, and a composite backend routes path prefixes to different stores, so one agent sees per-thread scratch files, durable memories and a real directory as a single tree.

## What it says

- The built-in tools (ls, read_file, write_file, edit_file, glob, grep) all go through a backend.
- **Backends offered:**
  - State, the default: files live in the agent's state for one thread, and subagents share them.
  - Filesystem: real files under a root directory, not meant for web servers. Only its virtual mode confines paths to the root.
  - Local shell: files plus shell commands on the host with no isolation, so commands reach any path. Defaults: a 120 s timeout and 100,000 bytes of output.
  - Store: durable across threads in a LangGraph store, such as Redis or Postgres.
  - Context Hub: files kept in a LangSmith repository.
  - Sandboxes from providers, which add command execution.
- **Namespaces.** A namespace function decides whose data a store backend reads and writes: per user, per assistant, or per user and thread. Wildcard characters in a namespace are refused, which blocks glob injection. Without a namespace function, a legacy default keys storage by assistant, so every user of that assistant shares it. The page announces that v1.9.0 makes the parameter mandatory.
- **Composite.** Routes by path prefix, longest match first, and removes the prefix before the call reaches the backend. The usual split is `/memories/` on a durable store and everything else per thread. Wrap a real-directory backend in a composite, the docs advise, because the framework stores data of its own, such as oversized tool results it offloads and the conversation history, in the default backend.
- **Custom backends** implement one protocol: list, read (500 lines by default), raw read, create-only write, edit with a unique match, glob and literal grep. Failures come back as data, not exceptions.
- **Policy hooks.** Subclass or wrap a backend to deny path prefixes, limit rates, write an audit log or inspect content.
- **The [Permissions](https://docs.langchain.com/oss/javascript/deepagents/permissions) page** (last modified 12 November 2026; needs deepagents 1.9.1):
  - Declarative allow and deny rules for reads and writes on path globs. The first match wins, and anything unmatched is allowed.
  - Paths must be absolute, without `..` or `~`. Subagents inherit the rules unless given their own, and an empty list grants everything.
  - The rules cover only the built-in file tools, not custom tools, MCP tools or a sandbox's command execution. With a sandbox as the default backend, every rule must fall under a routed prefix, because a shell can reach any path.

## What to do with it

- Give every stored file a scope (thread, user, assistant or organisation), and set the store's namespace before a second user arrives.
- Mount durable memory and real directories at prefixes of their own, and keep scratch files per thread.
- Treat path rules as a control on the file tools only. If the agent has a shell, enforce access in the backend or the sandbox as well.
- Start the rules from deny-all and add what is allowed.

## Terms

- **Backend** — the storage behind an agent's file tools.
- **CompositeBackend** — a router that sends each path prefix to its own backend.
- **Namespace factory** — a function from a run's context to the storage key, used to keep users or tenants apart.

## Caveats

- Framework documentation, dated by the page's last-modified date. Version numbers move: the page announces the namespace requirement for v1.9.0 while other sections treat 1.9.0 features as available, so check the release you run.
- The JavaScript pages mix Python and JavaScript names for the same options.
- No measurements. Several features assume LangSmith, the vendor's hosted platform.
