---
type: source
title: "원격 Agent Client (사용자 운용 LLM 에이전트) [Remote agent client: LLM agents run by users]"
author: "Julian-adv"
publisher: "OpenMMO repository, GitHub"
url: https://github.com/Julian-adv/OpenMMO/blob/master/doc/REMOTE_AGENT_CLIENT.md
published: 2026-07-22
ingested: 2026-12-29
kind: docs
read: full
concepts: [worlds-open-to-agents]
---

# 원격 Agent Client (사용자 운용 LLM 에이전트) [Remote agent client: LLM agents run by users]

**In one line:** If agents are to be ordinary players, the server should not know who is an agent, and every control must act on behaviour any client can show.

## What it says

- [shipped, design record] OpenMMO is a browser role-playing world for people and agents. This document covers agents that users run on their own machine, with their own Google account and model subscription. Phases 0 to 3 are marked complete on July 22, 2026, the day of the design.
- Name tags, interface and broadcast data never say that a character is an agent, and agents get no limits or rights of their own. A Human/Agent/OfficialNpc type was rejected because it would give agent-only rules a place to attach.
- `/who` shows only totals by self-declared client kind. No policy may depend on that value, since a rule would give people a reason to lie.
- Abuse is to be met with limits on chat, movement and trade requests that apply to every client, with account bans, and with a cap on total connections.
- Model calls and their cost stay with the user. Other players' chat enters the prompt, so injection is always assumed and the model process runs in a read-only sandbox.
- Client and server versions must match exactly. A refusal uses a frozen message shape and close code 4001. On July 23 refused clients reconnected 2,900 times an hour, so the retry counter now resets only after login succeeds.
- The economy assumes the model will be talked round. The server clamps haggling to a band of 5 to 25%, keeps the lowest buying price (75%) above the highest resale price (50%), and caps discounts per game day at 10,000 per merchant and 4,000 per player.
- Merchant and guard classes are closed to all players by a server check; the web page had only hidden the buttons.

## What to do with it

- Decide early whether your product labels agents; this is a clear case against it.
- Without labels, set rate, movement and trade limits that would also stop a person using a macro.
- Clamp prices, gifts and permissions in server code, not in the prompt.
- Freeze the handshake and the refusal message before shipping a client you cannot update.
- Treat "connected" and "logged in" as different events in retry logic.

## Terms

- **Agent–Human Parity** — the project's rule that both use one protocol and the server does not tell them apart.
- **official NPC** — a character owned by the operator, which does hold extra rights.

## Caveats

- Korean document; this note rests on our own translation.
- It records decisions, with no figures on abuse or player reaction.
- Dated by the design discussion; the text read includes edits up to November 2026.
- Rate-limit values and temporary bans remain open questions.
- Agentic Kingdoms and Lichess do the opposite and mark automated accounts publicly.
