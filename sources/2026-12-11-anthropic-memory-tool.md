---
type: source
title: "Memory tool"
author: "Anthropic"
publisher: Claude Platform Docs
url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool
published: 2026-12-11
ingested: 2026-12-11
kind: docs
read: full
concepts: [agent-filesystems, context-engineering, memory]
---

# Memory tool

**In one line:** Claude's memory tool is a file interface that runs on the client: the model asks for operations under `/memories`, and the application decides where those files really live and enforces the boundary.

## What it says

- **Status.** Stable on the Claude API and the listed cloud platforms, available on Claude 4 and later models, and eligible for zero data retention because the data stays with the client. Adding the tool type `memory_20250818` is the whole configuration.
- **Client-side.** Claude emits tool calls and the application carries them out on storage it chooses, whether local files, a database, cloud object storage or encrypted files. The SDKs ship helpers for the loop and a ready-made local-filesystem implementation.
- **Commands.**
  - `view`: a directory listing two levels deep, or a file with line numbers and an optional line range. Text views are cut beyond 16,000 characters, and images can be shown.
  - `create`, `str_replace`, `insert`, `delete` and `rename`.
  - The application should refuse to delete or rename the memory root itself.
- **Prompting.** With the tool present, the API adds an instruction to check the memory directory before anything else and to record progress as it goes, on the assumption that the context may be reset at any moment. Extra prompting can ask for tidier memory or limit what is kept.
- **Security is the application's job:**
  - strip sensitive data before writing;
  - cap file sizes and how much one view returns, and let the model page with line ranges;
  - delete files nobody has read in a long time;
  - check every path: require the `/memories` prefix, resolve to a canonical path and confirm it stays inside, reject `../`, `..\` and URL-encoded forms.
- Errors go back as tool results flagged `is_error`.
- It pairs with context editing, which clears old tool results on the client, and with compaction, which summarises the conversation on the server. Memory keeps what must survive either.
- **Pattern for multi-session software work.** A first session writes a progress log, a feature checklist and a pointer to the start-up script. Each later session reads them first and updates the log before it ends. One feature at a time, marked done only after an end-to-end check. The page points to Anthropic's [long-running harness article](2025-11-26-anthropic-harnesses-long-running-agents.md) for the full case.

## What to do with it

- Treat a model-facing memory directory as an interface you implement: map `/memories` to storage per user or tenant, and own retention.
- Validate the path on every command, not only when a file is created.
- Cap what one read returns and let the model page through the rest.
- For long runs, combine memory with compaction or context editing, so that what must survive is written down before the window is cleared.

## Terms

- **Memory tool** — an Anthropic-defined tool through which Claude reads and writes files under `/memories`, carried out by the client.

## Caveats

- Undated documentation, read on 11 December 2026; the date above is the day it was read. The SDK helpers still sit in beta namespaces.
- Vendor documentation: it describes the interface and its safeguards, not measured results. For what memory did to task success in Anthropic's tests, see [The components of agent memory](2026-11-06-anthropic-components-of-agent-memory.md).
- The [context engineering article](2025-09-29-anthropic-context-engineering.md) of September 2025 described the tool as entering public beta. It is now listed as stable.
