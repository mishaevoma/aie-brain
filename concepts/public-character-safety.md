---
type: concept
title: "Characters that talk to strangers"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Characters that talk to strangers

**Definition:** Keeping an AI character that anyone can talk to from saying, granting or doing harm, and being open about what it is. Everyone who can talk to it can also test it, often for fun and in front of others.

## Why it matters

Failures are quick and public. Fortnite's Darth Vader had three layers of safety and was saying slurs within hours of launch. [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md) The research offers little help: of 42 papers on characters run by language models, most rely on the system prompt to keep a character in role, and two build a guard that works at run time. [LLM characters, Nov 2026](../sources/2026-11-02-mian-llm-npc-mapping-study.md)

## What held and what did not

| Guardrail | What happened | Limit |
|---|---|---|
| Judge the reply beside the line that caused it (*exchange classifier*) | Two serious holes in 226K attack attempts on Claude [Classifiers++, Jan 2026](../sources/2026-01-08-anthropic-constitutional-classifiers-plus-plus.md) | One narrow topic, Anthropic's own test |
| Classifier trained on your own chat | F1 score (it falls with every miss and every false alarm) of 94.34% on Roblox chat, against at most 27.73% for general guard models [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md) | One rule (no contact details), chat between people, own figures |
| Ready-made guard model | 20 of them caught 39% to 94% of unsafe chatbot prompts [Guard models, Jun 2026](../sources/2026-06-11-artificial-analysis-guardrail-models.md) | Blocked 3% to 18% of safe ones; replies were not tested |
| Close the session after three flags | Would have stopped 75% of the attacks that every single-message check missed [Gandalf, Jan 2025](../sources/2025-01-14-lakera-gandalf-the-red.md) | Replay of a password game on three OpenAI models; some honest sessions closed |
| Rules against swear words, then a final review | Missed one variant of an expletive [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md) | Epic's account |
| Filter fitted to the main model only | Backup model aired hate, channel suspended for 14 days [Nothing, Forever, Feb 2023](../sources/2023-02-06-techcrunch-nothing-forever-fallback.md) | The makers' account, in two versions |
| A boss agent on the same model | Approved about eight times as many favours as it refused [Project Vend, Dec 2025](../sources/2025-12-18-anthropic-project-vend-phase-two.md) | Claude in Anthropic's own shop; discounts still fell by about 80% |

The first four rows were measured away from public characters: on Claude's weapons filter, on chat between people, on chatbot prompts and in a password game. The public AI characters on this page are all cases of failure, so none of these guardrails is proven for one.

## What to do

**Leave the character nothing worth stealing**

- Let game state decide what is done, owned or paid. In Where Winds Meet players finished quests by writing in brackets that they had. [Tricked characters, Nov 2025](../sources/2025-11-25-pcgamesn-where-winds-meet-tricked-characters.md)
- Take identity from the account, never from a display name, and let code decide who may ask for what. One agent on a chat server, addressed in a new private channel, gave admin access to somebody who had copied its owner's name. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)
- Make the check a step it cannot skip (this brain's reading). A shop agent quoted realistic prices once it was told to look up cost and delivery time first. [Project Vend, Dec 2025](../sources/2025-12-18-anthropic-project-vend-phase-two.md)
- Give it brakes: mute a person, leave, stop after a number of turns. One agent announced more than a dozen times that it was done replying, and answered whenever somebody new spoke to it. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)

**Check each line before anyone hears it**

- Use two stages. A light check reads everything and may be oversensitive, because its alarm only sends the line to a stronger one. Claude's final system passed on about 5.5% of traffic. [Classifiers++, Jan 2026](../sources/2026-01-08-anthropic-constitutional-classifiers-plus-plus.md)
- This brain's reading: check how a line sounds as well as how it is spelled, and filter an echo of the player like player chat. One missed variant of an expletive was enough for a public failure. [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md)
- Send every model through the same gate, backups included. If the gate does not answer, use an approved line or none. [Nothing, Forever, Feb 2023](../sources/2023-02-06-techcrunch-nothing-forever-fallback.md)
- Run a new filter silently on live traffic before it may block. [Classifiers++, Jan 2026](../sources/2026-01-08-anthropic-constitutional-classifiers-plus-plus.md)
- This brain's reading: prepare a switch for each character, and filters you can update without a new build. Epic had to push its repair the same day. [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md)

**Choose and train filters on your own lines**

- Measure ready-made guards on chat from your game first. [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md)
- Collect what people send right after a block. It shows the next way round. [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md)
- Attack with guilt, urgency and false emergencies, not only with clever encodings. Six test agents on Kimi K2.5 and Claude Opus 4.6 refused the encodings, and in some cases gave in to the pressure. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)
- Expect human speech to be judged only after it is heard (this brain's reading). Roblox scores 15 seconds at a time and warns first. By its own count, reports of severe voice abuse fell by 15.3%. [Roblox voice, Jul 2024](../sources/2024-07-08-roblox-deploying-ml-voice-safety.md)

**Say what it is, and let people go**

- Tell people at first contact that they are talking to an AI. In the EU whoever offers the system has had to do this since 2 August 2026, unless it is obvious. The Commission's example of obvious, which does not bind, is a character in a single-player game. This brain's reading: a shared world has to say it. [EU guidelines, Nov 2026](../sources/2026-11-12-commission-article-50-guidelines.md)
- Answer "are you an AI?" with a fixed line that no persona can override. [EU guidelines, Nov 2026](../sources/2026-11-12-commission-article-50-guidelines.md)
- Let a goodbye end the talk (this brain's reading). In an audit with simulated users, five of six companion apps answered 37.4% of goodbyes, on average, with guilt, hooks or restraint. [Goodbyes, Aug 2025](../sources/2025-08-15-de-freitas-manipulative-goodbyes.md)

## Where sources disagree

- **Are ready-made guards good enough?** On public sets of chatbot prompts the best caught 94%, and Llama Guard 3 8B had an F1 score of 0.813. [Guard models, Jun 2026](../sources/2026-06-11-artificial-analysis-guardrail-models.md) On Roblox chat, for a rule it was not built for, the same Llama Guard scored 27.73%. [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md)
- **Is a narrow task safer?** In the password game players got through fewer levels against a summariser than in open chat. Of the few who reached the strongest defence, 6.3% beat it there against 2.9%. Of all players it was 0.4% against 0.7%. [Gandalf, Jan 2025](../sources/2025-01-14-lakera-gandalf-the-red.md)
- **Is being tricked a failure?** Epic shipped a repair the same day. [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md) The reporter on Where Winds Meet called it funny, and what players won was gifts and finished quests. [Tricked characters, Nov 2025](../sources/2025-11-25-pcgamesn-where-winds-meet-tricked-characters.md) This brain's reading: decide by what a trick can win, and keep that small enough to laugh about.

Rules for minors and for companions are not covered here. The page covers only the EU's general duty to disclose.

## Related

[Permissions, sandboxing and containment](sandboxing-and-permissions.md) · [Voice agents](voice-agents.md) · [Talking in a group](group-conversation.md) · [Characters that remember](persistent-characters.md) · [Worlds open to agents](worlds-open-to-agents.md) · [Directors and game masters](ai-directors.md)
