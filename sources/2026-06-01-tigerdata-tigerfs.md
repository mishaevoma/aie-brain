---
type: source
title: "TigerFS"
author: "Michael Freedman"
publisher: "TigerData (timescale on GitHub)"
url: https://github.com/timescale/tigerfs
published: 2026-06-01
ingested: 2026-12-11
kind: docs
read: full
concepts: [agent-filesystems, agent-identity, retrieval, side-effects]
---

# TigerFS

**In one line:** Mount PostgreSQL as a directory: files are rows, so several agents and people can share a workspace with transactions, an operation log and undo while using nothing but file commands.

## What it says

- Each file is a row, a directory is a table and file contents are columns. Concurrent readers and writers get ACID guarantees. It mounts through FUSE on Linux and NFS on macOS. Its slogan is that the filesystem is the API.
- **File-first mode.** Markdown files with frontmatter, whose fields become columns, organised in directories.
  - A workspace can opt into history when it is created. Every create, edit, rename and delete is then logged with a timestamp and the user's identity.
  - Dot-directories expose the history: `.history/` holds past versions of a file, `.log/` the operations with diffs, `.savepoint/` named bookmarks, and `.undo/` previews and applies an undo.
  - An undo can cover one operation, everything since an operation or savepoint, or only one user's changes, such as one agent's. An undo can itself be undone.
  - Savepoints are also taken automatically after 30 minutes of inactivity by default.
- One example notes that each Write or Edit by Claude becomes 3 log entries (temporary file, delete, rename), which the agent has to account for when it undoes them.
- **Coordination.** A task board is three directories (todo, doing, done). Because a move is atomic, two agents cannot claim the same task.
- **Data-first mode.** Mount an existing database and query it through paths: index lookups, filters, ordering, paging and export, all pushed down to SQL. Rows are edited by writing files, and schema changes are staged as files and then committed.
- Mounting a database also installs skills for three coding agents: Claude Code, Gemini CLI and Codex.
- Safety claims: TLS for any non-local connection, paths translated without SQL injection, credentials removed from logs and errors. A stress tester runs random operations and undos against a reference model.
- Status: v0.7.0, called early, with a core idea its authors consider stable.
- **[InfoQ](https://www.infoq.com/news/2026/04/tigerfs-postgresql-filesystem/), 4 April 2026, Renato Losio.** Calls it experimental and MIT-licensed. Quotes its creator, Michael Freedman, TigerData's co-founder and CTO, saying the core is solid. Hacker News commenters wonder how it performs beyond small datasets. No figures.

## What to do with it

- For files that several agents share, consider transactional storage with an operation log, so you can see who changed what and undo one agent's work without touching anyone else's.
- Take a savepoint before an agent explores, and roll back to it if the approach fails.
- Use atomic moves between directories as a simple protocol for claiming tasks.
- Check how your agent's editor writes files before you rely on the log for undo.

## Terms

- **Savepoint** — a named point in a workspace's history to which every file can be rolled back in one step.
- **File-first, data-first** — writing files that become rows, versus browsing an existing database as files.

## Caveats

- Early open source from a database vendor. No performance figures, and the InfoQ piece adds reactions, not measurements.
- History is opt-in per workspace, although the introduction says every change is versioned.
- The README is undated; the date above is its last commit.
