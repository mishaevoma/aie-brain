---
type: source
title: "AgentFS"
author: "Turso"
publisher: "Turso on GitHub"
url: https://github.com/tursodatabase/agentfs
published: 2026-03-11
ingested: 2026-12-11
kind: docs
read: full
concepts: [agent-filesystems, side-effects]
---

# AgentFS

**In one line:** Keep what an agent produces (its files, its key-value state and a record of its tool calls) in one SQLite database file, so that its work can be queried, copied, moved and forked like any file.

## What it says

- **Parts.** SDKs for TypeScript, Python and Rust; a CLI that mounts an agent's filesystem through FUSE on Linux or NFS on macOS; an experimental `agentfs run` that starts a program with that filesystem mounted; a timeline view of an agent's actions; and a specification of the SQLite schema. Marked beta.
- **Claims.** Auditability: query the agent's history with SQL. Reproducibility: snapshot by copying the database file. Portability: files, state and history travel as one file.
- **The [specification](https://github.com/tursodatabase/agentfs/blob/main/SPEC.md)** (v0.4, last changed 28 January 2026) has three parts:
  - a tool-call table that is insert-only, so rows are never updated or deleted;
  - a filesystem of inodes, directory entries and fixed-size chunks (4096 bytes by default);
  - a key-value table.
- An overlay mode keeps a writable delta over a read-only base. Deletions are recorded as whiteouts, and base inode numbers survive a copy-up. Version history and snapshots appear only in the list of possible extensions.
- **Its FAQ positions it against neighbours:**
  - Bubblewrap overlays: the difference is that the upper layer persists and can be queried.
  - Docker sandboxes: complementary. One answers what happened, the other runs code safely.
  - Git worktrees: they isolate by convention, since nothing stops an agent writing outside its worktree. AgentFS claims copy-on-write isolation that cannot be bypassed, which also covers untracked files.
  - The filesystem layer instead of a block device: it can be queried, SQLite's write-ahead log allows snapshots and forks at a point in time, and an SDK works where nothing can be mounted, such as serverless functions and browsers.
- **[Blog post](https://turso.tech/blog/agentfs-just-bash), 2 January 2026, by Pekka Enberg.**
  - just-bash can run over AgentFS. The agent's commands then read and write the SQLite file and cannot reach the host's files. The same works on the SQLite of Cloudflare Durable Objects.
  - Three ways to integrate: direct SDK calls from custom tools; `run` or `mount`, which allow any binary but need system setup; or just-bash in process, limited to the commands it implements.
  - Available from AgentFS 0.4.1.

## What to do with it

- When you need to replay, compare or audit an agent's work, keep its workspace in a database file rather than a directory, and snapshot it by copying the file.
- Record tool calls in an append-only table next to the files they changed.
- When agents must not alter the source material, give them an overlay on a read-only base and keep their changes as a separate delta.

## Terms

- **Agent filesystem** — Turso's term for a SQLite-backed store of an agent's files, state and tool calls.
- **Whiteout** — a marker that records a deletion in an overlay, so that the base file stays hidden.

## Caveats

- Beta software from the vendor of the database underneath it.
- The README claims that everything an agent does (its file operations, tool calls and changes of state) ends up on record. The specification it ships records a tool call when the application calls the record function, keeps files as their current state, and leaves file history to extensions. Read "audit" as the tool-call log plus whatever snapshots keep.
- "Cannot be bypassed" holds for a program that sees only the mounted or SDK view. It says nothing about a process with other access to the host.
- The README is undated; the date above is its last commit.
