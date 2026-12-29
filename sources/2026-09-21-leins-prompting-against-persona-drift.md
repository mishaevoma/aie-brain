---
type: source
title: "Prompting Against Persona Drift: Comparing Intervention Timing and Content in LLM-Simulated Conversations"
author: "Nicolas Leins, Jennifer Haase, Varvara Geronimus, Jana Gonnermann-Müller, Sebastian Pokutta"
publisher: "Zuse Institute Berlin, TU Berlin, Weizenbaum Institute, HU Berlin; arXiv"
url: https://arxiv.org/abs/2609.24532
published: 2026-09-21
ingested: 2026-12-29
kind: paper
read: full
concepts: [persistent-characters]
---

# Prompting Against Persona Drift: Comparing Intervention Timing and Content in LLM-Simulated Conversations

**In one line:** Repeating the whole persona every few turns slows its fading by about a third, telling the model which behaviour has faded works much better, and nothing that was tested stops it.

## What it says

- **Test (simulation).** 1,200 conversations of 28 messages, half of them by the persona. GPT-5.5, Claude Sonnet 5, DeepSeek V4 Flash and Qwen 3.6 35B play a student with ADHD who tells a friend about school. At each checkpoint four models rate the last four messages on 18 observable behaviours, for a score from 0 to 54.
- **Untreated,** the average score falls from 27.5 to 7.6. Mild versions of the persona were left out because they hardly drift.
- **Whole persona repeated** after messages 8, 16 and 24: the later decline is 35% slower, ending at 13.2.
- **Two-sentence reminder** to stay in character on the same schedule: 22% slower.
- **Repeating only when drift is measured:** 38% slower with the whole persona and 27% with the reminder. That is no reliable gain over the fixed schedule, and it needed more repeats (median 4 and 5 against 3).
- **Specific correction.** A separate model compares wanted and current behaviour item by item and writes 2 to 4 sentences for the next reply: 87% slower, ending at 18.9.
- **The effect is short.** Each prompt is shown for one reply only. Between prompts scores fell by about 5 points per checkpoint; with a prompt they stayed about level.
- **Reminder or whole persona?** The whole persona did better overall. For the milder persona the reminder made no significant difference.

## What to do with it

- Put the whole persona back on a fixed schedule as the cheap default. Add it as a late message, so that the start of the prompt stays unchanged and cached.
- Do not build a drift detector only to decide when to remind.
- If you do measure drift, turn the result into an instruction about the one trait that has faded.
- Renew the persona shortly before a scene that matters, because the effect lasts about one reply.
- Check that the persona was right at the start. These methods hold whatever the first replies showed.

## Terms

- **Persona drift** — gradual loss of the assigned behaviour over a conversation.
- **Reinjection** — inserting the full persona text again.

## Caveats

- Preprint. The specific correction and the final score use the same 18 items, so part of the gain may be teaching to the test. The authors call this result exploratory.
- No human raters, and the four models act both as personas and as judges. The cost of monitoring was not measured.
- One scene, one kind of persona, 28 messages. A clinical trait is not a game character's voice.
- [Persistent Personas](https://arxiv.org/abs/2512.12775) (December 2025) found the same fading over more than 100 rounds.
- Main text read, appendices not.
