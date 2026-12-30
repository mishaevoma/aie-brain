---
type: source
title: "\"The machine is not itself creative. The creativity comes from our authors\""
author: "AI Gamechangers (interview with Hilary Mason and Matt Brandwein, Hidden Door)"
publisher: "AI Gamechangers newsletter"
url: https://aigamechangers.substack.com/p/the-machine-is-not-itself-creative
published: 2025-10-20
ingested: 2026-12-29
kind: article
read: full
concepts: [ai-directors]
---

# "The machine is not itself creative. The creativity comes from our authors"

**In one line:** The founders of a story game with licensed worlds keep it cheap and controlled by generating offline, letting people edit the result, and only ranking and choosing while the player waits.

## What it says

- [shipped in early access, vendor claims] One turn is split into 16 tasks, and far from all of them call a language model. A trained classifier judges how hard an action is for this character. An embedding search picks the next story beat from beats written or generated in advance.
- State lives in a Postgres database that is updated every turn. A second database holds the material and size of things, so the system can refuse a player who puts a Ferris wheel in a pocket.
- Generation becomes ranking: material is made offline, read and edited by people, cached, then ranked live. Part of it comes from one GPU machine the company owns. The founders call their running costs extremely low and give no figure.
- A licensed world is a 100-line Python file that maps it onto shared story patterns, plus special rules. Once the editorial decisions are made, a first version takes about an hour. Authors are asked for at most 10 hours of review.
- No model is trained on an author's work. Authors are to share the revenue, and each world has its own content rating under platform-wide limits.
- Model caution was a problem as well: it refused to let characters be killed in a violent world that needed it.
- An empty text box gave players writer's block. The game now offers three suggestions, drawn from the plot, from mischief and from the character's past.
- The team considered real-time multiplayer and decided against it. Players share cards and story moments afterwards.

## What to do with it

- List the steps of one turn and ask which of them need a language model.
- Generate and check before the session, and choose during it. Keep live generation for text that depends on this player.
- Give objects the few properties your refusals depend on.
- Offer example moves next to free text.
- Set content limits per world and outside the model, and test that the model can reach the harsher ones.

## Terms

- **world seed** — the small definition file that maps a licensed world onto shared story patterns.
- **beat** — one planned step of a story pattern, such as the setback in a heist.

## Caveats

- Founders describing their own product before it charged money. No cost, retention or quality figures.
- The architecture has moved. In October 2026 the company [described](https://www.hiddendoor.co/blog/agentic-story-harness-narrative-ai-context-model) one strong tool-using model with much less enforced structure, still guided by hand-written playbooks.
- The view on multiplayer is contested. Latitude [opened Voyage](https://finance.yahoo.com/technology/ai/articles/latitude-opens-voyage-everyone-introducing-195700230.html) in August 2026 and claims that one world state makes group play work.
- An edited newsletter interview. Later posts by the company cover [consequences](2026-10-12-hidden-door-choose-your-own-demise.md), [fast and slow models](2026-10-16-hidden-door-fast-slow-harness.md) and [memory and secrets](2026-11-25-hidden-door-fractal-memory.md).
