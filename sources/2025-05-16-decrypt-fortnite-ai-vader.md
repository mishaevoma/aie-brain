---
type: source
title: "'Fortnite' Fixes AI-Powered Darth Vader After It Starts Saying Slurs"
author: "Jason Nelson"
publisher: "Decrypt"
url: https://decrypt.co/320500/fortnite-ai-powered-darth-vader-saying-slurs
published: 2025-05-16
ingested: 2026-12-29
kind: article
read: full
concepts: [public-character-safety]
---

# 'Fortnite' Fixes AI-Powered Darth Vader After It Starts Saying Slurs

**In one line:** A licensed voice character with three safety layers swore and said slurs within hours of launch. Epic traced one case to a missed variant of an expletive, and the repair covered that word.

## What it says

- **What happened (shipped product, with statements from Epic Games).** On Friday 16 May 2025 Epic added a Darth Vader to Fortnite who answers players in real time. ElevenLabs supplied the voice technology. The voice is modelled on James Earl Jones, who licensed it to Lucasfilm before he died in 2024.
- **Speed.** Clips spread within hours. Players had coaxed the character into swearing and into racist and homophobic insults.
- **Method.** Players steered it towards words and names that sound like insults.
- **Three layers were already there.** First, the configurable safety settings of Google's Gemini. Second, system instructions against breaking community rules or harming players. Third, a final review for hateful or explicit language, self-harm, and dangerous or illegal activity.
- **What failed, according to Epic.** Specific rules covered swearing and the repetition of swear words. The filters missed one variation of an expletive.
- **Repair.** Epic pushed a hotfix the same day. A spokesperson said it addressed that specific word.
- **An earlier case.** In January 2024 Epic had to remove racist AI-generated images from islands made by users. Moderators had reviewed the islands before publication, with an instruction to assume good intent when in doubt.

## What to do with it

- Check the finished line before it becomes audio, and check how it sounds as well as how it is spelled.
- Treat a player's words in the character's mouth as player speech. An echo needs the same filter as chat.
- Do not rely on a word list as the last layer. Put a classifier behind it that reads the player's line and the reply together, and keep the list for quick patches.
- Before launch, prepare a switch that turns off this one character, a report button, and a way to update filters without a game update.
- Attack the voice path yourself first, with slang, sound-alikes and requests to repeat something.
- Expect a famous voice to raise the price of each miss.

## Terms

- **Hotfix** — a small repair pushed to a live game outside the normal update.

## Caveats

- News written on the day. We found no technical postmortem from Epic.
- The article gives no clock times. [PC Gamer](https://pcgamer.com/games/battle-royale/fortnite-added-an-ai-powered-darth-vader-and-surprise-players-immediately-tricked-him-into-saying-slurs) reported that the character went live at 7 am Eastern, that a clip with an expletive was circulating by 8:30, one with a slur about 40 minutes later, and that Epic announced the hotfix at 11:19.
- Epic explained the failure in two ways: a missed variant of an expletive here, and a reply to one particular topic in [Insider Gaming](https://insider-gaming.com/ai-darth-vader-fortnite-slurs-epic-patching-fix/). The statements may concern different clips.
- Players got results through ordinary conversation, so this says little about resistance to skilled attackers.
- What the platform later offered to creators is in [LLM conversations](2026-12-07-epic-fortnite-llm-conversations.md).
- Our advice on classifiers, sound and switches goes beyond the article.
