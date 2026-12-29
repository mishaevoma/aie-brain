---
type: concept
title: "Talking in a group"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Talking in a group

**Definition:** Deciding who speaks, when, to whom and how much when several people and agents share one text or voice space. Research calls it multi-party conversation.

## Why it matters

A good one-to-one agent fails here in two ways. It does not know whose turn it is: twelve voice agents were at chance in a game with three people. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md) And it talks too much: when somebody was mentioned but not addressed, five of six open models kept quiet, as they should, in only 5% to 25% of cases. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md)

## What to do

**Keep the speakers apart**

- Put a name on every line and keep one audio track per person. Gemini 3.1 Pro judged its turn correctly in 49.22% of cases from an unlabelled transcript and in 98.44% from a labelled one. The test was partly built to show this. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md)

**Decide whether before what**

- Let rules take the clear cases (named, answered, a question left open), and a small trained gate the rest. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md)
- Let a player who uses a character's name go to the head of the queue, and only store what characters say to each other. One online world runs its own characters this way. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md)
- Build a speak-or-wait gate: make silence one of its answers and call the writer only when it opens. A tuned 4B gate matched the labels in 83.40% of cases and GPT-4o in 58.02%, for about a third of the input tokens. [GroupGPT, Mar 2026](../sources/2026-03-01-shen-groupgpt.md)
- Rank the reasons to speak: a person's input first, then replies to others, then ideas of its own. [Bounded autonomy, Apr 2026](../sources/2026-04-06-kotoko-bounded-autonomy.md)
- Give every event its own setting for speech and for action, from "require" to "do not", and keep it in configuration. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)

**Bound the amount in code**

- Aim at an equal share. With n active participants, encourage the agent below 1/n of the messages and hold it back above. [Time to talk, Jun 2025](../sources/2025-06-05-eckhaus-time-to-talk.md)
- Use reply-chain decay: let the chance of a reply fall as a chain between agents grows. In one deployed game it starts at 1.0 and drops by 0.2 per step. Without this, chains among five characters always ran into the limit of 10. [Bounded autonomy, Apr 2026](../sources/2026-04-06-kotoko-bounded-autonomy.md) On a chat server two agents told to answer each other went on for at least nine days. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)
- Keep lines short. In a chat game, agents wrote 6.57 to 10.67 words a message where people wrote 3.97. [Time to talk, Jun 2025](../sources/2025-06-05-eckhaus-time-to-talk.md)

**Speak unasked only when it is urgent**

- Default to being available. A helper that commented on every move was minimised or abandoned by at least five of ten players, and one remark was about a piece that was already gone. Use cooldowns, and check the world just before speaking. [Unasked help, Sep 2026](../sources/2026-09-12-li-pearl-unasked-help.md)

**Comment on events without falling behind**

- Write the next line while the current one is spoken. For commentary on a fighting game this cut the average silence from 9.5 seconds to under half a second. Skilled people left 1.7. [Parallel commentary, Jun 2026](../sources/2026-06-11-kawamatsu-parallel-commentary.md)
- When something more important happens, stop at the next phrase boundary, add an interjection and move on. That took 0.33 seconds, and judges preferred it to finishing the sentence. [Mid-sentence switches, Oct 2026](../sources/2026-10-17-kawamatsu-mid-utterance-transition.md)
- For a broadcast, hold the picture back until the first line is ready. A character standing beside the player cannot use this trick. [Parallel commentary, Jun 2026](../sources/2026-06-11-kawamatsu-parallel-commentary.md)

## Where sources disagree

- **Too talkative or too shy?** One study finds that prompted models speak too often. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md) Another, from the same month, finds that large models hold back, but its labels favour speaking up on purpose. [GroupGPT, Mar 2026](../sources/2026-03-01-shen-groupgpt.md) Whoever labels the examples sets the temperament.
- **Can this be solved?** In a game with rules a labelled transcript brought Gemini 3.1 Pro to 98.44%. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md) In natural conversation it reached 64.45%, and people themselves 60% to 66%. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md) This brain's reading: whose turn it is can be computed, social timing is partly taste, so make a wrong interruption cheap.
- **Is unasked talk welcome?** Unwelcome from a tutor in a puzzle. [Unasked help, Sep 2026](../sources/2026-09-12-li-pearl-unasked-help.md) A teammate in a shooter speaks unasked by design. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) Urgency seems to make the difference.

No source found measures several agents and several people who talk by voice in one running world.

## Related

[Characters that talk to strangers](public-character-safety.md) · [Voice agents](voice-agents.md) · [Agents in real time](real-time-agents.md) · [Multi-agent systems](multi-agent-systems.md) · [Directors and game masters](ai-directors.md) · [Evaluating bots, and bots as testers](bot-evaluation.md)
