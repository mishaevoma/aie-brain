---
type: source
title: "Protocol [StarCraft II client API]"
author: "Blizzard Entertainment"
publisher: "s2client-proto repository, GitHub"
url: https://github.com/Blizzard/s2client-proto/blob/master/docs/protocol.md
published: 2017-11-13
ingested: 2026-12-29
kind: docs
read: full
concepts: [tool-design, worlds-open-to-agents]
---

# Protocol [StarCraft II client API]

**In one line:** One game state with three interchangeable ways to see it and act on it, and a choice between a clock that waits for the players and one that does not.

## What it says

- [shipped] This is Blizzard's interface for programs that play StarCraft II: protobuf messages over a WebSocket. Requests are queued and answered in order.
- There are two clocks. In single-step mode the simulation moves only when every player asks for a step, so slow thinking costs nothing. In realtime mode it runs by itself at 22.4 game loops per second.
- Three functionally equal interfaces can run together: raw data for scripted bots and replay analysis, feature layers for learned agents, and the rendered image a person sees.
- The raw interface drops the camera and unit selection. Its observation holds the state of every unit visible to the player, and orders name units directly.
- Failed actions surface in two places. An order that fails the first check, for lack of resources for example, is reported at once in the action response. One that fails later, such as a building site found blocked on arrival, is reported in an observation.
- A separate query request supports checking an action before it is sent.
- Every response carries the application's state. A request that does not fit it gets an empty response with only an error.
- With a fixed random seed the simulation is fully deterministic. Otherwise unit update order is randomised, so two orders on the same frame are settled by chance.
- Action rate has a definition: an order with a target counts 2; an order without one, a selection or a control-group action counts 1. The effective rate leaves out actions with no effect.

## What to do with it

- Offer a stepped clock for tests and a running clock for play, and say which one a result came from.
- Report "refused now" and "failed later" as separate outcomes, and tie the late one to the order that caused it.
- Give agents a cheap legality check.
- Keep several observation formats over one state, so scripted, learned and language-model players can share a game.
- Define how actions are counted before setting a cap.

## Terms

- **GameLoop** — one fixed step of simulated time.
- **feature layer** — a simplified image of one aspect of the map or screen.
- **EPM** — effective actions per minute.

## Caveats

- The document is old. Repository history gives a first commit on 2017-07-22 and the last change on 2017-11-13, which is the date used here.
- It describes a game client under the bot author's control. It says nothing about accounts, abuse or shared online worlds.
- The raw interface shows more at once than a person can see. [AlphaStar's authors](https://storage.googleapis.com/deepmind-media/research/alphastar/AlphaStar_unformatted.pdf) later added a camera limit and a cap of 22 non-duplicate actions per five seconds.
