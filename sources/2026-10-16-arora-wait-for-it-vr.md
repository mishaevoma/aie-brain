---
type: source
title: "Wait for It: A Component-Level Analysis of Latency Feedback Mechanisms for LLM Agents in VR"
author: "Pratham Arora, Abhinav Lodha, Siddharth Siddharth"
publisher: "Plaksha University, arXiv"
url: https://arxiv.org/abs/2610.23336
published: 2026-10-16
ingested: 2026-12-29
kind: paper
read: full
concepts: [voice-agents]
---

# Wait for It: A Component-Level Analysis of Latency Feedback Mechanisms for LLM Agents in VR

**In one line:** When a character needs a few seconds to think, let its body show it; in a small virtual reality study thinking gestures beat a loading spinner and random "hmm" sounds, though the study could not prove them better than doing nothing special.

## What it says

- **Setup.** 18 people, mostly students, each talked to the same character in a virtual café under four conditions: no feedback, spoken fillers picked at random, a spinner above the head, and gestures such as tapping fingers or a thoughtful pose. The character ran on Gemini 2.5 Flash in Unity on a Quest 2 headset.
- **The wait was real.** Replies took 1.5 to 4.0 seconds, about 2 seconds on average, with no reliable difference between conditions.
- **Gestures made the character seem more alive.** 4.22 of 5, against 3.39 with the spinner and 3.44 with fillers. Both differences held after correction.
- **The spinner cost humanness.** 3.00 against 3.83 with gestures. People said it did not belong in the scene.
- **Gestures distracted least.** 1.89, against 2.67 for the spinner and 2.78 for fillers.
- **The wait felt shorter** with gestures (median agreement 4) than with fillers (3) or the spinner (2).
- **What did not hold.** Gestures against no feedback, likeability and perceived intelligence showed no significant difference after correction.
- **The authors' rule.** For delays under 3 to 4 seconds avoid floating interface elements, start a thinking behaviour as soon as the person stops speaking, and leave out fillers that cannot fit the conversation.

## What to do with it

- Give every character a thinking state in its animation graph: a glance away, a shift of weight, a hand to the chin. Start it from the end-of-speech event, not from the model call.
- Let that state loop and blend out cleanly, because the length of the wait varies.
- Keep spinners for menus and tools. Inside the world, show work through the character.
- Use spoken fillers only when they can match the topic and mood.
- Past about four seconds, do not rely on gestures alone. This study did not cover longer waits.

## Terms

- **Embodied wait state** — a character behaviour that fills processing time in place of a loading sign.
- **Diegetic** — belonging to the world of the story, unlike an overlay on the screen.

## Caveats

- Small and homogeneous: 18 participants with a mean age of 21.3, 61.1% of them almost new to virtual reality.
- One character in one friendly conversation in a headset. Nothing here covers flat screens, groups or play under pressure.
- Fillers were random and their use was not logged, so this is a weak test of well-chosen fillers.
- A preprint. Its claim to contradict the "show system status" rule applies to social scenes, not to interfaces in general.
