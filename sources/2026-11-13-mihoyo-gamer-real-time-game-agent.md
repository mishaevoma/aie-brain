---
type: source
title: "Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent"
author: "Run Luo, Kuan Zhang, Qi Deng, Yukun Chen, Zhihao Yang, et al."
publisher: "miHoYo, arXiv"
url: https://arxiv.org/abs/2611.18397
published: 2026-11-13
ingested: 2026-12-29
kind: paper
read: full
concepts: [learned-game-agents, real-time-agents]
---

# Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent

**In one line:** when the game does not wait, strong general models lose most of their score, and a small model trained on play and served fast does better.

## What it says

- **What it is (demo).** A game studio trained 8B and 35B open-weight vision models to play from the screen with keyboard and mouse. The agent sees five frames a second. Each answer covers the next 200 ms as six key blocks of about 33 ms.
- **Paused against live.** The authors ran four public benchmarks twice, once freezing the game while the model thinks and once in real time. Averages in real time, with the change from paused:
  - GPT-5.6-Sol 17.6 (down 34.5) and Claude-Opus-5.0 17.3 (down 26.4)
  - Gamer 8B 29.5 (down 4.4) and Gamer 35B 31.5 (up 3.4)
  - Qwen3.5-9B, a general model of similar size, 9.6 (down 0.5)
- **Latency work.** Serving the 35B model on four H200 GPUs with custom kernels cut a request from about 1.31 s to 65 ms. In multi-turn play the 8B model took 107 ms on one H200 and 261 ms on one A800.
- **Training.** About 2,400 hours of play for pre-training, 1,000 curated hours with written instructions, reasoning and memory notes, then online reinforcement learning. That last stage used 32 live game clients served by 64 H200 GPUs, with success checked by rules inside the engine.
- **Long tasks.** On two held-out side quests in the studio's own Honkai: Star Rail, the final agent passed 80.0% and 83.6% of milestones. The best general models reached 23.3% and 45.5%.
- **Slow rollouts spoil learning.** Training with the game played at 0.6 frames per second learned worse, and several runs collapsed.
- **More data has limits.** The scaling study behind it found gains in related games and almost none in distant ones.

## What to do with it

- Evaluate agents for a live world with the clock running, and report latency beside the score.
- Treat a published score as an upper bound unless the game kept moving.
- Return a short batch of timed actions per model call, so that control continues while the next call runs.
- Put success checks in the engine and reuse them for training, evaluation and regression tests.
- Estimate GPUs per concurrent agent early.

## Terms

- **time-paused evaluation** — the game freezes while the model computes.
- **real-time evaluation** — the game continues, so late actions meet a changed world.
- **milestone** — a verified step inside a long quest.

## Caveats

- By the studio about its own model and game, with no release to players claimed.
- The parts read do not say how the general models were served, so their live scores include an unknown delay.
- Success on puzzles in the second quest was 11.1%, and minigames averaged 49.7%.
- The Star Rail data and checkpoints are not released.
- Version 3 (18 November 2026) was read: main text and appendices C.3, C.4, F.2 and F.3. Other appendices were not. The date is version 1.
