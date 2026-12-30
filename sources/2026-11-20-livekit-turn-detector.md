---
type: source
title: "LiveKit Turn Detector v1.1: end-of-turn detection that reads and hears"
author: "Leigh Weston, Chenghao Mou"
publisher: "LiveKit blog"
url: https://livekit.com/blog/turn-detector-v1-1
published: 2026-11-20
ingested: 2026-12-29
kind: article
read: full
concepts: [voice-agents]
---

# LiveKit Turn Detector v1.1: end-of-turn detection that reads and hears

**In one line:** Judge a turn detector by how long it waits at a fixed rate of cutting people off: at 5%, a plain silence timer needs 1,600 ms and the two best detectors in this benchmark about half that.

## What it says

- **What shipped.** Version 1.1 takes two inputs: the sound of the user's turn and the text of the agent's previous message. Agents hosted on LiveKit Cloud get it without charge. The smaller v1.1-mini uses audio only, runs on a CPU and has open weights. Both cover 14 languages.
- **Gain (vendor figure).** At the same rate of false interruptions, v1.1 detects the end of a turn 15 to 34% sooner than v1 in English, and 17 to 19% sooner across the 13 other languages.
- **Why the agent's question matters.** "Seven" is a complete answer to a question about the number of guests, but only the first digit of a phone number.
- **The benchmark.** [eot-bench](https://github.com/livekit/eot-bench) uses real recordings of people talking to agents and labels every pause of at least 100 ms as an end or a hold. English has 400 general turns, 800 accented and 1,088 short. Latency means the silence the user hears, not computing time.
- **Wait needed in English to keep false cut-offs at 5%, then at 10%.** LiveKit v1.1 810 and 414 ms; Smallest AI Controller v1 736 and 473 ms; SmartTurn v3.2 1,384 and 956 ms; Deepgram Flux 1,409 and 826 ms; GPT Realtime 2 2,000 and 959 ms; silence timer 1,600 and 1,130 ms.
- **Held to 300 ms,** v1.1 still has 13.4% false cut-offs and the timer 79.3%.
- **Being interrupted is a separate model.** LiveKit's [adaptive interruption handling](https://livekit.com/blog/adaptive-interruption-handling) (March 2026) tells real barge-ins from "uh-huh" and noise. The vendor reports 86% precision with 100% recall once 500 ms of speech overlaps, and 51% of the barge-ins raised by voice activity detection rejected.

## What to do with it

- Pick the tolerable cut-off rate first, then read off the wait. A detector called fast without that rate tells you nothing.
- Pass the agent's last question to the detector. If yours cannot use it, wait longer after asking for numbers, names or lists.
- Test short replies and accented speech as separate sets.
- Use push-to-talk where the game allows it: releasing the key ends the turn with no guessing. (This note's inference.)

## Terms

- **end-of-turn (EoT) detection** — deciding at each pause whether the speaker has finished.
- **false cut-off** — taking the turn at a pause in the middle of someone's sentence.

## Caveats

- LiveKit made the model and the benchmark and leads much of its own table. Data and harness are open.
- One person, one agent, task talk. Open microphones, several speakers and game noise are not tested.
- The repository page is dated June 2026 but lists v1.1; its table was read on 29 December 2026.
