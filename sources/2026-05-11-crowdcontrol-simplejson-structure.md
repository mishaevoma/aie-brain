---
type: source
title: "SimpleJSON Structure Reference"
author: "Crowd Control"
publisher: "Crowd Control developer docs"
url: https://developer.crowdcontrol.live/sdk/simpletcp/structure.html
published: 2026-05-11
ingested: 2026-12-29
kind: docs
read: full
concepts: [ai-directors, side-effects]
---

# SimpleJSON Structure Reference

**In one line:** Crowd Control lets a stream's viewers pay to change a live game, and its message format shows what such a power needs: a ready check, a typed reason for each refusal, dry run, stop, and refunds.

## What it says

- **Request** [shipped]. When a viewer buys an effect, the game gets a message with a request ID, effect code, optional parameters and quantity, target players, duration in milliseconds, the viewer's display name and the price in coins.
- **Three verbs.** Test means answer as usual without activating anything. Start always requires a response. Stop ends every running instance of that effect.
- **State gate.** The game reports its state, and effects can be processed only in `ready`. Other states include loading, paused, cutscene, safe area, wrong mode, a player who is dead or stunned, and a full message queue.
- **Outcomes.** Success. Failure: viewers are refunded and the effect stays available. Unavailable: gone for the rest of the game. Retry: try again in a few seconds, described as the normal way to fail. Wait: a follow-up will come.
- **Timed effects** report paused, resumed and finished under the same request ID, with the time remaining.
- **Menu control.** The game can hide an effect or make it unselectable, separately from answering any request.
- **Typed refusals.** Error codes separate one effect's cooldown from a global cooldown, and name exhausted retry time or attempts, a conflicting effect, a value already at its minimum or maximum, no valid target, a place where spawning is not allowed, a disabled effect and an ending session.
- **Compatibility.** Receivers must accept omitted or null optional fields and ignore fields they do not know.

## What to do with it

- Put the same envelope around an agent's world-changing tools: request ID, actor, target, duration, state check, typed result.
- Build test and stop into the first version of the protocol.
- Let the game decide and explain. The requester, human or model, only asks.
- Keep three answers apart: not now, never in this session, and failed so compensate.
- Pause timed effects when the game pauses, and report the time left.
- Take actions that cannot succeed off the menu, so the agent does not keep trying them.

## Terms

- **Effect** — one purchasable change to the running game.
- **Effect class message** — a status about an effect in general, such as hidden or unselectable, not about one request.

## Caveats

- A format reference by the vendor. It says nothing about how often effects fail, how streamers feel about them, or abuse.
- Cooldown lengths, price scaling and the streamer's own controls are described in the vendor's [Effect Manager guide](https://crowdcontrol.live/blog/complete-guide-to-the-crowd-control-effect-manager-2026-update).
- The separate [WebSocket guide](https://developer.crowdcontrol.live/sockets/index.html), edited in December 2026, uses other status names: success, failTemporary and failPermanent.
- Date: the page's own last-updated mark.
