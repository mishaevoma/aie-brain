---
type: source
title: "Leveling Up in The Process Quest"
author: "Fred Hebert"
publisher: "Learn You Some Erlang for Great Good!"
url: https://learnyousomeerlang.com/relups
published: 2011-09-09
ingested: 2026-12-29
kind: article
read: full
concepts: [live-parameters]
---

# Leveling Up in The Process Quest

**In one line:** even in Erlang, which was built for it, new code is safe in a running game only if each process whose state changes shape is paused, converted and resumed, so restart instead whenever you can.

## What it says

- Loading new code is easy. The danger is a mismatch between the new code and what already lives in memory: changed data structures, renamed functions, altered records and messages.
- Sending each process an "update" message is not enough. An ordinary message can arrive first, and then new code runs on old state.
- The safe order is to suspend the process, run a conversion function on its state, and resume. Erlang's standard library (OTP) provides this for processes built on its patterns.
- The worked example is a small game server with players connected. Version 1.1.0 adds a `quest` field to each player's state. The conversion function fills it for people already playing. A second function removes it again, so that a downgrade works.
- The upgrade plan says for each module whether it can simply be swapped or needs the pause.
- The new release is installed first and made permanent in a separate step.
- In the example that last step kills processes. Those waiting for a new connection were blocked, could not hear the upgrade message and were terminated. Connected players were unaffected, but new listeners had to be started by hand.
- The author advises rolling restarts wherever possible and treats live release upgrades as a last resort for products that must never stop. The text passes on a claim that Ericsson divisions using them test the upgrade as long as the application itself.

## What to do with it

- In a running world, prefer changing data to changing code, and prefer draining and restarting to swapping.
- If an agent may swap modules live, require a pause and a state conversion in both directions, and reject a swap that changes the shape of state without them.
- Never let game loops block for long. A process that cannot hear "pause" cannot be upgraded.
- Keep "running now" and "used after the next restart" as two states, and confirm the second only after checks.
- Rehearse every swap, and the way back, on a copy with sessions open.

## Terms

- **relup** — a file describing how to move a whole running release to another version.
- **appup** — the same for one application inside the release.
- **code_change** — the function that converts a process's old state to the new shape.

## Caveats

- From 2011, and the tool commands have aged. The current [OTP documentation](https://www.erlang.org/doc/system/release_handling.html) still describes suspend, change and resume, and still falls back to the old release on a reboot until the new one is made permanent.
- In [September 2020](https://ferd.ca/a-pipeline-made-of-airbags.html) the same author defended live upgrades from practice: a system whose operators deployed at any time without a visible effect, while restart-only habits cost hours of draining, reconnection storms and lost state.
- A teaching example, not a production report. The Ericsson remark is hearsay in the text.
- Dated from the site's RSS feed.
