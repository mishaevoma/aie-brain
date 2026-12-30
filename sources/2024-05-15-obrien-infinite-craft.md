---
type: source
title: "Behind Infinite Craft, one of the internet's favourite time-killers, its creator wrangles with AI \"alchemy\""
author: "Mike O'Brien"
publisher: "Eurogamer"
url: https://www.eurogamer.net/behind-infinite-craft-one-of-the-internets-favourite-time-killers-its-creator-wrangles-with-ai-alchemy
published: 2024-05-15
ingested: 2026-12-29
kind: article
read: full
concepts: [ai-directors]
---

# Behind Infinite Craft

**In one line:** A browser game lets a language model invent what any two things make together, keeps each answer in one global database, and so gives every player the same world at a cost one developer can carry.

## What it says

- [shipped, 2024] The player begins with the four classical elements and merges them in pairs. The model proposes the result, and it joins a database shared by all.
- Results came from Meta's Llama 2, hosted by Together AI. Weaker models were not good enough, and the best ones would have bankrupted the developer. ChatGPT did not give the wanted results, so an open model was chosen for its flexibility.
- The month before the interview was the most money the developer had ever spent. By then the game broke even.
- Prompting took hundreds of attempts. Examples worked best, but one about superheroes pushed everything towards pop culture.
- A filter for politically or religiously charged results needs constant repair. Emails came from fandoms and religious groups about combinations the developer had not chosen.
- Players did things nobody planned: drawings made of elements, the whole game in Japanese, their own minigames.

## What to do with it

- Give the model a small, closed question (two inputs, one short answer) if you want to store and reuse its answers.
- Save the first answer under its inputs and serve it to everyone. Later requests cost almost nothing, players can compare notes, and the world stays the same for all.
- Make the lookup part of the game: whoever reaches a new entry first can be credited.
- Review and repair stored answers. A bad one is now part of everybody's world, but one correction fixes it for everybody.
- Check your examples. With answers this short, one example can set the tone of the whole game.

## Terms

- **global database** — the shared table of combinations and results.

## Caveats

- A magazine interview, read in full through the Internet Archive. No user counts, prices or error rates.
- The article does not explain the lookup. The developer told [PC Gamer](https://www.pcgamer.com/this-browser-based-endless-crafting-game-starts-you-off-with-fire-and-water-but-it-quickly-escalates-to-god-the-big-bang-and-yin-yoda) (5 February 2024) that the model is asked when somebody crafts something novel, and that article describes the credit for a first discovery. That repeated pairs come from storage is the conclusion of [one outside programmer](https://quuxplusone.github.io/blog/2024/02/08/infinite-craft/) (8 February 2024). [Another](https://debarghyadas.com/writes/infinite-craft/) (14 February 2024) saw identical results for all players and about half a second per answer.
- The advice on reviewing stored answers is this note's inference.
- Storing works because the inputs are two short names. The makers of [Death by AI](https://inworld.ai/blog/how-inworld-helped-the-ai-game-death-by-ai-with-20-million-players-reach-profitability) (August 2025) say it cannot work for them, since fresh outcomes are what their players come for.
