---
type: source
title: "Time to Talk: LLM Agents for Asynchronous Group Communication in Mafia Games"
author: "Niv Eckhaus, Uri Berger, Gabriel Stanovsky"
publisher: "Hebrew University of Jerusalem and University of Melbourne; Findings of EMNLP 2025, arXiv"
url: https://arxiv.org/abs/2506.05309
published: 2025-06-05
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation]
---

# Time to Talk: LLM Agents for Asynchronous Group Communication in Mafia Games

**In one line:** Ask "should I speak now?" in a separate, frequent, tiny model call, and steer the answer by comparing the agent's share of messages with an equal share for each player.

## What it says

- **The setting is a live group chat with no turns.** 33 text games of Mafia with 93 human participants, 7 to 12 players a game, about 15 minutes each. One player was an AI. People knew that, but not which one.
- **Two modules.** A scheduler reads the chat with its timestamps, the persona and the goal, and may output only `<wait>` or `<send>`. In the paper's example it is asked once a second. Only after `<send>` does a generator write the message, limited to 25 tokens.
- **A share of the talk as thermostat.** If the agent has sent less than 1/n of the messages, with n the players still active, its next scheduler prompt encourages it to speak. Above that share, the prompt asks it to let others have their turn.
- **Typing time.** The message is held back for one second per word.
- **Amount of talk.** Per daytime phase people sent 4.23 messages, the Llama 3.1 8B agent 4.28 and the Llama 3.3 70B agent 2.95.
- **Being spotted.** 14.86% of players picked out the 70B agent, about the rate of a random guess (14.92%). For the 8B agent it was 59.6%. Players rated the timing of the 70B agent 4.34 out of 5.
- **Content gave more away than timing.** Agent messages were longer (10.67 and 6.57 words against 3.97), and a simple classifier separated them from human ones almost perfectly.
- **Talking too much costs.** The most talkative player in a phase was the most likely to be voted out.

## What to do with it

- Split "when" from "what". The gate can be a small model with two allowed outputs; pay for the writer only when the gate opens.
- Give every character a talk budget that depends on how many are present, and recompute it when somebody joins or leaves.
- Cap message length. In group chat, long answers give the bot away.
- Delay text on purpose only where the character is meant to pass as a person typing.

## Terms

- **scheduler and generator** — the module that decides when to speak and the one that decides what to say.

## Caveats

- Text only, one agent per game. Several agents that share this rule could still answer in the same second.
- No version without the talk-share rule was tested, so its separate effect is unknown.
- No cost or latency is reported. Polling every second for every character adds up.
- Ratings were given after the agent had been revealed. The 70B result rests on 12 games.
- Dated by arXiv version 1; version 2 (20 September 2025) was read, appendix sampled.
