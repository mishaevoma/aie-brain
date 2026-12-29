---
type: source
title: "Your LLM Badly Needs a DM: How Player Research Taught us the Perils of Unlimited Freedom"
author: "Richard Cole, Ben Ackland"
publisher: "University of Bristol and Meaning Machine, AI and Games Conference (session page)"
url: https://www.aiandgamesconference.com/schedule/your-llm-badly-needs-a-dm-how-player-research-taught-us-the-perils-of-unlimited-freedom/
published: 2026-10-16
ingested: 2026-12-29
kind: article
read: summary-only
concepts: [ai-directors]
---

# Your LLM Badly Needs a DM: How Player Research Taught us the Perils of Unlimited Freedom

**In one line:** Players who may say anything invent their own strategies and assume the game has noticed, so detect those strategies, store them as game state and give them consequences before any dialogue is generated.

## What it says

- **Setting.** Researchers at the University of Bristol studied people playing two detective games by the studio Meaning Machine, Dead Meat and Blood Will Out, in which suspects are questioned in open conversation.
- **Players start designing.** They develop their own ways of interrogating, test theories about a character's psychology and make up rules for how the game works.
- **Borrowed intelligence.** They expect the game to understand what they are trying to do, even when it does nothing of the kind. According to the speakers, much of the intelligence people see in AI characters comes from this belief.
- **The studio changed course.** It moved from better role-play to systems that recognise a player's strategy and attach a consequence to it before the reply is written.
- **Freedom is not the goal.** The speakers argue that open conversation means nothing by itself. Designer, system and player have to give it meaning together.
- **Figures from the first half of the study** ([university record](https://research-information.bris.ac.uk/en/activities/game-developers-conference-gdc-2026/) of a GDC talk, 11 March 2026): 68 sessions across 68 hours, out of 122 sessions in all. It used two standard questionnaires, interviews, game logs and think-aloud play. 95% enjoyed the game, 97% found it rewarding and 75% said they could express themselves or make meaningful choices. The result held across types of player.
- **Complaints** (press reports, March 2026): the freedom was exciting at first and then overwhelming, and people wondered which parts of a conversation mattered.

## What to do with it

- Watch testers, name the strategies they invent, and detect each one with a classifier or a structured field that writes to game state.
- Choose the consequence in rules first. Then ask the model for a line that fits it.
- Show the player that a tactic was noticed.
- Give every conversation a goal and a visible limit.
- Measure a second and a tenth session before you trust enjoyment scores from a first one.

## Terms

- **DM** — dungeon master: here, the part of a game that reads what a player is attempting and answers with consequences.

## Caveats

- Read from a session page and a university record. The talk of 10 November 2026 and the promised paper were not found, so detection methods and results after the redesign are unknown.
- The research was run together with the studio that makes both games, which were still in development in March. [Press reports](https://wccftech.com/genai-study-conducted-by-studio-making-game-with-ai-powered-npcs-claims-96-of-players-enjoy-ai-powered-npcs/) say the money was public.
- Play lasted 20 minutes per person, and no version without AI is mentioned. It says nothing about how long interest lasts.
- Press reports give [95%](https://www.pcgamer.com/software/ai/company-that-makes-generative-ai-powered-npcs-reports-that-95-percent-of-players-enjoy-their-generative-ai-powered-npcs) or [96%](https://wccftech.com/genai-study-conducted-by-studio-making-game-with-ai-powered-npcs-claims-96-of-players-enjoy-ai-powered-npcs/) for enjoyment.
- A separate [University of Southern Denmark study](https://www.sdu.dk/en/forskning/sdumetaverselab/news/when-npcs-talk-back) (64 participants, four dialogue versions of one game) found that fully open conversation raised time spent talking and interest in the characters, but not time spent on the rest of the game.
- Dated by the session page.
