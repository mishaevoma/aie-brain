---
type: source
title: "SyncPlan: Long-Horizon LLM Coordination with Explicit Synchronization and Adaptive Correction"
author: "Shen You, Xiaoming Zhu, Weining Weng, Hefei Mei, Weixuan Wang, Zhongshen Li, Zeji Li, Ye-Wen Wang, Zijun Liao, Juchao Zhuo, Yang Wei, Fuhao Qiu, Siqin Li, Zhenjie Lian, Danei Gong, Junkai Ji, Xiangtao Li, Qiuzhen Lin, Liang Wang, Ka-Chun Wong"
publisher: "City University of Hong Kong, Tencent, Shenzhen University and Jilin University; arXiv"
url: https://arxiv.org/abs/2608.01652
published: 2026-08-03
ingested: 2026-12-29
kind: paper
read: full
concepts: [embodied-control]
---

# SyncPlan: Long-Horizon LLM Coordination with Explicit Synchronization and Adaptive Correction

**In one line:** Write one long plan, let code run it, and call the language model again only when a small detector or a deadlock check says the rest of the plan no longer holds.

## What it says

- **Set-up [demo].** A tuned Qwen2.5-7B-Instruct writes action chains, including explicit waits, for all agents in one call. Tests: Overcooked (two cooks) and Honor of Kings (up to five heroes hunting one enemy, among bots).
- **When a plan is invalid.** A change breaks an assumption behind at least one step not yet carried out. Agents waiting for each other in a circle also force a new plan.
- **How the check works.** Every frame a small network reads the entities the remaining steps depend on, their state, and its change over three frames. Hand-written rules pick the entities: whatever is near the hero or target in Honor of Kings, the object an action names in Overcooked. Above probability 0.7 the planner is called.
- **What it costs.** 745,473 parameters; recall 0.9902, precision 0.7266, so about one alarm in four is false. Each game needs labelled examples: injected accidents in Overcooked, hand-reviewed edits of recorded frames in Honor of Kings.
- **Overcooked with accidents, one map.** Success was 94.1% with the detector, 82.3% without it and 23.5% at both timer settings. Runs took 6.58, 11.15, and 41.50 or 17.41 seconds.
- **Timers hurt calm runs too:** 17.6% and 29.4%, against 96.0%. The authors blame disruption of half-finished chains. An untuned planner (model not named) suffered less: 64.7% and 76.5% with accidents, against 88.2% with the detector.
- **Honor of Kings.** Detector 86.3%, without it 71.4%, timers 73.0% and 77.1%. The real-time ratio was 0.83, 0.72, and 2.18 or 1.19; above 1 appears to mean slower than the game.
- **What breaks.** A wait that never comes true but forms no circle escapes the deadlock check. Planners below 1B parameters too often wrote plans that did not parse.

## What to do with it

- Store with each remaining step what it depends on, and recheck that.
- Try plain rules first (target gone, item dropped, ally hurt) before training a detector.
- Give every wait a time limit.
- Compare with never replanning and with a timer, in calm runs too.

## Terms

- **Plan Staleness Detector** — the network that scores whether the remaining plan still holds.

## Caveats

- The number of runs is not stated. With accidents, the tuned planner's percentages and margins fit 17 per condition (our arithmetic): 16 successes against 4 with a timer is a clear gap, 16 against 14 without the detector is not.
- In Overcooked the detector was trained and tested on the same three kinds of accident.
- Not reported: the detector's own latency, and what agents do while a new plan is written. The timer labels (4FPS, 8FPS) are unexplained; runtimes suggest intervals in frames.
- Main text and appendices read, references skipped, chart values not readable. Dated by arXiv version 1.
