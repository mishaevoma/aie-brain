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

A good one-to-one agent fails here in two ways. It does not know whose turn it is: twelve voice agents were at chance in a scripted game with three simulated speakers who never name the agent. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md) And it talks too much: when the agent itself was mentioned but not addressed, five of six small open models kept quiet, as they should, in only 5% to 25% of cases. People who judged a sample managed 24% to 30%. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md)

## What to do

**Keep the speakers apart**

- Put a name on every line and keep one audio track per person. Gemini 3.1 Pro judged its turn correctly in 49.22% of cases from an unlabelled transcript and in 98.44% from a labelled one. The test was partly built to show this. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md)

**Decide whether before what**

- Let rules take the clear cases (named, answered, a question left open), and a small trained gate the rest. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md)
- Let a player who uses a character's name go to the head of the queue, and only store what characters say to each other, except in staged meetings. The online world OpenMMO runs its own characters this way. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md)
- Build a speak-or-wait gate: make silence one of its answers and call the writer only when it opens. A tuned 4B gate matched the labels in 83.40% of cases. Prompted large models reached 58.02% (GPT-4o) to 73.66% (Gemini 2.5 Pro). The authors project a third of the input tokens, but their whole design took 4.36 seconds to answer where the large model alone took 1.42. [GroupGPT, Mar 2026](../sources/2026-03-01-shen-groupgpt.md)
- Rank the reasons to speak: a person's input first, then replies to others, then ideas of its own. [Bounded autonomy, Apr 2026](../sources/2026-04-06-kotoko-bounded-autonomy.md)
- Give every event its own setting for speech and for action, from "require" to "do not", and keep it in configuration. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)

**Settle who yields**

- Keep two from starting at once. AI Town uses a typing marker. [AI Town, Oct 2023](../sources/2023-10-26-jayakar-ai-town-architecture.md) A town of local characters reserves both speakers until the conversation has been saved. [Local townspeople, Nov 2026](../sources/2026-11-08-molino-garp-local-generative-agents.md)
- Write down who may interrupt whom. In one deployed game only a player's whisper interrupts a character that is talking. [Bounded autonomy, Apr 2026](../sources/2026-04-06-kotoko-bounded-autonomy.md) In Fortnite the rule is part of each character's definition. [Fortnite conversations, Dec 2026](../sources/2026-12-07-epic-fortnite-llm-conversations.md) What the program has to undo is on [voice agents](voice-agents.md).

**Bound the amount in code**

- Aim at an equal share. With n active participants, encourage the agent below 1/n of the messages and hold it back above. [Time to talk, Jun 2025](../sources/2025-06-05-eckhaus-time-to-talk.md)
- Use reply-chain decay: let the chance of a reply fall as a chain between agents grows. In one deployed game it starts at 1.0 and drops by 0.2 per step. Without this, chains among five characters always ran into the limit of 10. [Bounded autonomy, Apr 2026](../sources/2026-04-06-kotoko-bounded-autonomy.md) On a chat server two agents told to answer each other went on for at least nine days. [Agents of Chaos, Feb 2026](../sources/2026-02-23-shapira-agents-of-chaos.md)
- Keep lines short. In a chat game, agents on Llama 3.3 70B and Llama 3.1 8B wrote 6.57 and 10.67 words a message where people wrote 3.97. [Time to talk, Jun 2025](../sources/2025-06-05-eckhaus-time-to-talk.md)

**Speak unasked only when it is urgent**

- Default to being available. A helper that commented on every move was minimised or abandoned by at least five of ten players. The interruptions were one reason, repetitive answers another, and one remark was about a piece that was already gone. Use cooldowns, and check the world just before speaking. [Unasked help, Sep 2026](../sources/2026-09-12-li-pearl-unasked-help.md)

**Comment on events without falling behind**

- Write the next line while the current one is spoken. For commentary on a fighting game, written by GPT-4.1 mini, this cut the average silence from 9.5 seconds to under half a second. Skilled people left 1.7. [Parallel commentary, Jun 2026](../sources/2026-06-11-kawamatsu-parallel-commentary.md)
- When something more important happens, stop at the next phrase boundary, add an interjection and move on. With the next line already written, the switch took 0.33 seconds against 2.96 for finishing the sentence, and two judges preferred it. [Mid-sentence switches, Oct 2026](../sources/2026-10-17-kawamatsu-mid-utterance-transition.md)
- For a broadcast, hold the picture back until the first line is ready. A character standing beside the player cannot use this trick. [Parallel commentary, Jun 2026](../sources/2026-06-11-kawamatsu-parallel-commentary.md)

## Where sources disagree

- **Too talkative or too shy?** One study finds that prompted models speak too often. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md) Another, from the same month, finds that large models hold back, but its labels favour speaking up on purpose. [GroupGPT, Mar 2026](../sources/2026-03-01-shen-groupgpt.md) Whoever labels the examples sets the temperament.
- **Can this be solved?** In a scripted game a labelled transcript brought Gemini 3.1 Pro to 98.44%. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md) On scripts of the series Friends it reached 60.54%, and people themselves 60% to 66%. [Speak or stay silent, Mar 2026](../sources/2026-03-12-bhagtani-speak-or-stay-silent.md) This brain's reading: whose turn it is can be computed, social timing is partly taste, so make a wrong interruption cheap.
- **Is unasked talk welcome?** Unwelcome from a tutor in a puzzle. [Unasked help, Sep 2026](../sources/2026-09-12-li-pearl-unasked-help.md) A teammate in a shooter speaks unasked by design. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) This brain's reading: urgency makes the difference.

No source found measures several language-model characters and several people who talk by voice in one running world, or says how many messages a shared room can bear.

## Related

[Characters that talk to strangers](public-character-safety.md) · [Voice agents](voice-agents.md) · [Agents in real time](real-time-agents.md) · [Multi-agent systems](multi-agent-systems.md) · [Directors and game masters](ai-directors.md) · [Evaluating bots, and bots as testers](bot-evaluation.md)
