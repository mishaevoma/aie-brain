---
type: source
title: "Mitigating Response Delays in Free-Form Conversations with LLM-powered Intelligent Virtual Agents"
author: "Mykola Maslych and others"
publisher: "University of Central Florida, Virginia Tech, University of Verona and NeuroVulpis; ACM CUI 2025; arXiv"
url: https://arxiv.org/abs/2507.22352
published: 2025-07-30
ingested: 2026-12-29
kind: paper
read: full
concepts: [voice-agents]
---

# Mitigating Response Delays in Free-Form Conversations with LLM-powered Intelligent Virtual Agents

**In one line:** Talking characters lose people when a reply takes more than about four seconds. A thinking gesture with a "hmm" makes the wait feel shorter, a loading icon does not, and neither repairs the rest of the experience.

## What it says

- **Study** [demo]. 54 students in virtual reality talked freely with nine characters in a shop, a hotel and a museum. Replies came after 1.5, 4.0 or 6.5 seconds, combined with no signal, a spinning icon with a sound, or a thinking gesture with a short spoken filler.
- **How 1.5 seconds came about.** On one PC with an RTX 4090: speech recognition 0.13 s, an 8B Llama 3.1 model 0.47 s, speech synthesis through an online service 0.87 s. The longer delays were added on purpose.
- **Delay hurts everything.** Longer waits lowered engagement, impression, perceived competence and the wish to talk again. Between 1.5 and 6.5 seconds all ratings differed. Between 1.5 and 4 seconds only the rating of speed did.
- **Favourites.** 31 of 54 people liked one of the 1.5-second characters most, and 33 of 54 liked one of the 6.5-second characters least.
- **Natural fillers help the feeling of speed** at 4.0 and 6.5 seconds, and made people more willing to use the slowest system. At 1.5 seconds they changed nothing. They did not significantly improve engagement, impression or competence.
- **Icons and sounds did not help** on any rating, although 12 of 54 ranked them first for future use. 35 chose the natural filler.
- **Gesture and voice** were judged about equally useful.

## What to do with it

- Keep the usual reply under four seconds, and treat 1.5 as good.
- For a longer wait, let the body react at once and add a short sound. Skip this when the reply will be quick.
- Do not hang a spinner over a character's head.
- Treat fillers as a patch. Shortening the wait improves the whole impression, a filler only its speed.

## Terms

- **conversational filler** — a short sound, phrase or gesture that holds the turn while the answer is prepared.

## Caveats

- University participants, average age 22; 35 of 54 used VR once a year or never. One person and one character at a time.
- Only three delays were tested, so the four-second limit is a rough boundary and not a measured threshold.
- The microphone was opened and closed with a button, so end-of-turn detection plays no part.
- Voice lines were six fixed phrases. Repetition over a long relationship was not studied.
- Dated by the arXiv version; the conference was in July 2025. Supplementary tables were not opened.
