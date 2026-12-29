---
type: concept
title: "Voice agents"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Voice agents

**Definition:** Agents that listen and answer by sound. Either a chain of stages does the work (hear, notice that the person has finished, write, speak), or one speech model does all of it. *Full duplex* means that the model listens and talks at the same time.

## Why it matters

On the telephone, in English, people leave a mean gap of 187 ms between turns and avoid silences above 700 ms. [Turn timing, May 2015](../sources/2015-05-13-roberts-turn-timing.md) Machines are slower, and users notice. In a virtual reality study with 54 people, characters that needed 6.5 seconds scored worse on every question than those that needed 1.5. [Masking delays, Jul 2025](../sources/2025-07-30-maslych-masking-response-delays.md)

## What systems report

| System | Wait before the reply | Parts |
|---|---|---|
| Hosted 26B model in Fortnite, Epic's internal test | median 1 s, against 1.8 s with Gemini 3.1 Flash-Lite [Fortnite conversations, Dec 2026](../sources/2026-12-07-epic-fortnite-llm-conversations.md) | not given |
| 2B model on the player's PC, PUBG Ally | about 1.6 s, or 3.4 s with a cloud model [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) | hearing 0.12, model 0.80, voice 0.70 s; push-to-talk |
| Text only: a merchant in OpenMMO, through a coding agent | 10 s at low effort, 11 s at medium [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md) | not given |
| Vendor's target for a phone agent | 1,115 ms, at most 1,400 [Voice latency, Nov 2025](../sources/2025-11-17-twilio-voice-latency.md) | hearing 350, model 375, voice 100 ms, the rest network and buffers |

The clocks start and stop at different points, so do not rank the rows. This brain's reading: aim for about one second, accept two, and never let four pass in silence.

## What to do

**Choose the architecture by what you must control**

- Take the chain when text has to be checked or replaced before it is spoken. Fortnite and PUBG Ally run chains. In blind calls a chain tied for first place with the best duplex model. [Speech model comparison, Dec 2026](../sources/2026-12-03-artificial-analysis-speech-to-speech.md) Take it too when game events must reach the character as text: Google's duplex model accepts text during a call only as a tool result. [Gemini Live Duplex, Dec 2026](../sources/2026-12-21-google-gemini-live-duplex.md)
- Take full duplex for one person who talks freely with one agent, and connect it only while they do. Google's costs $0.09 a minute for audio, silence included unless standby is on, plus thinking tokens. Its documentation advises against always-on use, because the model also hears people nearby who are not the user. [Gemini Live Duplex, Dec 2026](../sources/2026-12-21-google-gemini-live-duplex.md)
- For spoken orders, let a small tuned classifier take what it is sure of and pass on the rest. In a Tencent shooter it handled 2,148 of 2,550 test commands. Accuracy was 87.2%, against 89.2% when a language model did everything. [Voice companions, Nov 2025](../sources/2025-11-17-tencent-facul-voice-companions.md)

**Notice the end of a turn (end-of-turn detection)**

- Push-to-talk settles it with no guessing. PUBG Ally's live beta worked that way. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)
- Otherwise choose how often you may cut people off, then read how long a detector must wait. At 5% a plain silence timer needs 1,600 ms and the two best detectors in LiveKit's own benchmark about half. Give the detector the agent's last question. [Turn detector, Nov 2026](../sources/2026-11-20-livekit-turn-detector.md)

**Prepare for interruption**

- Build the undo first: clear the audio, stop the model, cancel tool calls, and repair the history. [Voice latency, Nov 2025](../sources/2025-11-17-twilio-voice-latency.md) This brain's reading: cut the history back to what the person heard.
- Do not stop for every overlap. On the telephone 28% of ordinary turn changes between people overlap. [Turn timing, May 2015](../sources/2015-05-13-roberts-turn-timing.md)

**Fill a long wait with the body**

- Turn the head, think visibly, and add a short "hmm". It made waits of 4.0 and 6.5 seconds feel shorter, changed nothing at 1.5, and did not repair the rest of the impression. A loading icon did not help. [Masking delays, Jul 2025](../sources/2025-07-30-maslych-masking-response-delays.md)
- For waits of about two seconds a gesture may do. In a study with 18 people, gestures made the character seem more alive than a spinner or "hmm" sounds picked at random, but not reliably more than no signal at all. [Wait for it, Oct 2026](../sources/2026-10-16-arora-wait-for-it-vr.md)
- Move slow work out of the talking loop. Let a second model or a job run beside it and feed the result in at a suitable moment. [Inkling Interaction, Dec 2026](../sources/2026-12-17-thinkingmachines-inkling-interaction.md)

**Keep words and deeds together**

- Believe the function call, not the spoken "done". [Gemini Live Duplex, Dec 2026](../sources/2026-12-21-google-gemini-live-duplex.md) Some players of PUBG Ally's beta complained that it acknowledged requests and did not carry them out. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)
- Attach captions and game effects to the event that comes after moderation, not to the start of speech. [Fortnite conversations, Dec 2026](../sources/2026-12-07-epic-fortnite-llm-conversations.md)

## Where sources disagree

- **Does speed decide?** Players took PUBG Ally's local model over a slow cloud model by 69.5% to 18.8%, and the cloud model by 52.4% to 31.1% once both were about equally fast. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) Across 33 speech models, callers' preference and the time to the first sound in a separate test went together only weakly (this brain's calculation). [Speech model comparison, Dec 2026](../sources/2026-12-03-artificial-analysis-speech-to-speech.md) This brain's reading: a long wait loses the comparison, and below a second or two other qualities win it.
- **Will the model absorb timing?** Thinking Machines trains it as a skill and drops the separate turn detector. [Inkling Interaction, Dec 2026](../sources/2026-12-17-thinkingmachines-inkling-interaction.md) In a scripted game with three simulated speakers, 12 voice agents were at chance on whose turn it was, though the newest duplex models were not in that test. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md)

Nearly all of this evidence comes from one person with one agent. For more people see [talking in a group](group-conversation.md).

## Related

[Characters that talk to strangers](public-character-safety.md) · [Talking in a group](group-conversation.md) · [Agents in real time](real-time-agents.md) · [Embodied control](embodied-control.md) · [Evaluating bots, and bots as testers](bot-evaluation.md) · [Agent interfaces](agent-interfaces.md)
