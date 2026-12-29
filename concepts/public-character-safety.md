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
| Judge the reply beside the line that caused it (*exchange classifier*) | One serious hole in about 198K attack attempts on Claude [Classifiers++, Jan 2026](../sources/2026-01-08-anthropic-constitutional-classifiers-plus-plus.md) | One narrow topic |
| Classifier trained on your own chat | 94.34% (F1) on Roblox chat, against at most 27.73% for general guard models [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md) | One rule, own figures |
| Ready-made guard model | Caught 39% to 94% of unsafe prompts [Guard models, Jun 2026](../sources/2026-06-11-artificial-analysis-guardrail-models.md) | Blocked 3% to 18% of safe ones |
| Close the session after three flags | Stopped 75% of the attacks that every single-message check missed [Gandalf, Jan 2025](../sources/2025-01-14-lakera-gandalf-the-red.md) | Some honest sessions closed |
| Word rules as the last layer | Missed one variant of a word [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md) | Quick to patch |
| Filter fitted to the main model only | Backup model aired hate, channel suspended for 14 days [Nothing, Forever, Feb 2023](../sources/2023-02-06-techcrunch-nothing-forever-fallback.md) | |
| A boss agent on the same model | Approved about eight times as many favours as it refused [Project Vend, Dec 2025](../sources/2025-12-18-anthropic-project-vend-phase-two.md) | |

## What to do

**Leave the character nothing worth stealing**

- Let game state decide what is done, owned or paid. In Where Winds Meet players finished quests by writing in brackets that they had. [Tricked characters, Nov 2025](../sources/2025-11-25-pcgamesn-where-winds-meet-tricked-characters.md)
- Take identity from the account, never from a display name, and let code decide who may ask for what. Agents on a chat server gave admin access to somebody who had copied their owner's name. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)
- Make the check a step it cannot skip. A shop agent quoted realistic prices once it had to look up cost and delivery time first. [Project Vend, Dec 2025](../sources/2025-12-18-anthropic-project-vend-phase-two.md)
- Give it brakes: mute a person, leave, stop after a number of turns. One agent announced more than a dozen times that it would stop answering a persistent user, and went on. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)

**Check each line before anyone hears it**

- Use two stages. A light check reads everything and may be oversensitive, because its alarm only sends the line to a stronger one. Claude's final system passed on about 5.5% of traffic. [Classifiers++, Jan 2026](../sources/2026-01-08-anthropic-constitutional-classifiers-plus-plus.md)
- Check how a line sounds as well as how it is spelled, and filter an echo of the player like player chat. [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md)
- Send every model through the same gate, backups included. If the gate does not answer, use an approved line or none. [Nothing, Forever, Feb 2023](../sources/2023-02-06-techcrunch-nothing-forever-fallback.md)
- Run a new filter silently on live traffic before it may block. [Classifiers++, Jan 2026](../sources/2026-01-08-anthropic-constitutional-classifiers-plus-plus.md)
- Prepare a switch for each character and filters you can update without a new build. [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md)

**Choose and train filters on your own lines**

- Measure ready-made guards on chat from your game first. [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md)
- Collect what people send right after a block. It shows the next way round. [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md)
- Attack with guilt, urgency and flattery, not only with clever encodings. The agents on the chat server refused the encodings and gave in to the pressure. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)
- Expect human speech to be judged only after it is heard. Roblox scores 15 seconds at a time and warns first, and reports of severe voice abuse fell by 15.3%. [Roblox voice, Jul 2024](../sources/2024-07-08-roblox-deploying-ml-voice-safety.md)

**Say what it is, and let people go**

- Tell people at first contact that they are talking to an AI. In the EU this has been law since 2 August 2026. The game exemption covers single-player games where it is obvious, so a shared world has to say it. [EU guidelines, Nov 2026](../sources/2026-11-12-commission-article-50-guidelines.md)
- Answer "are you an AI?" with a fixed line that no persona can override. [EU guidelines, Nov 2026](../sources/2026-11-12-commission-article-50-guidelines.md)
- Let a goodbye end the talk. Five companion apps answered 37.4% of goodbyes with guilt, hooks or restraint. [Goodbyes, Aug 2025](../sources/2025-08-15-de-freitas-manipulative-goodbyes.md)

## Where sources disagree

- **Are ready-made guards good enough?** On public test sets the best caught 94%. [Guard models, Jun 2026](../sources/2026-06-11-artificial-analysis-guardrail-models.md) On one platform's chat the same kind of model was close to useless for that platform's rule. [Roblox PII, Nov 2025](../sources/2025-11-04-roblox-pii-classifier.md)
- **Is a narrow task safer?** Players got through fewer levels against a summariser than in open chat, yet the strongest defence fell more often there: 6.3% against 2.9%. [Gandalf, Jan 2025](../sources/2025-01-14-lakera-gandalf-the-red.md)
- **Is being tricked a failure?** Epic shipped a repair the same day. [Fortnite's Vader, May 2025](../sources/2025-05-16-decrypt-fortnite-ai-vader.md) The reporter on Where Winds Meet called it funny, and only small gifts were lost. [Tricked characters, Nov 2025](../sources/2025-11-25-pcgamesn-where-winds-meet-tricked-characters.md) This brain's reading: decide by what a trick can win, and keep that small enough to laugh about.

Rules for minors and companions change by country and by month. This page covers one of them, in the EU.

## Related

[Permissions, sandboxing and containment](sandboxing-and-permissions.md) · [Voice agents](voice-agents.md) · [Talking in a group](group-conversation.md) · [Characters that remember](persistent-characters.md) · [Worlds open to agents](worlds-open-to-agents.md) · [Directors and game masters](ai-directors.md)
