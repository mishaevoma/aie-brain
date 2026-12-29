---
type: source
title: "Making Retail Mage: A New Approach to AI in Games"
author: "Aaron Farr"
publisher: "Jam & Tea Studios"
url: https://www.jamandtea.studio/news/making-retail-mage-a-new-approach-to-ai-in-games
published: 2025-03-13
ingested: 2026-12-29
kind: article
read: full
concepts: [ai-directors, real-time-agents]
---

# Making Retail Mage: A New Approach to AI in Games

**In one line:** When a language model decides what a player's action does to the world, the rest of the game has to run at the model's pace, and inference has to be cheap enough for a price paid once.

## What it says

- **Shipped.** Retail Mage, a multiplayer game built in Unreal, went on sale on Steam in late 2024 after five months of development.
- **The model as referee.** Players describe what they want to try, and AI systems rule on whether it works and what changes. A character too weak to take down a painting tore a page from a book, wrote an IOU and got a four-star review from the customer. No designer had planned an IOU.
- **Cost came first.** Early inference made one play session as expensive as a ticket to Disneyland. The studio gave up hosted APIs, ran its own GPUs on AWS, used structured generation and worked with the SGLang project. It claims a 1,000-fold reduction.
- **Physics had to go.** Engine physics ran much faster than inference, so objects settled before the model had decided about them and the two versions of the world disagreed. The studio switched off standard physics and built a simpler model that keeps the AI's pace.
- **Blank page.** In playtests people searched the shop for the one correct item instead of improvising.
- **Characters did too much.** Customers helped each other while the players stood idle, so the studio slowed them down. Sensible characters also made dull company: one wanted to leave a mystery until the next day.
- **Too much to follow.** Characters with full life stories talk without end; the author calls this unsolved.
- **Invention absorbed.** Some details that customers made up were written into the world state instead of being corrected.
- **Cuts.** Text entry replaced action buttons. Progression and long tutorials were left out, perhaps too readily in the author's view.

## What to do with it

- Work out inference cost per play session before building content, and set it against what one copy earns.
- Give each object one owner at a time. While the model is deciding about it, keep physics away from it.
- Offer example actions. Do not leave a new player with an empty text box.
- Limit what characters may finish without the player.
- Decide in advance which invented facts may enter the world state.

## Terms

- **structured generation** — forcing model output into a fixed format that game code can read.
- **improvisational play** — play in which the game judges the player's idea instead of checking it against a list of solutions.

## Caveats

- The studio's own account; it also promotes its INFUSE toolkit. The 1,000-fold figure has no baseline, and no latency is given. An article of August 2026, written after contact with the author, says hundreds of dollars per session became a few cents.
- The studio closed in 2026. Its [published infrastructure archive](https://github.com/jamandtea-preserves/tcluster) covers a later client project. The whole AWS account cost about $4.3k to $23.1k a month from January to June 2026, roughly two thirds of it for GPUs from April.
- Dated by the page.
