---
type: source
title: "Agent Client 기획 [Agent client plan]"
author: "Julian-adv"
publisher: "OpenMMO repository, GitHub"
url: https://github.com/Julian-adv/OpenMMO/blob/master/doc/AGENT_CLIENT.md
published: 2026-11-02
ingested: 2026-12-29
kind: docs
read: full
concepts: [embodied-control, group-conversation, persistent-characters, real-time-agents, voice-agents]
---

# Agent Client 기획 [Agent client plan]

**In one line:** How an open-source online world runs its own characters on language models: one lasting process holds the body, model calls wait in a queue sorted by urgency, and the prompt is written only when a call may start.

## What it says

- **Split (in use, design record).** The model decides intent and talk. The agent client walks, fights, opens doors and keeps state. The server simulates and checks rights. The model names a place or a floor, never a coordinate per frame.
- **Turned around.** At first an outside model steered the character through MCP tools. That was removed on 30 March 2026. Now the character's own program writes the prompt and calls a model, and nothing outside can steer it.
- **Queue.** Urgent goes before routine, and routine before idle, with four calls at a time. Urgent means a player used the character's name, whispered, traded or hit it. Talk between characters is only stored as context, except in staged meetings, where it is urgent.
- **Fresh prompt.** Waiting requests hold no prompt. It is built from the newest state when a slot opens. A routine request that waited 60 seconds is dropped, and so are ordinary events of that age.
- **Running calls are not cut off.** Later events go into the next one. A call that hangs is stopped after 120 seconds, so that it cannot block the others.
- **How often.** By default every 5 seconds while something happens, every 3,600 when nothing does. No calls while the character sleeps or while no player is near, unless a character is set to be always active.
- **Only the differences.** All Codex characters share one lasting process, each with its own thread. The first turn carries the full state, later ones the lines that changed. If that list is longer than the state, the state is sent. A thread starts over after 20 turns or 32,000 tokens, and after any failed or unreadable reply.
- **Reasoning effort.** On 27 August 2026 the same merchant prompt took 10 seconds at low effort, 11 at medium and over 200 at the highest, through Codex; the model is not named.
- **Reflexes with human delay.** In fishing, code strikes when the fish bites, after a reaction time set to a person's. The model only starts and stops.
- **Transcripts** hold players' chat, so they are deleted after three days.

## What to do with it

- Keep one process alive per world, not one per action.
- Build the prompt at the last moment, and give waiting requests an age limit.
- Let a name, a hit or a trade jump the queue. Let the rest wait for the next regular turn.
- Do not spend calls on characters nobody can see.
- Pin the reasoning effort in each request, or a setting in someone's home folder decides it.

## Terms

- **urgent, routine, idle** — the three classes of model call in the queue.

## Caveats

- Korean document, read in our own translation. It is undated; the date is the latest one in the text.
- It gives settings and no results: nothing on cost, on typical waits or on what players think.
- Ten seconds for a turn through a coding agent is slow for talk. The program can also call model APIs directly. The one sample log line shows 1.83 seconds and does not say through which route.
- Which events reach a client at all is in [the delivery range](2026-09-15-openmmo-world-event-delivery.md).
