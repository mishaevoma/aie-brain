---
type: source
title: "Interrupting Wasm Execution"
author: "Wasmtime contributors"
publisher: "Wasmtime documentation, Bytecode Alliance"
url: https://docs.wasmtime.dev/examples-interrupting-wasm.html
published: 2026-11-21
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-world-scripting]
---

# Interrupting Wasm Execution

**In one line:** count instructions when a run must be repeatable, use a clock when it must be cheap, and choose separately whether an interrupted guest dies or pauses.

## What it says

- [shipped] Wasmtime, a WebAssembly runtime, offers two ways to stop a guest that runs too long, so that an endless loop cannot block the host.
- Fuel is a counter that execution uses up. The same program with the same fuel always stops at the same place, unless something else in it varies.
- Fuel costs more speed than the alternative. The page gives no figure for it.
- Epochs compare a deadline with a counter that the host advances, for example from a timer thread. The measured slowdown is about 10%, and the stopping point differs from run to run.
- What happens at the limit is a separate choice, open to both methods. A trap ends the program for good. An async yield only pauses it, and the host may resume it later or never.
- A recent addition corrects an assumption. Fuel is not fully portable by default: because memory is set up by copy-on-write, starting an instance may cost more on one platform than on another. For equal costs everywhere, turn `memory_init_cow` off.
- The examples show both methods stopping a long recursive calculation, one after 10,000 units of fuel, the other after a deadline of one second.

## What to do with it

- Use fuel for agent-written behaviour that you replay, test or compare, and for fair budgets between players.
- Use epochs when you only need protection against hangs.
- Prefer yielding to trapping for scripts that belong to a living character, and resume them on the next tick.
- Set the memory option before you promise identical budgets across machines.
- Limit memory and host calls separately. Neither method counts what your own functions cost.

## Terms

- **fuel** — a deterministic instruction budget.
- **epoch** — a host-advanced counter used as a cheap deadline.
- **trap** — an error that ends the guest and cannot be resumed.

## Caveats

- The page has no date. The date used is its last change in the public repository, which added the copy-on-write note.
- It covers interruption only. Memory limits, start-up time and the cost of calls between host and guest are elsewhere.
- Wasmtime runs WebAssembly. A script in JavaScript or Lua also needs an interpreter compiled to WebAssembly, and then fuel counts the interpreter's work.
- The advice on host calls and the point about interpreters are this note's reading, not the page's.
