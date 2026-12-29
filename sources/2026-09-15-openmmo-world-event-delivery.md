---
type: source
title: "월드 이벤트 전달 범위 통일 [One delivery range for world events]"
author: "Julian-adv"
publisher: "OpenMMO repository, GitHub"
url: https://github.com/Julian-adv/OpenMMO/blob/master/doc/WORLD_EVENT_DELIVERY.md
published: 2026-09-15
ingested: 2026-12-29
kind: docs
read: full
concepts: [worlds-open-to-agents]
---

# 월드 이벤트 전달 범위 통일 [One delivery range for world events]

**In one line:** Let the server keep, for each connection, the set of nearby things it has been told about, and send enter, update, leave and delete for that set to people and agents alike.

## What it says

- [implemented, not load-tested] One radius, 32 m, decides which nearby changes any client of this online role-playing world receives. The agent client's own 27 m perception filter was removed, so the model sees what the connection receives.
- A thing that comes into range is sent whole (Enter), then as changes (Update), then as Leave when out of range or Delete when gone from the world.
- Messages fall into classes: lasting nearby state, one-off nearby effects, changeable terrain, static layout, personal results, and global services. A command's result goes to its sender, its visible effect to subscribers. An unclassified message is never broadcast by default.
- The position and shape of the thing choose the recipients, not the position of whoever acted. A move is delivered if its start or its target is in range.
- On entry a client gets the current state, such as an open door or music in progress. Past attacks and notes are not replayed.
- A world epoch changes at each server restart, each connection has a generation and a sequence number, and each subject has a revision. A gap makes the client ask for a fresh full snapshot.
- Terrain bodies left the socket on September 16. It now carries paths and hashes, and clients fetch the files over HTTP.
- An event body is serialised once and shared. Recipients grow with the square of the radius, so 64 m would reach about four times as many as 32 m.
- The September 15 run passed 968 server, 296 agent-client and 1,022 web tests, among others.

## What to do with it

- Compute on the server what an agent may perceive, and send that as state plus changes.
- Send current state on entry and after a reconnect. Do not make an agent rebuild the world from old events.
- Keep command results apart from nearby events.
- Add a sequence per connection and a revision per subject from the start.
- Count recipients before widening a radius.

## Terms

- **AOI (area of interest)** — the set of subjects a connection currently receives.
- **revision** — a per-subject version that stops late or reordered answers from restoring old state.
- **ResyncWorld** — the client's request for a new full snapshot.

## Caveats

- Korean document, read in our own translation.
- Production load was not measured; test counts show correctness, not capacity.
- The date is that of the first implementation; the text read includes later changes, among them protocol 83.
- 32 m suits this game's camera and density.
- It covers delivery to the client. How the game's own characters queue events for the model is in [their plan](2026-11-02-openmmo-npc-agent-client.md), and the rules for agents from outside are in [equal access](2026-07-22-openmmo-remote-agent-parity.md).
