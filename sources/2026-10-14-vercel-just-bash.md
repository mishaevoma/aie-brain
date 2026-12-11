---
type: source
title: "just-bash"
author: "Vercel Labs"
publisher: "Vercel Labs on GitHub"
url: https://github.com/vercel-labs/just-bash
published: 2026-10-14
ingested: 2026-12-11
kind: docs
read: full
concepts: [agent-filesystems, sandboxing-and-permissions]
---

# just-bash

**In one line:** A bash interpreter written in TypeScript gives an agent the shell it already knows without starting a machine: commands run in-process against a pluggable filesystem, network is off unless allow-listed, and there is no VM boundary.

## What it says

- **What it is.** A reimplementation of bash syntax and of the commands agents use most (grep, rg, sed, awk, jq, find, sqlite3 and others) in TypeScript. No shell process starts and no arbitrary binary runs. Marked beta.
- **State.** Each `exec()` call starts with fresh shell state (variables, functions, working directory). The filesystem carries over between calls.
- **Four filesystems.**
  - In-memory, the default. Files can be computed on first read.
  - `OverlayFs`: reads come from a real directory and writes stay in memory (copy-on-write), capped by `maxMemoryBytes`, 1 GiB by default.
  - `ReadWriteFs`: a real directory, to be pointed at a workspace and never at trusted code.
  - `MountableFs`: several filesystems mounted at path prefixes. The example puts a read-only knowledge base beside a writable home directory, and copies work across mounts.
- **One interface.** All four implement an asynchronous `IFileSystem` interface. Its source file names remote storage and the browser's IndexedDB as examples of custom backends.
- **Network.** Off by default. When enabled, a request must match a URL-prefix allow-list and a method allow-list (GET and HEAD unless widened), and redirects to unlisted URLs are refused. Configured headers are added at the fetch boundary and override the script's own, so a secret never enters the environment. `curl` exists only when network is configured.
- **Limits.** Two profiles, `normal` and `hardened`, bound call depth, command count, output size, filesystem bytes and wall-clock time. Optional JavaScript runs in QuickJS with a 64 MB memory limit. Optional Python is CPython compiled to WebAssembly, and sqlite3 is sql.js.
- **Security model.** It runs without VM isolation, which the README says adds risk, and was built to resist prototype pollution and escapes to the host. Node's worker limits do not reliably cap the WebAssembly memory of the Python and SQLite runtimes, so hard memory containment needs a separate process or container. For arbitrary binaries it points to a full VM, and a `Sandbox` class mirrors the Vercel Sandbox API so code can move between the two.
- `date` reports UTC unless a zone is passed, so the host's time zone does not leak. The core runs in browsers. The CLI runs over an overlay, so its writes are thrown away after each run.

## What to do with it

- When an agent's work is finding, reading and transforming files, try an interpreter over a virtual filesystem before starting a machine for it.
- Build the agent's tree from mounts: read-only for reference material, writable only where results should land.
- Keep network off or allow-listed, and attach credentials at the fetch boundary instead of passing them in.
- Move to a VM or container for real binaries, package installs, or untrusted code that needs hard memory limits.

## Terms

- **Overlay filesystem** — a copy-on-write layer: reads fall through to a real directory, writes stay in a separate layer.
- **MountableFs** — a filesystem that routes each path to the backend mounted at its prefix.

## Caveats

- A repository README with no date of its own. The date above is its last commit. The npm package was at 3.6.4 on 11 December 2026, a year after 1.0.0. The `IFileSystem` source was last changed on 27 September 2026.
- Beta software from the company that sells the VM it recommends for stronger isolation.
- The commands are reimplementations, so details can differ from the originals: its `rg`, for one, matches case-insensitively for lowercase patterns where ripgrep does not.
- No performance or compatibility figures.
