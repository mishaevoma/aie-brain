---
type: concept
title: "Agents in real time"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Agents in real time

**Definition:** An agent in real time acts in a world that keeps moving while the model thinks, so every answer is about a past state. The design work is to decide which decisions run at which speed, and what the agent does while a slower one is pending.

## Why it matters

Scores from tests that wait for the model do not carry over. In one benchmark Claude Opus 5 solved 70.0% of tasks with the clock paused and 14.0% with it running. [Realtime-Bench, Oct 2026](../sources/2026-10-15-tang-realtime-bench.md) In a 3D shooter Gemini 3.1 Pro fell from 0.87 to 0.34 once the world stepped every 40 ms, about what a scripted bot scored. [ROAR, Oct 2026](../sources/2026-10-16-wang-roar.md)

People set the other limit. An answer within 0.1 second feels like one's own action, 1 second keeps a train of thought going, and 10 seconds still holds attention. [Response times, Jan 1993](../sources/1993-01-01-nielsen-response-time-limits.md)

## Five speeds

The split below is this brain's reading. The figures come from the cited systems.

| Speed | What runs there | Example |
|---|---|---|
| Every tick | Movement, aim, avoidance, stop and safety rules: code, or a very small trained policy | A shipped teammate's behaviour tree runs every tick and keeps acting while a model call is open. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) |
| Under half a second | Choosing one of a few prepared options | Hosted decision models need 56 to 275 ms. [Decision Index, Nov 2026](../sources/2026-11-08-artificial-analysis-decision-index-v2.md) |
| One to three seconds | A spoken line, a new goal | About 1.6 s per exchange on the player's own PC, 3.4 s with a cloud model. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) |
| Tens of seconds | A plan or a script, written in the background | A median 31.5 s per strategic plan. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md) |
| Before the session | Behaviour trees, scripts, lines, levels | A model writes and revises the tree between matches. [PORTAL, Mar 2025](../sources/2025-03-17-tencent-portal-behavior-trees.md) |

## What to do

**Choose the speed**

- Find the interval at which the world can use a decision, and take the best model that fits inside it. In a fighting game a 3B model at 195 ms beat a slower 7B model and a faster 1.5B one. [Win fast, May 2025](../sources/2025-05-26-kang-win-fast-or-lose-slow.md)
- Give frequent small choices to a *decision model*, which returns an option with a probability. Act above a threshold and define what happens below it. [Decision Index, Nov 2026](../sources/2026-11-08-artificial-analysis-decision-index-v2.md) · [System One Models, Dec 2026](../sources/2026-12-23-typesafe-system-one-models.md) A model you host can do the same if you read its scores for the option labels and let it write nothing. [SGLang, Sep 2026](../sources/2026-09-25-lmsys-sglang-decision-models.md)
- Do not rest one move on many such answers. A model with 97% of single answers right got 63% of documents with 15 questions fully right. [Decision Index, Nov 2026](../sources/2026-11-08-artificial-analysis-decision-index-v2.md)
- Keep text written by strangers off that fast path, or reduce it to a label first. False sentences planted in the input fooled such models on 81.2% of tasks. [Too fast to doubt, Nov 2026](../sources/2026-11-20-li-too-fast-to-doubt.md)
- Let the strong model coach the fast one between sessions. GPT-6.1-sol studied the mistakes of the decision model Jev in six small games, tried corrections on saved states and wrote short rules. For $24.39 the live score rose from 13.51 to 24.19. Playing live itself, the strong model scored 1.51. [The world won't wait, Oct 2026](../sources/2026-10-14-pan-world-wont-wait.md)
- Do slow work while people are busy anyway. A story game plans the next turn while the player reads, and only 0.5% of turns had to wait. [Fast and slow timelines, Oct 2026](../sources/2026-10-16-hidden-door-fast-slow-harness.md)

**Make each call shorter**

- Name the wait that users feel: the first word for speech, the first usable action for a body. Then remove round trips, and only then change the model. [Latency optimization, Oct 2026](../sources/2026-10-16-anthropic-latency-optimization.md)
- Keep the agent's process and session alive between calls. On one hosted agent platform a cold start still took 10.2 seconds after tuning, and a reply in a warm session 1.7. [14 seconds to 2, Feb 2026](../sources/2026-02-07-computer-agents-latency-14s-to-2s.md) In one online world all characters that use a coding agent share one lasting process, with a thread for each. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md)
- Let one reply carry several actions. Run the first as soon as it is complete and keep the rest in the client. [Inline editing, Nov 2026](../sources/2026-11-24-microsoft-unified-inline-editing-model.md)
- Put what changes (position, clock, latest event) at the end of the prompt, so that everything before it can be served from the cache. [Prompt caching, Dec 2026](../sources/2026-12-29-anthropic-prompt-caching.md) On Claude models that saved money before it saved time: at 17,000 tokens cost per task fell by 85% and the waits stayed the same. [Latency optimization, Oct 2026](../sources/2026-10-16-anthropic-latency-optimization.md)
- Compare models by seconds per finished task. Haiku 5.5 wrote 581 tokens a second against 153 for Opus 5.5, but used 2,492 tokens per task against 856. [Latency optimization, Oct 2026](../sources/2026-10-16-anthropic-latency-optimization.md)
- For a model in the player's browser, keep the prompt very short. On laptops and phones reading the prompt is the slow part. [Llamas on the web, May 2026](../sources/2026-05-20-levine-llamas-on-the-web.md)

**Plan for the late answer**

- Give every decision a deadline and a harmless default action, because the default will run often. [AgileThinker, Nov 2025](../sources/2025-11-07-wen-agilethinker.md)
- Queue calls by urgency, and write the prompt only when a call may start. In that online world a player who names, hits or trades with a character goes first, and a routine request is dropped after 60 seconds. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md)
- When an answer arrives, check it against the world as it is now. Drop it if it is too old or was made under an earlier plan. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md)
- Give each object one owner while a model decides about it. In one shipped game physics ran faster than inference, so things settled before the model had ruled on them, and the studio replaced engine physics with a slower model of its own. [Retail Mage, Mar 2025](../sources/2025-03-13-jamtea-retail-mage.md)
- If a call is still open after your own 95th percentile, send it again by another route and keep the first answer. Do this only for calls without side effects. [Tail at scale, Feb 2013](../sources/2013-02-01-dean-tail-at-scale.md)
- Choose reasoning effort by the time that is left. With the clock running, more effort took GPT-5.6 Sol from 16.0% to 8.0%. [Realtime-Bench, Oct 2026](../sources/2026-10-15-tang-realtime-bench.md)

**Measure it live**

- Test with the world at its real rate, next to a scripted bot, and log how old the observation behind each action was. [ROAR, Oct 2026](../sources/2026-10-16-wang-roar.md)

## Where sources disagree

**Does a faster model close the gap?**

- **Mostly.** With delay added to one local model, its score fell from 0.33 to 0.12. [ROAR, Oct 2026](../sources/2026-10-16-wang-roar.md) A studio's 8B model, trained on play and served in about a tenth of a second, lost 4.4 points when the clock ran, where GPT-5.6-Sol lost 34.5. [Gamer, Nov 2026](../sources/2026-11-13-mihoyo-gamer-real-time-game-agent.md)
- **Not by itself.** Faster serving helped only the two strongest models, on one task, and six of 12 tasks stayed unsolved with the world paused. [LiveWorldBench, Dec 2026](../sources/2026-12-05-wang-liveworldbench.md) A decision model that answers in under a second passed all three attempts on 8% of tasks. [Realtime-Bench, Oct 2026](../sources/2026-10-15-tang-realtime-bench.md)

This brain's reading, which is a synthesis: run the same test paused and live. A large gap asks for a smaller job or a faster model. A small gap asks for better state, better options or a better model.

## Related

[Embodied control](embodied-control.md) · [Showing a world to a model](world-perception.md) · [Harness](harness.md) · [Context engineering](context-engineering.md) · [Worlds open to agents](worlds-open-to-agents.md) · [Evals](evals.md) · [Evaluating bots, and bots as testers](bot-evaluation.md) · [Voice agents](voice-agents.md)
