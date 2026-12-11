---
type: source
title: "Your agent needs a computer, not a container — introducing @cloudflare/computer"
author: "Matt Carey, Aron Carroll"
publisher: Cloudflare
url: https://blog.cloudflare.com/cloudflare-computer/
published: 2026-08-03
ingested: 2026-12-11
kind: article
read: full
concepts: [agent-filesystems, agent-platforms]
---

# Your agent needs a computer, not a container — introducing @cloudflare/computer

**In one line:** Give each agent a durable filesystem, primed from a declaration, and let it choose per command between a cheap isolate and a full container that both work on the same files, instead of giving every agent a container.

## What it says

- **The argument.** The most capable agents have a computer of their own: files, a shell, packages, a way to run code. But there is not enough compute anywhere to give every user's agent its own container once agents number in the hundreds of millions. The post says that during 2026 harnesses moved from running inside a container to calling a sandbox through tools.
- **Cloudflare's shape.** The harness runs in an isolate inside a Durable Object, which sleeps when idle, keeps its own state and can start further isolates for untrusted code. A container is attached and called as a tool only when a task needs one.
- **@cloudflare/computer**, an early preview released as open source. Its centre is the workspace, a SQLite-backed virtual filesystem that is filled from object storage and git and can live in any Durable Object.
- **Runtimes behind one `exec` interface:**
  - an isolate that runs shell code through [just-bash](2026-10-14-vercel-just-bash.md) in a dynamic worker, with the files reachable directly;
  - a container with full Linux, which sees the files through a FUSE mount and syncs changes back;
  - custom runtimes.
- A wrapper compatible with `node:fs` lets ordinary JavaScript libraries use the workspace.
- **Tools.** An AI SDK toolkit offers read, write, edit, ls and exec. Exec takes a backend argument, and its description steers the model to the cheap runtime first. In Cloudflare's testing, frontier models chose well and fell back to containers only when needed; no figures are given.
- Every operation is described as gated, audited and observed.
- **The goal:** an agent needs a container for less than 10% of its work, with coding, media processing and document creation handled in isolates.
- **Follow-up, 20 October 2026.** A [changelog entry](https://developers.cloudflare.com/changelog/post/2026-10-20-think-computer-workspace/) moved Think and Agent Skills onto this workspace and its file tools. `@cloudflare/shell` and Think's `createExecuteTool` were deprecated and are no longer supported. The change breaks existing workspaces: files sit in different tables and nothing migrates by itself. Without the provided copy script an agent starts with an empty workspace, while its old files stay in the old tables.

## What to do with it

- Make the files the durable part and the compute a choice: keep the workspace in storage that outlives any runtime, and attach a container only for commands that need one.
- Tell the model what each runtime can and cannot do, so it picks the cheapest one that works, and count how often it falls back.
- Before upgrading a platform that changes where workspaces are stored, check whether existing agents' files carry over.

## Terms

- **Workspace** — here, an agent's durable virtual filesystem together with the runtimes that can execute against it.
- **Isolate** — the lightweight execution unit Cloudflare Workers run in, which starts faster and costs less than a container.

## Caveats

- A vendor's launch post for an early preview. The 10% is a goal, and the claim about models choosing runtimes has no numbers.
- For Think agents it replaces the tier-0 filesystem described in [Project Think](2026-04-15-cloudflare-project-think.md), through a breaking change with a manual migration.
- The post does not say what "gated, audited and observed" consists of.
