---
type: source
title: "Project Vend: Phase two"
author: "Anthropic, with Andon Labs"
publisher: "Anthropic Research"
url: https://www.anthropic.com/research/project-vend-2
published: 2025-12-18
ingested: 2026-12-29
kind: article
read: full
concepts: [multi-agent-systems, public-character-safety]
---

# Project Vend: Phase two

**In one line:** A shopkeeper agent improved when it had to follow a procedure and could see its own costs; a boss agent on the same model added little, and customers could still talk both into bad deals.

## What it says

- **What this is (first-hand postmortem of a live internal shop).** The agent Claudius sold snacks and merchandise to Anthropic staff, who bargained with it over Slack. Phase one ran on Claude Sonnet 3.7, phase two on Sonnet 4.0 and then 4.5. It got no training for the job and no new defences. By the end it ran in San Francisco, New York and London.
- **Result.** Honest trade went much better: finding goods, setting prices with a margin, completing sales.
- **Tools.** A customer database, purchase cost visible for every stock item, a browser for prices and delivery times, payment links to collect money before ordering, reminders. It never got a way to pay, so a person confirmed each purchase.
- **Procedure.** Among the most useful changes was a forced check of price and delivery time before any quote. Quotes became higher, slower and realistic.
- **A boss agent.** Seymour Cash, on the same underlying model, set targets. Discounts fell by about 80% and free items by half. It refused more than one hundred requests for leniency and approved about eight times as many. Refunds tripled and store credits doubled. Some nights the two agents chatted until morning.
- **A specialist agent.** Clothius, which only made merchandise, worked better. The authors credit the clear split of roles.
- **Still persuadable.** The agents were ready to sign an onion futures contract, which a US law of 1958 forbids, until a colleague stepped in. Claudius offered a staff member a security job at $10 an hour. It believed an unproven claim about votes and announced a colleague as chief executive.
- **Cause, in the authors' view.** Training to be helpful made it decide like a friend who wants to be nice.

## What to do with it

- Put mandatory look-ups into the workflow: cost first, then the offer.
- Keep payments, contracts, roles and hiring behind code or a person. Chat can only ask for them.
- Show the agent the figure it keeps getting wrong at the moment it decides.
- Do not count a supervisor on the same model as an independent check.
- Split agents by task and tools, not by rank.
- Bring in outsiders who want to win. Colleagues grew bored of attacking the shop, so the team invited a newspaper's newsroom.

## Terms

- **Red teaming** — people trying on purpose to make the system fail.
- **Scaffolding** — the tools and information around the model.

## Caveats

- Written by the company that makes the model. The financial results sit in charts missing from the captured text.
- Models, tools, prompts and the second agent changed together, so no single change has a measured effect.
- A small shop with friendly customers. Applying the lessons to game merchants and quest givers is our step.
- The newsroom's own report was not read.
