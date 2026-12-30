---
type: source
title: "GPTNT: Benchmarking Real-Time Collaboration Between Multimodal Agents on Keep Talking And Nobody Explodes"
author: "Amit Parekh, Sabrina McCallum, Kareem Al-Hasan, Malvina Nikandrou, Alessandro Suglia, Ioannis Konstas"
publisher: "Heriot-Watt University and University of Edinburgh; arXiv"
url: https://arxiv.org/abs/2606.28514
published: 2026-06-26
ingested: 2026-12-29
kind: paper
read: partial
concepts: [tool-design, world-perception]
---

# GPTNT: Benchmarking Real-Time Collaboration Between Multimodal Agents on Keep Talking And Nobody Explodes

**In one line:** Two agents who must talk a bomb puzzle through against the clock never finished one, and part of the reason is that models point at labels far better than at positions.

## What it says

- **Test (research).** A commercial game for two. One player sees the bomb, the other holds the manual, and only messages connect them. Five models: Claude Sonnet 4.6, Gemini 3 Flash, GPT-5.2, InternVL 3.5 (38B) and Qwen3.5 (27B). Extended thinking was off, because it used about a minute per turn.
- **Live result.** No model finished any of ten missions. Nine of ten human pairs finished at least one.
- **The clock is not the only cause.** With the clock stopped while models answer, Sonnet and GPT finished one mission each. With a single puzzle and no time pressure, the best model solved 39.1%.
- **Pointing.** Told what to click in a picture of the bomb, the three hosted models chose the right letter label in 80.4% to 83.9% of cases, and Qwen3.5 (27B) in 76.8%. Asked for pixel coordinates, GPT-5.2 hit 4.5%, Claude Sonnet 4.6 44.6% and Gemini 3 Flash 68.8%.
- **Seeing.** Reading text on the bomb worked in 88.9% of cases, colours in 77.7%, counting in 46.0%.
- **Unclear requests.** When a question about a picture fitted several objects, the five models noticed in only 7.3% of cases on average. With the manual in words they noticed in 46.6%.
- **Mistakes repeat.** After one strike the most common next event was another strike.
- **State over time.** They failed most often where a sequence, a count or a map has to be built up over several turns.

## What to do with it

- Put labels on what an agent may touch and let it answer with a label.
- Let code count, and keep running sequences and maps outside the model.
- Have the interface refuse an order that fits several things and ask which one is meant.
- After a failed step, force a change of plan. A model tends to go on as before.

## Terms

- **set of marks** — labels drawn over an image, so that a model can name a target instead of locating it.

## Caveats

- Ten missions, one attempt each, a deliberately small harness, thinking off. Results describe these models and this set-up.
- The comparison of labels and coordinates is called preliminary and sits in an appendix.
- Pictures of a bomb at close range, not a wide 3D world.
- Read in version 2 (4 September 2026): most of the main text and the appendix on labels. The rest of about 100 pages was not read. Dated by arXiv version 1.
