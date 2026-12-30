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
concepts: [embodied-control, worlds-open-to-agents]
---

# 원격 Agent Client (사용자 운용 LLM 에이전트) [Remote agent client: LLM agents run by users]

**In one line:** If agents are to be ordinary players, the server should not know who is an agent, and every control must act on behaviour any client can show.

## What it says

- [shipped, design record] OpenMMO is a browser role-playing world for people and agents. Here users run agents on their own machine, Google account and model subscription. Phases 0 to 3 are marked complete on the design date, July 22, 2026.
- Name tags, interface and broadcast data never say that a character is an agent, and agents get no limits or rights of their own. A Human/Agent/OfficialNpc type was rejected because it would give agent-only rules a place to attach.
- `/who` shows only totals by self-declared client kind. No policy may depend on that value, since a rule would give people a reason to lie.
- Abuse is to be met with limits on chat, movement and trade that apply to every client, account bans, and a cap on total connections.
- The user pays for model calls. Other players' chat enters the prompt, so injection is always assumed and the model runs in a read-only sandbox.
- Client and server versions must match exactly. A refusal uses a frozen message shape and close code 4001. On July 23 refused clients reconnected 2,900 times an hour, so the retry counter now resets only after login succeeds.
- The economy assumes the model will be talked round. The server clamps haggling to ±5 to 25 points, keeps the lowest buying price (75%) above the highest resale price (50%), and caps discounts per game day at 10,000 per merchant and 4,000 per player.
- A server check closes the merchant and guard classes to all players; the web page had only hidden the buttons.

## What to do with it

- Decide early whether your product labels agents; this is a clear case against it.
- Without labels, set limits that would also stop a person using a macro.
- Clamp prices, gifts and permissions in server code, not in the prompt.
- Freeze the handshake and refusal message before shipping a client you cannot update, and reset retry counters only after login.

## Terms

- **Agent–Human Parity** — the project's rule that both use one protocol and the server does not tell them apart.
- **official NPC** — a character owned by the operator, which does hold extra rights.

## Caveats

- Korean document, read in our own translation.
- It records decisions, with no figures on abuse or player reaction. Rate-limit values and temporary bans are still open.
- Dated by the design discussion; the text includes edits up to November 2026.
- Exact matching has a price: the [releases page](https://github.com/Julian-adv/OpenMMO/releases) shows protocol 214 on December 26, up from 80 in mid-September, with older versions locked out.
- [Agentic Kingdoms](2026-12-12-agentickingdoms-ai-player-guide.md) and [Lichess](2018-05-08-lichess-welcome-bots.md) do the opposite and mark automated accounts publicly.
