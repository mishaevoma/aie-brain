---
type: source
title: "We discovered a critical vulnerability in isolated-vm a sandbox that is widely used in popular AI-related projects"
author: "Endor Labs"
publisher: "Endor Labs"
url: https://www.endorlabs.com/learn/ghsa-864f-rcv7-6rh4-critical-type-confusion-vulnerability-in-isolated-vm
published: 2026-08-20
ingested: 2026-12-29
kind: article
read: full
concepts: [live-world-scripting, sandboxing-and-permissions]
---

# We discovered a critical vulnerability in isolated-vm a sandbox that is widely used in popular AI-related projects

**In one line:** the V8 isolate held, but the C++ code that copies values across its edge did not, and one shared object was enough for guest code to take over the host process.

## What it says

- [demo] Code inside the isolated-vm sandbox can corrupt the memory of its Node.js host. The researchers went from a controlled crash to redirecting the host's control flow, and withheld the full exploit.
- The only precondition is that the host has passed in a single `ivm.Reference`, which is the usual way to give a sandbox any ability at all.
- The cause is a check followed by a use. The copy routine walks a list twice, checks types on the first walk only, and reads each element through JavaScript getters. A getter can return a real buffer first and something else second.
- Affected are versions below 7.0.1, and below 6.2.0 on the 6.x line. The advisory GHSA-864f-rcv7-6rh4 is rated critical and is listed as published on 8 August 2026. The fix forbids any user JavaScript from running during the copy.
- Named users of the library include Screeps, Fly.io, Algolia, n8n, Activepieces, Budibase, Sim.ai, Directus, Rocket.Chat, and Mastra, whose "code mode" runs tool code written by a model.
- The older library vm2 had more than twenty documented breakouts. The article blames its design: guest and host share one heap, with proxies in between.
- The authors still call isolated-vm the best available option. Their general claim, backed by two of their USENIX Security 2023 papers, is that sandboxes break at the layer that joins the two sides.

## What to do with it

- Pin isolated-vm to 7.0.1 or 6.2.0 and later, and treat a sandbox upgrade as urgent work.
- Run the sandbox in its own process with no secrets, so that an escape does not reach the game server.
- Pass plain copied data and a few narrow functions. Do not leave a `Reference` where guest code can reach it.
- Review your own bridge code hardest: read a guest value once, copy it, check the copy, and use only the copy.
- Assume that generated code can be hostile, since players can steer the model that writes it.

## Terms

- **isolate** — a V8 instance with its own heap and built-in objects.
- **glue code** — the binding layer that carries values between guest and host.
- **time-of-check to time-of-use** — a gap in which a value changes after it was checked.

## Caveats

- Endor Labs sells dependency-security tools.
- Full takeover is claimed and partly described, not published. The crash code is public.
- The article calls vm2 deprecated, but the vm2 README now describes it as maintained.
- The [isolated-vm README](https://github.com/laverdet/isolated-vm) disagrees on one point: it already warned that a leaked `Reference` usually gives an attacker the whole process. It also advises a separate process, which the article does not.
- The article does not discuss CPU or memory limits.
