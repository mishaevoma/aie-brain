---
type: source
title: "TempGlitch: Evaluating Vision-Language Models for Temporal Glitch Detection in Gameplay Videos"
author: "Yakun Yu, Ashley Wiens, Adrián Barahona-Ríos, Benedict Wilkins, Saman Zadtootaghaj, Nabajeet Barman, Cor-Paul Bezemer"
publisher: "University of Alberta, Sony Interactive Entertainment; arXiv"
url: https://arxiv.org/abs/2605.21443
published: 2026-05-20
ingested: 2026-12-29
kind: paper
read: full
concepts: [bot-evaluation]
---

# TempGlitch: Evaluating Vision-Language Models for Temporal Glitch Detection in Gameplay Videos

**In one line:** When a game bug shows only in how things change over time, twelve vision-language models do no better than a coin toss at spotting it.

## What it says

- **Two kinds of visual bug.** A spatial glitch shows in one frame: clipping, a missing object, a broken texture. A temporal glitch shows only across frames: flicker, teleporting, frozen animation, running on the spot, a shot leaving in the wrong direction.
- **Benchmark.** 750 clips with a planted temporal glitch and 750 matched clean clips, 150 of each per type, 5 to 32 seconds long, made in two Godot demo games. The clean clips are chosen to look similar, for example a character running into a visible wall.
- **Result.** The best accuracy was 54.1%, by GPT 5.4 Mini at five frames per second. Most models scored between 49% and 53%, where guessing gives 50%.
- **They fail in opposite ways.** Gemini 3 Flash caught 87.2% of glitches but also flagged 650 of the 750 clean clips. GPT 5.5 raised few false alarms and caught 3.9% to 4.3%. Claude Opus 4.7 scored 51.0% at one frame per second and 50.2% at five.
- **The usual fixes did not help reliably:** more frames per second, feeding raw video (Gemini only), or a larger model.
- **Pilot on real game footage.** GPT-5 found 72% to 80% of 50 spatial glitches and 48% to 68% of 50 temporal ones, while passing 80% to 89% of clean clips.
- **The authors' advice** is to use separate detectors for the two kinds.

## What to do with it

- Catch temporal bugs from engine state, not from pictures. Position, speed, animation time and visibility are already in memory; a rule on them is cheap and exact.
- Limit a vision model to what one frame can show, and pass its reports to a person.
- Test any visual detector on clean clips that look odd but are correct, and report its false-alarm rate next to its hit rate.
- Do not judge a detector by F1 alone. Here the highest F1 at one frame per second, 66.1%, belonged to a model that called nearly everything a glitch.

## Terms

- **spatial glitch** — a visual fault recognisable in a single frame.
- **temporal glitch** — a visual fault recognisable only from the order of frames.

## Caveats

- Synthetic faults in two small demo games. Commercial footage may be easier or harder.
- One short prompt was used. Fine-tuned models, tracking tools and prompts that name the glitch types were not tested.
- Clips were capped at 50 frames, so long clips were not sampled fully at five frames per second.
- The first two pieces of advice above are this note's inference; the paper itself recommends fine-tuning or adding temporal reasoning components.
- Dated by arXiv version 1. Preprint. Models are the versions available in spring 2026.
