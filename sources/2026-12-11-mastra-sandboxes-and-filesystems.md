---
type: source
title: "Sandboxes and filesystems"
author: "Mastra"
publisher: "Mastra Docs"
url: https://mastra.ai/docs/sandbox/overview
published: 2026-12-11
ingested: 2026-12-11
kind: docs
read: full
concepts: [agent-filesystems, agent-identity, retrieval, sandboxing-and-permissions]
---

# Sandboxes and filesystems

**In one line:** Mastra's workspace gives an agent file tools over storage mounted at path prefixes, optional command tools in a sandbox and optional search, and its documentation is explicit about where each control stops applying.

## What it says

- **Pages read:** this overview, where the earlier workspace overview now redirects, plus [Filesystem](https://mastra.ai/docs/sandbox/filesystem) and [Search and indexing](https://mastra.ai/docs/sandbox/search).
- **The workspace** combines a filesystem, a sandbox, search and skills, any of which can be left out. File tools (read, write, edit, list, delete, stat, mkdir, grep, structural edits when ast-grep is installed, and an apply-patch tool that is off by default) and command tools are generated from what is configured.
- **Mounts.**
  - A composite filesystem presents several providers as one tree by path prefix: local disk, S3, Google Cloud Storage, Azure Blob, Google Drive, AgentFS and others.
  - The prefix is removed before the call reaches the provider, and mount paths cannot be nested.
  - Where the sandbox supports it, the same storage is mounted inside it over FUSE (the local sandbox uses symlinks), so file tools and shell commands share paths.
  - If mounting fails, the files stay reachable through the file tools only, and the agent is told so.
- **Per user or per thread.**
  - Resolvers return a filesystem or a sandbox per request, cached by a key.
  - The example scopes an S3 prefix and a sandbox to a conversation thread, and throws when the thread id is missing, so that such requests cannot all share one undefined prefix.
  - Static mounts cannot be combined with a sandbox resolver, and the application must destroy the sandboxes its resolvers create.
- **Where controls stop.**
  - Policies for file tools and for command tools are set separately. An approval step on file writes does not stop a shell command from writing the same mounted path.
  - Containing file tools to a base path covers file operations and indexing, not shell commands.
  - A read-only filesystem removes the write tools, but binds shell commands only when the local sandbox runs with operating-system isolation (Seatbelt or Bubblewrap).
- **Sandboxes.** The local sandbox runs commands on the host with the application's permissions unless native isolation is switched on. Remote providers include E2B, Daytona, Modal, Vercel, Cloudflare and Fly.io Sprites. Whether files and processes survive a stop depends on the provider, and an id does not guarantee reconnection.
- **Credentials.** There is no backend-neutral broker. Environment variables are visible to code in the sandbox, so pass narrowly scoped tokens to the one command that needs them.
- **Search** is a separate index (BM25, vector or hybrid). Writing, editing or deleting a file does not update it, and no public call removes one indexed document. Grep sees the current files.

## What to do with it

- Map storage into the agent's tree by path prefix, and make the same paths work for file tools and commands.
- If the agent can run commands, assume they can do whatever the mounted storage allows. Put the rules on the storage or the sandbox, not only on the file tools.
- Key per-user and per-thread storage on an identity from a trusted source, and fail the request when it is missing.
- Decide how a search index follows changes to the files, or accept that it goes stale.

## Terms

- **Workspace** — Mastra's bundle of filesystem, sandbox, search and skills given to an agent.
- **CompositeFilesystem** — a router that presents several storage providers as one tree by mount path.

## Caveats

- Undated documentation, read on 11 December 2026; the date above is the day it was read. The workspace overview has been folded into this sandbox overview.
- Framework documentation without measurements.
