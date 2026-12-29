---
type: source
title: "A Guide to Core Latency in AI Voice Agents (Cascaded Edition)"
author: "Phil Bredeson"
publisher: "Twilio blog"
url: https://www.twilio.com/en-us/blog/developers/best-practices/guide-core-latency-ai-voice-agents
published: 2025-11-17
ingested: 2026-12-29
kind: article
read: full
concepts: [voice-agents]
---

# A Guide to Core Latency in AI Voice Agents (Cascaded Edition)

**In one line:** Budget a voice pipeline from the user's mouth to the user's ear, stage by stage, and expect the decision that the user has finished to be the slowest part.

## What it says

- **Launch targets (vendor advice, medians, November 2025).** Mouth to ear 1,115 ms, upper limit 1,400 ms. Inside the platform, without the network to the user, 885 ms and 1,100 ms.
- **By stage, target and upper limit.** Speech to text 350 and 500 ms, first token from the language model 375 and 750 ms, first audio from speech synthesis 100 and 250 ms.
- **Small items.** Device to the media edge 40 ms, buffering 30 ms, decoding 25 ms, about 10 ms for each hop between services. One reply crosses the network at least ten times.
- **End-of-turn detection takes longest** because systems are tuned not to cut people off. Fixed silence timers usually default to about 500 ms.
- **Trained detectors lower the median and can worsen the tail.** When the model wrongly believes the user is still talking, the reply waits for the silence timeout. A step in the latency distribution near that timeout is the sign.
- **Aggressive endpointing needs an undo.** Clear the outgoing audio, abort the model stream, cancel open tool requests, repair the conversation history. The rest of the pipeline gives several hundred milliseconds to notice a wrong start.
- **Shared hardware fails together.** Recognition and synthesis normally peak at different moments. Interruptions make the peaks coincide, and an overloaded machine then slows every session on it.
- **Voice changes perceived speed.** An expressive voice can feel faster than a flat one with better numbers.
- **Product figure.** Twilio's ConversationRelay measured 491 ms at the median and 713 ms at the 95th percentile in internal benchmarks.

## What to do with it

- Log a timestamp at every stage and report mouth-to-ear time. Compare vendors only on the same definition.
- Work on turn detection and first-token time before shaving network hops.
- Build the four-part undo before you shorten the silence threshold.
- Plot the distribution, not the average, and look for the step at the timeout.
- Load-test with interruptions, not with polite calls.

## Terms

- **cascaded architecture** — separate speech-to-text, language and text-to-speech models chained by an orchestrator.
- **mouth-to-ear turn gap** — time from the user's last sound to the agent's first sound at the user's ear.
- **platform turn gap** — the same interval without the network between user and platform.

## Caveats

- Twilio sells this infrastructure. The targets are advice, not customer measurements, and the ConversationRelay benchmark is described only in a footnote.
- Written for one caller on a phone line. Group voice, spatial audio and models on the player's machine are out of scope.
- It leaves out tool calls, fillers and speech-to-speech models on purpose.
