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

- **Status.** Creators got the feature as an experiment on 16 April 2026 and could publish islands with it from 30 July 2026.
- **Models.** `gemma-4-26b-npc-v1`, Epic's hosted version of Google's Gemma 4 26B A4B, writes the lines and Eleven v4 Turbo speaks them. In Epic's internal tests the median wait from the player's speech to the reply was 1 second, against 1.8 seconds with Gemini 3.1 Flash-Lite, and structured-output errors fell from 8% to 6%. Every island moves over on 1 March 2027.
- **Typed output.** The creator defines a struct in Verse and describes each field for the model with `@ai_description`. `RegisterAction` attaches a named side output to the session, optionally required in every reply. `Prompt` asks for a struct directly.
- **Memory.** The session keeps and compacts its own history and is cleared after each round. Personas in the same voice channel share conversation history.
- **Moderation order.** `StartSayEvent` fires before moderation has finished. `CommitSayEvent` carries the final line, either the original or a canned replacement.
- **Failure.** Timeouts, throttling, moderation and character limits are separate errors.
- **Example.** The official template is a car sale. Game code draws the buyer's budget at random and writes it into the prompt; the model reports whether a deal was struck and at what price.
- **Limits.** English only, voice only, not on brand islands. Rule 1.22 bans medical or mental-health advisers, romantic partners and attempts to get round the safety layer. Children need a parent's permission. Epic says it stores no player audio.

## What to do with it

- Treat model fields as proposals. In the template code shown, the reported price becomes the accepted offer with no visible check against the budget. Clamp such values yourself.
- Attach captions and game effects to the event that follows moderation.
- Write a scripted line for each error type. A 6% error rate is roughly one reply in 17.
- Generate budgets, prices and secrets in code and pass them to the model.
- Keep a regression set of prompts. This platform replaced its model within eight months of launch and gave creators three months to adapt.

## Terms

- **persona** — a character definition: personality, knowledge, voice and interruption rule.
- **structured output** — a struct filled in by the model and handed to game code next to the spoken line.

## Caveats

- Documentation says what is offered, not how well it works. The pages give no price, quota or rate limit.
- Several pages were read together: personas (30 July 2026), structured output (22 September), template (1 October), the Verse reference (29 December) and the model announcement (30 November, French version).
- Some code listings were cut off in the captures, so a budget check may exist in the full script.
- In Epic's feedback thread a creator reports that harmless questions triggered advice to see a specialist (April 2026, older model). Others ask for text input.
