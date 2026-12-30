---
type: source
title: "Full-duplex audio and video with Gemini Live Duplex 1"
author: "Google"
publisher: "Google AI for Developers, Gemini API docs"
url: https://ai.google.dev/gemini-api/docs/live-api/duplex
published: 2026-12-21
ingested: 2026-12-29
kind: docs
read: full
concepts: [voice-agents]
---

# Full-duplex audio and video with Gemini Live Duplex 1

**In one line:** A model that listens and talks at once for $0.09 per connected minute, silence included, which its own documentation says not to use in always-on applications.

## What it says

- **What it is.** `gemini-live-duplex-1`, in beta. It reads 200 ms audio frames and one video frame a second on the same timeline as its own speech, while a background Gemini model reasons and calls tools.
- **Behaviour.** "Yeah" and "uh-huh" do not stop it; a real correction does. It can speak up unprompted, and side talk is less likely to set it off.
- **Control is soft.** Two prompt blocks with prescribed wording set how often it makes listening sounds and how often it interrupts. They are fixed for the session and best effort. There is no listen-only mode and no manual turn control.
- **No text during the call.** Context can be seeded once at the start. After that the model takes audio and video only, apart from tool results.
- **Tools.** Keep them under 15 to 20 seconds. Slow ones bring repeated filler, or claims about results that have not arrived. A tool keeps running when the user interrupts, and the server cannot cancel it.
- **Playback.** Audio arrives 2 to 3 seconds ahead of real time and no event marks an interruption, so the client should queue only about 250 ms.
- **Limits.** One concurrent session on the free tier; 10, 25 or 50 on the paid tiers. A stream runs for at most 60 minutes before reconnecting, and 60 idle seconds end the session. Tuned for English, with preset voices only.
- **Price** ([pricing page](https://ai.google.dev/gemini-api/docs/pricing)). $0.09 a minute for audio, $0.105 with video, $0.02 in optional standby, plus thinking tokens.
- **Not for always-on use.** The stated reason is privacy: it listens all the time and can capture people near the microphone or camera who are not the user.
- **When to use Gemini Live 1 instead.** Strict multi-step tool use, scripted telephony, more than 70 languages, or third-party media kits.

## What to do with it

- Connect a character only while a player is close and talking. Otherwise close the session or use standby.
- Check the session cap against your busiest hour.
- If game events have to reach the character as text, pick another model or route them through tool results.
- Trust the function call, never the spoken "done".
- Tell players that the microphone is live, and get consent.

## Terms

- **full duplex** — listening and speaking at the same time.
- **standby** — a cheaper state that a quiet session can enter after 5 to 60 seconds.

## Caveats

- Vendor documentation for a beta with best-effort service. It gives no latency or quality figures.
- Nothing is said about several people who all address the model.
- One connected character costs $5.40 an hour before thinking tokens (this note's arithmetic).
- The date is the page's last update.
- [Artificial Analysis](https://artificialanalysis.ai/speech-to-speech/arena) ranks the model first in blind one-to-one calls, level with a cascaded system (read on 29 December 2026).
