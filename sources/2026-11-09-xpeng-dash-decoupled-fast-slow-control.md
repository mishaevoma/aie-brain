---
type: source
title: "Decoupled Asynchronous System for Humanoids (DASH): Latency-Agnostic Scaling of Vision-Language-Action Models for Humanoid Manipulation"
author: "Bingzhang Wang, Nathan Zhao, Jialeng Ni, Jiayin Zheng, Yin Zhang, Kehua Chen, Jian Yao"
publisher: "XPENG Robotics and University of Washington; arXiv"
url: https://arxiv.org/abs/2611.11854
published: 2026-11-09
ingested: 2026-12-29
kind: paper
read: full
concepts: [embodied-control]
---

# Decoupled Asynchronous System for Humanoids (DASH): Latency-Agnostic Scaling of Vision-Language-Action Models for Humanoid Manipulation

**In one line:** Splitting a robot policy into a slow model and a fast controller keeps the control rate constant, but success improves only when the controller sees fresh images itself and was trained on late input from the slow side.

## What it says

- **Three processes, nobody waits.** The robot's environment process, a vision-language model and an action controller run separately. Each reads the newest message on a shared bus and drops older ones.
- **What passes between the layers.** Not text and not a goal: hidden states from four depths of the vision-language model. The controller reuses the latest ones until new ones arrive.
- **The controller has its own eyes.** It reads the current camera image through a separate ResNet-152 encoder and outputs a short sequence of future actions.
- **Rates.** On an RTX 4090 the backbone takes 53 to 193 ms, from 0.8B to 8B parameters. Run in sequence, control drops from 9.7 to 4.1 Hz. Decoupled, it stays at 20 Hz with a 50 ms action path for every size.
- **Asynchrony alone gained nothing.** On 50 simulated tasks (250 episodes) the split system trained on aligned data scored 61.8 to 65.5%, no better than the sequential one (62.7 to 66.4%). Training on randomly delayed backbone input raised it to 65.5 to 69.5%.
- **Bigger was not best.** The 4B backbone scored highest, 69.5%; the 8B one reached 65.9%.
- **Fresh vision mattered most.** At 4B, a frozen backbone without the controller's own encoder scored 55.0%; with it, 69.5%.
- **On a real humanoid** the system completed 23 of 24 pick-and-place trials, against 16 of 24 for the sequential version. The authors trace the gap to how successive action sequences are aligned in time.
- **Evidence level: demo** from a robot maker.

## What to do with it

- Connect the layers with a latest-value slot, not a queue, so that a new goal replaces the old one.
- Give the fast layer direct access to current state, never only the slow layer's view of it.
- Train or test the fast layer on deliberately late plans, over the whole range of delays you measure in production.
- Align each new plan to the time it arrives and skip the part that is already past.
- Make the simulator charge for inference time. One that pauses while the model thinks hides the problem.

## Terms

- **action chunk** — a short sequence of future actions predicted in one pass.
- **desynchronized training** — training pairs in which the slow model's input is older than the fast controller's.
- **context staleness** — the age of the slow model's output when the controller uses it.

## Caveats

- Tasks are close to static, so the case where reaction matters most is untested, as the authors say.
- The real-robot comparison changes both the runtime and the alignment method, with 24 trials each.
- In simulation the gains over the sequential version are 1.0 to 5.9 points on 250 episodes, with no uncertainty reported.
- For games this is an analogy. The transferable parts are the messaging, the fresh input and the delayed training, not the hidden-state interface.
- Version 2 (12 November 2026) read. Dated by arXiv version 1.
