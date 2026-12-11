---
type: source
title: "How we built a virtual filesystem for our Assistant"
author: "Dens Sumesh"
publisher: Mintlify
url: https://www.mintlify.com/blog/how-we-built-a-virtual-filesystem-for-our-assistant
published: 2026-03-24
ingested: 2026-12-11
kind: article
read: full
concepts: [agent-filesystems, agent-identity, retrieval, sandboxing-and-permissions, tool-design]
---

# How we built a virtual filesystem for our Assistant

**In one line:** A documentation assistant got the explore-it-like-a-codebase behaviour of a sandboxed agent without any sandbox, by putting a read-only filesystem interface over the search index it already ran.

## What it says

- **The problem.** Retrieving the top-ranked chunks failed when an answer spanned several pages or needed exact syntax that did not rank. Letting the agent run `grep`, `cat`, `ls` and `find` over the docs addresses both. The post cites a paper (arXiv 2601.11672) for agents converging on filesystems as their interface.
- **Why not a sandbox.** With a sandbox and a repository clone, their p90 session start was about 46 seconds. At 850,000 conversations a month, even 1 vCPU, 2 GiB and 5-minute sessions would cost over $70,000 a year at Daytona's list prices ($0.0504 per vCPU-hour, $0.0162 per GiB-hour). They call this estimate naive, since warm pools and sharing would lower it.
- **ChromaFs.** A [just-bash](2026-10-14-vercel-just-bash.md) `IFileSystem` implementation that turns each file operation into a query on the Chroma collection behind their search. Session start fell to about 100 ms, and marginal compute per conversation from about $0.0137 to roughly zero, because the database already existed.
- **The tree.** The whole directory tree is one gzipped JSON document in the collection, loaded into memory and cached per site, so `ls`, `cd` and `find` need no network call.
- **Access by pruning.** Each path carries a public flag and a list of groups. Paths the user's session may not see are removed before the tree is built, and every later query carries the same filter, so the agent cannot open or even name a pruned file. They contrast this with Linux groups, `chmod` or a container image per customer tier.
- **Reads.** A page is reassembled from its chunks in order. Large OpenAPI specs in customers' S3 buckets appear as lazy files, fetched only when read.
- **No writes.** Every write fails with `EROFS`, so sessions hold no state, need no cleanup and cannot corrupt each other's view.
- **grep.** The command is intercepted and its flags parsed. A coarse query on the database (substring or regex) finds candidate files, which are prefetched into a Redis cache. just-bash then runs the real match in memory over those files only.
- Stated scale: hundreds of thousands of users and more than 30,000 conversations a day.

## What to do with it

- Before giving a read-mostly agent a sandbox, check whether a filesystem view over a store you already run would do.
- Build each user's tree from their rights and filter every query the same way, instead of checking access after the agent asks.
- Make such a view read-only unless writing is the point.
- When grep has to run over a remote store, use the index to narrow the candidates and match exactly in memory.

## Terms

- **ChromaFs** — their filesystem interface over a Chroma collection.
- **Coarse filter, fine filter** — the index narrows the candidate files; the real grep confirms the matches.

## Caveats

- All figures come from one company's documentation assistant. The sandbox cost is a list-price estimate without warm pools.
- It works because the content is static text that is already indexed. Writes, binaries and code execution are out of scope.
- The company sells the product the assistant serves.
- Access depends on metadata attached to every page. The post does not say how that metadata is kept current when permissions change.
