---
type: source
title: "GDC 2005 Proceeding: Handling Complexity in the Halo 2 AI"
author: "Damian Isla"
publisher: "Game Developer (Gamasutra), GDC 2005 proceedings, Bungie"
url: https://www.gamedeveloper.com/programming/gdc-2005-proceeding-handling-complexity-in-the-i-halo-2-i-ai
published: 2005-03-11
ingested: 2026-12-29
kind: article
read: full
concepts: [classical-game-ai]
---

# GDC 2005 Proceeding: Handling Complexity in the Halo 2 AI

**In one line:** A tree of small behaviours with yes-or-no relevance tests and a fixed priority order scales to dozens of behaviours, because a behaviour's place in the tree decides as much as its own condition does.

## What it says

- Halo 2 (shipped) runs its characters on a hierarchical state machine or behaviour tree, strictly a directed acyclic graph, since one behaviour can sit in several places. The core graph has about 50 behaviours, and the AI must run at 30 Hz or more.
- Complexity is paid for in four ways: actions that flip back and forth, characters the player cannot read, run time, and a team that can no longer reason about its own system.
- Scoring did not scale. Tuning decimal scores to get exact priorities works for two or three options and is close to impossible for twenty or more, so relevance became a binary test. Most parents walk a priority list: the first child that can run wins, and a higher sibling may interrupt it on a later tick.
- Exceptions are written as "impulses", small triggers that point at a full behaviour. "Enter vehicle" ranks below "fight", but an impulse above both fires when the player is already in the vehicle.
- Events propose, they do not command. When a leader dies, the event handler adds a flee impulse at one point in the tree for one or two seconds, so every higher-priority behaviour is still consulted first.
- Shared conditions, such as vehicle role and alertness, are tested first as a bit vector, which locks or unlocks whole branches.
- Keeping state only for running behaviours cut estimated storage for 100 characters from about 192K to 25K. The cost then grows with tree depth, not behaviour count.
- Characters act on "props", their own perception-filtered records of targets, which can be wrong.
- Designers steer with orders (where to fight, with triggers) and styles (allowed and forbidden behaviours). A bad style can leave nothing to run, so designers choose from a small library that the lead designer and AI programmer have approved.
- Three parameters across about 115 behaviours and 30 character types would be 10,350 numbers, so character files inherit from a parent and store only differences.

## What to do with it

- Treat a slow planner or language model like the event handler: let it add a time-limited option at a known priority, never seize control.
- Keep survival and reaction branches above that insertion point.
- Use binary tests and fixed order where priorities must be exact. Save scores for choices among a few similar options.
- Offer allow-lists as the control surface, and check that every list leaves something runnable.
- Keep each character's beliefs separate from the true world state.
- Register every hack in one global list.

## Terms

- **relevancy** — a behaviour's own test of whether it may run now.
- **behaviour impulse** — a lightweight trigger that refers to a full behaviour.
- **stimulus behaviour** — a behaviour or impulse that an event adds to the tree for a short time.
- **dithering** — rapid flipping between actions.
- **prop** — a character's internal record of a target.
- **style** — the behaviours an order permits and forbids.

## Caveats

- From 2005 and the original Xbox. The memory figures are estimates from assumed averages, and there are no CPU timings.
- Written by the system's author, with no account of what failed after release.
- Later games shipped scored selection at scale ([Dragon Age: Inquisition](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter31_Behavior_Decision_System_Dragon_Age_Inquisition%E2%80%99s_Utility_Scoring_Architecture.pdf), [Guild Wars 2: Heart of Thorns](2017-07-12-lewis-utility-considerations.md)), so the verdict on scores is contested.
- The points about language models are this brain's reading. The date is the one on the Game Developer page.
