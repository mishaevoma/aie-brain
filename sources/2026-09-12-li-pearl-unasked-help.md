---
type: source
title: "Oops, Not Now: PEARL, a RAG-Based Support Agent for Gameplay and What Players Want from AI Help"
author: "Jiahong Li, Sai Siddartha Maram, Atieh Kashani, Ulia Zaman, Zhiyu Lin, Cameron Marano, Roger Azevedo, Jichen Zhu, Magy Seif El-Nasr"
publisher: "University of California Santa Cruz, University of Central Florida and IT University of Copenhagen; IEEE Conference on Games 2026; arXiv"
url: https://arxiv.org/abs/2609.13718
published: 2026-09-12
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation]
---

# Oops, Not Now: PEARL, a RAG-Based Support Agent for Gameplay and What Players Want from AI Help

**In one line:** A helper that commented on every move was minimised or abandoned by at least five of ten players, although several of them liked the same explanations when they had asked for them.

## What it says

- **Setting** [demo]. A puzzle game that teaches parallel programming. The helper reads the current board, finds annotated advice and similar boards from other players, and lets a language model explain them. The other condition was a plain view of what the community had built.
- **Unasked by default.** The helper spoke after every new link a player placed, without a pause between messages and without a limit. It could be switched off in a side panel.
- **Reaction.** Four of ten named the interruptions as a clear negative: it "pops up" after each action, tells the answer before the question, and comments on changes that are not finished. The authors compare it to Clippy.
- **The content was rarely the problem.** Four of ten saw the two tools as complementary, and valued that the helper already knew their board.
- **Stale and generic lines cost trust.** One message referred to a piece that had already been removed. Three players found the answers repetitive.
- **When help is wanted.** Mostly after repeated failure. How much is wanted depends on how close the player is: a hint when nearly there, a full explanation when lost.
- **Autonomy.** Two players said that unasked help spoils the fun.

## What to do with it

- Default to being available, not to speaking. Offer help after repeated failure or a long standstill.
- Give every unprompted remark a cooldown and a limit per session.
- Check just before speaking that the thing you mention still exists.
- Wait until a change is finished before commenting on it.
- Let players switch unasked remarks off without losing the helper.

## Terms

- **proactive delivery** — help that arrives without being requested.

## Caveats

- Ten participants with a computer science background, one game, 20 minutes with each tool. A qualitative study without statistics.
- The two tools differ in form as well as in timing, so the effect of timing alone is not isolated.
- This is a tutor in a puzzle. A teammate who calls out danger is a different case: in [PUBG Ally's beta](https://arxiv.org/abs/2609.29837) some players praised unasked warnings.
- Advice on cooldowns and limits is this note's; the authors recommend passive availability.
- Dated by arXiv version 1.
