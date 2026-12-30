---
type: source
title: "PUBG Ally: A Conversational Embodied Agent as an AI Teammate"
author: "PUBG Ally Team"
publisher: KRAFTON AI (arXiv)
url: https://arxiv.org/abs/2609.29837
published: 2026-09-24
ingested: 2026-12-29
kind: paper
read: full
concepts: [agents-and-workflows, ai-directors, believable-bots, embodied-control, group-conversation, persistent-characters, real-time-agents, voice-agents, world-perception]
---

# PUBG Ally: A Conversational Embodied Agent as an AI Teammate

**In one line:** The fullest public account of a language-model teammate that real players tried: a 2B model on the player's graphics card sets intent when events wake it, a behaviour tree moves and fights on every tick, and players rated the talk above the play.

## What it says

- **Live, narrowly.** A two-week live beta on PC (June 2026, according to NVIDIA): one person plus one voice teammate, 64-player matches, one map, push-to-talk, in Korean, English and Chinese.
- **Two layers.** The tree is evaluated every tick and keeps acting while a model call is in flight. The model steers it in two ways: a one-off action placed in a named slot, which removes itself when it succeeds, fails or is preempted, and lasting mode variables that open or close whole branches. The tree is one typed data file, so a change needs no client rebuild.
- **Bounded tools.** 16, of which 7 only observe. The model must ask whether an action is available before it acts. Results come back later as events, so nothing blocks.
- **Events, not a clock.** Events queue during inference and arrive in a batch; low-priority ones are dropped under load. Each event type has separate settings for speech and for action: require, recommend, optional, do not.
- **Context** stays near 5,000 tokens. Observations are thrown away after each loop, because they go stale. Some events and a short plan carry over. On average 90.7% of the prefix is reused from cache.
- **Speed on an RTX 4060-class PC.** Speech recognition 0.12 s, model 0.80 s, voice 0.70 s: about 1.6 s per exchange, against 3.4 s with a cloud model. These are medians from recorded play. Each further model call adds 0.78 s locally and 2.45 s in the cloud.
- **Cost of one replayed match** through hosted APIs: $5.14 to $7.10 with Claude Opus 4.8, $0.02 to $0.06 with Gemma 4 31B.
- **Training.** 1,046 paid players and 38,956 sessions. A 31B teacher played first, then corrected the student's own play. The raw 2B model understood intent (0.875 on a scale of 0 to 1, judged by two language models) but could not follow through (0.431). After training it followed through at 0.902, against 0.910 for the teacher.
- **Speed decided the first comparison.** Players preferred the first local build to a slow cloud model by 69.5% to 18.8%. At similar latency the cloud model won, 52.4% to 31.1%.
- **Reception.** Net recommendation +25.1 points, yet combat skill scored 2.58 of 5, speed of response 2.93 and obeying commands 2.99. Half called it a tool, 31.5% some kind of companion, 18.5% a teammate. Some praised it for warning them, unasked, that the safe zone was closing. Complaints named weak fighting, routine healing or movement, talk that covered footsteps late in a match, and requests that it acknowledged and did not carry out.
- **Safety.** A word filter sits in front of the voice. Real in-game examples raised harmless behaviour on game-like Korean dialogue from 70.5% to 84.1%, where synthetic ones had added under two points. Once an earlier turn had crossed a line, the model recovered 63.6% of the time.

## What to do with it

- Build the deterministic layer so that it can play alone, then let the model steer it. A late answer should cost quality, never control.
- Give the model one-off actions and standing modes, with survival reflexes above both.
- Drop observations. Keep plans and promises, and test that deeds match words.
- Compare models at equal latency, or you measure speed and call it quality.
- Put the thresholds for speaking and acting in configuration, per event.

## Terms

- **Co-playable character (CPC)** — KRAFTON's name for an agent that plays beside a person as a teammate.
- **Reactivity prior** — a per-event setting for how strongly it should trigger speech or action.

## Caveats

- The developer describes its own product. Survey players chose both the mode and the survey.
- No new speech is heard while tools run, and nothing here covers a room of speakers.
- The text puts spoken commands below the survival reflex; the priority figure puts them on top.
