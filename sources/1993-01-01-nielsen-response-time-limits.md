---
type: source
title: "Response Times: The 3 Important Limits"
author: "Jakob Nielsen"
publisher: "Nielsen Norman Group"
url: https://www.nngroup.com/articles/response-times-3-important-limits/
published: 1993-01-01
ingested: 2026-12-29
kind: article
read: full
concepts: [real-time-agents]
---

# Response Times: The 3 Important Limits

**In one line:** A response within 0.1 second feels like the user's own action, within 1 second it keeps a train of thought going, and within 10 seconds it still holds attention; beyond each limit the interface owes the user a different kind of feedback.

## What it says

- **0.1 second.** Up to here people feel they are moving the thing themselves. Nothing is needed except the result.
- **1 second.** People notice a delay of 0.2 to 1 second and sense that the computer is working, but their thinking is not broken. Normally no special feedback is needed. Past one second, show that work is under way.
- **10 seconds.** About the limit for keeping attention on the task. Beyond it people turn to something else, so show how much is done and give a clear way to interrupt. Expect them to need a moment to find their place again.
- **Between 2 and 10 seconds** a full progress bar is too much, because it flashes past. A quieter sign of progress is enough.
- **Unknown length.** If the total work is unknown, report what has been done so far, for example the name of each source as it is searched. A spinner is the last resort, since it shows only that something is alive.
- **Uneven delays need feedback most,** because people cannot learn what to expect.
- **Too fast is also a fault.** Animation and scrolling should follow a real clock, not the speed of the machine.
- **Origin.** The limits go back to work by Miller in 1968 and by Card and colleagues in 1991; the case for progress bars comes from Myers in 1985. In a 2014 addition the author says the advice has not changed in 46 years and does not depend on the technology.

## What to do with it

- Split one agent reaction by limit: an acknowledgement in the body within 0.1 second (a turn of the head, a pause), a first word or movement within about a second, the considered result later.
- Produce the first layer in ordinary code, so that it never waits for a model.
- When work runs past ten seconds, let the character say what it is doing and let the player cancel or walk away.
- Drive reactions and animations from a real clock, so that a faster model does not make a character twitchy.
- Treat the variance of the delay as a design problem of its own, next to the average.

## Terms

- **Percent-done indicator** — a sign showing how much of the work is finished.
- **Display inertia** — the principle that a screen should not change faster than people can follow.

## Caveats

- The limits are rules of thumb for desktop software, drawn from older literature. The article reports no experiment of its own and nothing about conversation, voice or games.
- An excerpt from the 1993 book *Usability Engineering* with a note added in 2014. The page metadata gives 1 January 1993 as its date and shows a change in January 2024.
- In a 2026 study in virtual reality, a floating spinner made a character seem less alive than thinking gestures did, so the form of feedback should fit the world. That comparison is not in this article.
- The split of a reaction into layers is this brain's reading.
