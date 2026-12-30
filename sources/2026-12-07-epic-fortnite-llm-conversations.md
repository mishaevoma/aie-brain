---
type: source
title: "LLM Conversations in Unreal Editor for Fortnite"
author: "Epic Games"
publisher: "Epic Developer Community, Fortnite Documentation"
url: https://dev.epicgames.com/documentation/en-us/fortnite/llm-conversations-in-unreal-editor-for-fortnite
published: 2026-12-07
ingested: 2026-12-29
kind: docs
read: full
concepts: [group-conversation, voice-agents]
---

# LLM Conversations in Unreal Editor for Fortnite

**In one line:** A hosted character model whose replies can carry typed fields into game code, so speech and game effect arrive together, while checking the values stays the creator's job.

## What it says

- **Status.** Creators got the feature as an experiment on [16 April 2026](https://forums.unrealengine.com/t/bring-npcs-to-life-with-ai-powered-conversations/2715854). Epic set [30 July 2026](https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite) as the day from which islands with it could be published.
- **Models.** `gemma-4-26b-npc-v1`, Epic's hosted version of Google's Gemma 4 26B A4B, writes the lines and Eleven v4 Turbo speaks them. From 1 March 2027 every island uses it. Speed and error rates are in [the announcement of the model](2026-11-30-epic-npc-dialogue-model-switch.md).
- **Typed output.** The creator defines a struct in Verse and [describes each field](https://dev.epicgames.com/documentation/fortnite/drive-gameplay-with-structured-output-in-unreal-editor-for-fortnite?lang=en-US) for the model with `@ai_description`. In the [session class](https://dev.epicgames.com/documentation/en-us/fortnite/verse-api/unrealenginedotcom/conversations/ai_session), `RegisterAction` attaches a named side output, optionally required in every reply, and `Prompt` asks for a struct directly.
- **Memory.** The session [compacts its own history](https://dev.epicgames.com/documentation/en-us/fortnite/verse-api/unrealenginedotcom/conversations/ai_session) and is [cleared after each round](https://dev.epicgames.com/documentation/en-us/fortnite/developing-personas-overview-in-unreal-editor-for-fortnite). Personas in the same voice channel [share conversation history](https://dev.epicgames.com/documentation/en-us/fortnite/verse-api/unrealenginedotcom/conversations/persona_component).
- **Moderation order.** `StartSayEvent` fires before moderation has finished. `CommitSayEvent` carries the final line, either the original or a canned replacement. Both are on the [persona component](https://dev.epicgames.com/documentation/en-us/fortnite/verse-api/unrealenginedotcom/conversations/persona_component).
- **Failure.** Timeouts, throttling, moderation and character limits are [separate errors](https://dev.epicgames.com/documentation/en-us/fortnite/verse-api/unrealenginedotcom/conversations).
- **Example.** The [official template](https://dev.epicgames.com/documentation/fortnite/llm-game-mechanics-with-verse-in-fortnite?lang=en-US) is a car sale. Game code draws the buyer's budget at random and writes it into the prompt; the model reports whether a deal was struck and at what price.
- **Limits.** English only, by voice chat, and [not on brand islands](https://dev.epicgames.com/documentation/en-us/fortnite/developing-personas-overview-in-unreal-editor-for-fortnite). [Rule 1.22](https://legal.epicgames.com/fortnite/developer-rules) bans medical or mental-health advisers, romantic partners and attempts to get round the safety layer. Children need a parent's permission. Epic says it stores no player audio, and a text log of the talk only when a player reports a character.

## What to do with it

- Treat model fields as proposals. In the template code shown, the reported price becomes the accepted offer with no visible check against the budget. Clamp such values yourself.
- Attach captions and game effects to the event that follows moderation.
- Write a scripted line for each error type.
- Generate budgets, prices and secrets in code and pass them to the model.

## Terms

- **persona** — a character definition: personality, knowledge, voice and interruption rule.
- **structured output** — a struct filled in by the model and handed to game code next to the spoken line.

## Caveats

- Documentation says what is offered, not how well it works. The pages give no price, quota or rate limit.
- The address above is the overview page, which covers models, voices, language and parental control. Everything else comes from the pages linked beside it: personas (30 July 2026), structured output (22 September), template (1 October), rules (5 December) and the Verse reference (read on 29 December).
- Some code listings were cut off in the captures, so a budget check may exist in the full script.
- In Epic's [feedback thread](https://forums.unrealengine.com/t/conversations-feedback-thread/2651416) a creator reports that harmless questions triggered advice to see a specialist (April 2026, older model). Others ask for text input.
- An earlier talking character on this platform failed in public within hours: [Darth Vader](2025-05-16-decrypt-fortnite-ai-vader.md).
