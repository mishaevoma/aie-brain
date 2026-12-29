---
type: source
title: "Ubisoft's 'Teammates' demo showcases the future of AI NPCs — with some growing pains"
author: "Alexander Lee"
publisher: "GamesBeat"
url: https://gamesbeat.com/ubisofts-teammates-demo-showcases-the-future-of-ai-npcs-with-some-growing-pains/
published: 2025-11-25
ingested: 2026-12-29
kind: article
read: full
concepts: [embodied-control, world-perception]
---

# Ubisoft's 'Teammates' demo showcases the future of AI NPCs — with some growing pains

**In one line:** The squadmates fight through action trees and use the model only for what a tree cannot know; the helper that runs on the model alone is the one that gave directions to things the game does not contain.

## What it says

- **Status.** A playable research experiment, shown to press in November 2025 and tried by a select group of players. It was never meant for release.
- **Split.** Sofia and Pablo shoot, take cover and follow through action trees. The model adds what a tree cannot know: what the player is asking for and what is happening around them. Jaspar, a voice assistant without a body, runs on the model alone.
- **Stack.** Ubisoft's Snowdrop engine, Gemini 2 as the main model and ElevenLabs for speech.
- **Orders.** The squad followed requests such as flanking an enemy or holding a position, and refused orders that put them at risk. The reporter noticed no repeated line or action in more than an hour.
- **Delay.** Some answers came quickly, others took a couple of seconds. One guest blamed load on Google's servers after the release of Gemini 3.
- **Invented help.** Healing was not built. Asked how to heal, Jaspar still described health packs on the map.
- **Text is the only sense.** The model reads text, so somebody has to describe every object in words. What nobody described does not exist for it: the assistant could not read graffiti.
- **Writing load.** Writers produced thousands of words to feed the model and were still looking for the right amount.
- **Team.** Ubisoft's AI programming team numbered about 30 people in March 2024 and about 80 twenty months later, in November 2025.
- **From Game Developer's reports of the same event** ([21](https://www.gamedeveloper.com/business/ubisoft-s-first-playable-generative-ai-experience-is-an-r-d-experiment-called-teammates-) and [26 November 2025](https://www.gamedeveloper.com/production/-we-need-to-be-humble-ubisoft-on-the-pitfalls-and-purported-potential-of-generative-ai)): designers fix what characters can say and do, and the model chooses by context. The middleware can switch models, because a new model may break existing prompts. The team wants to drop anything a controller does better.

## What to do with it

- Leave combat and movement to a tree, and let the model choose among actions that designers have approved.
- Make an assistant answer from the live feature list and game state. Test it by asking about things the game does not have.
- Plan object descriptions as content work, and log each question that fails for lack of one.
- Keep the model behind your own interface with a set of test prompts, and have a fallback when a shared endpoint slows down.

## Terms

- **action tree** — the article's name for the hand-built decision structure; Ubisoft says behaviour tree.

## Caveats

- One supervised demo at a press event. Ubisoft paid for travel and lodging.
- No latency measurements, model sizes, prompts or running costs are given.
- Reports differ on details: Sofia or Sophia, and a starting team of about 30 or about 25.
- Ubisoft gave a technical talk at NVIDIA GTC in March 2026 ([session S81739](https://www.nvidia.com/en-us/on-demand/session/gtc26-s81739/)). Only its title could be read, so later changes may be missing.
- [Secondary reports](https://explainx.ai/blog/ubisoft-motherbrain-teammates-generative-ai-npc-subsidiary-november-2026) of November 2026 say the team now leads a Ubisoft subsidiary, Motherbrain. Not checked against Ubisoft documents.
