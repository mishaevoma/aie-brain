---
type: source
title: "Choosing Effective Utility-Based Considerations"
author: "Mike Lewis"
publisher: "Game AI Pro 3, chapter 13, CRC Press"
url: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter13_Choosing_Effective_Utility-Based_Considerations.pdf
published: 2017-07-12
ingested: 2026-12-29
kind: article
read: full
concepts: [classical-game-ai]
---

# Choosing Effective Utility-Based Considerations

**In one line:** Score each action by multiplying a few normalised inputs, so any of them can veto it, and treat timing limits as inputs too, so characters neither flicker nor repeat themselves.

## What it says

- Describes the combat AI shipped in Guild Wars 2: Heart of Thorns, modelled on the Infinite Axis Utility System.
- Every possible action has a decision score evaluator. Each think cycle scores them all, and the best one sets the action.
- An input such as distance is clamped to a range, passed through a response curve to a value from 0 to 1, and multiplied with the others.
- A single zero rules the action out and ends its scoring. Cheap inputs go first and line-of-sight ray casts last, which the author credits with much of the performance.
- "Evade dangerous areas" uses six inputs: two on-off switches, a hazard influence map refreshed every few frames, a run-time limit, a cooldown and the character's health.
- Common switches, such as "do not interrupt a running action", are pre-filled but not hard-coded, because some design will need the exception.
- Over one hundred ready-made patterns shipped. By the author's account, designers combined them into new creatures in minutes.
- Most curves come from a small preset palette. Free-form curves belong behind an advanced mode.
- When two actions score alike, the character flips between them. A bonus for the last choice, weights, run-time limits and cooldowns help, but only move the point where flipping happens. The simplest cure is one more input on one of the actions, then reshaping curves with a slider tool.
- Rough stand-ins were good enough. A fixed time replaced a model of when invisibility wears off, and paths to every target were too expensive to check. Visible errors were rare.

## What to do with it

- Use scores where many actions compete on shades of situation, and a fixed order where a priority must always hold.
- Write "never now" as a zero, and order the checks by cost.
- Let a slow model pick a profile or shift weights. Leave per-cycle scoring to code.
- Give every action a maximum duration and a cooldown from the start.
- Build the slider tool before tuning begins.

## Terms

- **decision score evaluator (DSE)** — the set of inputs that scores one possible action.
- **consideration** — one normalised input together with its response curve.
- **response curve** — a function that turns a raw input into a score.
- **commitment bonus** — extra score for the action chosen last time.
- **influence map** — a map of how strongly threats or allies affect each place.

## Caveats

- No CPU time, think-cycle rate or character counts, and combat only.
- The "minutes" claim cites a 2015 conference talk co-presented by the author, which was not read.
- The [Halo 2 paper](2005-03-11-isla-halo-2-behaviour-tree.md) (2005) calls exact priorities by score almost impossible at twenty or more options. This chapter answers with vetoes, presets and tools.
- The advice on models is this brain's reading. The date is the book's in Crossref; the publisher's site says June 2017.
