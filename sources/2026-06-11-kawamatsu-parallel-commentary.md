---
type: source
title: "Low-Latency Real-Time Audio Game Commentary System via LLM-Based Parallel Text Generation"
author: Ryota Kawamatsu, Anum Afzal, Yuki Saito, Shinnosuke Takamichi, Graham Neubig, Katsuhito Sudoh, Hiroya Takamura, Tatsuya Ishigaki
publisher: "arXiv 2606.13322 (IJCAI 2026 demonstration)"
url: https://arxiv.org/abs/2606.13322
published: 2026-06-11
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation]
---

# Low-latency game commentary by parallel text generation

**In one line:** A narrator that keeps writing the next lines while it speaks the current one closes the gap between two lines from 9.6 seconds to 0.3.

## What it says

- **The problem is waiting, not speed.** The usual pipeline looks at the picture, writes, speaks, and only then looks again. The waits add up to long silences.
- **The fix.** Every new stretch of 32 video frames goes to the model at once, also during speech. The candidate lines go into a buffer. When the voice stops, one line is taken from the buffer and spoken.
- **Which line to take hardly matters.** The latest, the oldest and a random candidate scored about the same. The gain comes from working in parallel.
- **Hide the rest of the delay.** For a broadcast the picture itself is held back until the first line is ready, so words and picture match.
- **Result.** Eight videos of a fast fighting game, text by GPT-4.1 mini. Average silence was 9.5 s for the sequential pipeline, 6.8 s when writing resumed right after the previous text, and 0.3–0.4 s for the parallel versions. Skilled human commentators left 1.7 s.
- **Listeners noticed.** In a study with 120 players, rhythm scored 3.44–3.68 out of 5 against at most 1.96 for the sequential version, and overall quality 3.07–3.33 against at most 1.94.
- **Length sets the pace.** A limit of 40 new tokens came closest to human speaking time.

## What to do with it

- For any character that comments on events, prepare the next line during the current one and drop it if it has gone stale.
- For a broadcast or a replay, delay the picture. For a character standing next to the player this trick is not available.
- Do not aim for zero silence: people pause longer than this system does.

## Terms

- **Parallel generation with a buffer** — writing several candidate lines ahead of time and choosing at the moment of speech.

## Caveats

- Research demonstration on recorded videos of one game, in Japanese.
- Each stretch of video costs a model call, and most lines are thrown away. The paper gives no cost.
- The buffer can hold lines about events that are over. The authors' [later study](2026-10-17-kawamatsu-mid-utterance-transition.md) deals with breaking off a line for something more important.
