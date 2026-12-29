---
type: source
title: "AI-generated 'Seinfeld' suspended on Twitch for AI-generated transphobic jokes"
author: "Amanda Silberling"
publisher: "TechCrunch"
url: https://techcrunch.com/2023/02/06/ai-generated-seinfeld-suspended-on-twitch-for-ai-generated-transphobic-jokes/
published: 2023-02-06
ingested: 2026-12-29
kind: article
read: full
concepts: [public-character-safety]
---

# AI-generated 'Seinfeld' suspended on Twitch for AI-generated transphobic jokes

**In one line:** An endless AI show stayed clean until its main model went down; the backup model ran without a working filter and got the channel suspended within hours.

## What it says

- **The product (shipped).** "Nothing, Forever" streamed a sitcom written by a language model almost without a break from December 2022.
- **The normal path.** GPT-3 Davinci wrote the dialogue and OpenAI's moderation tool checked it.
- **The night it failed.** Davinci had technical trouble, so the team switched to the smaller Curie model to stay on air. In a stand-up routine the main character attacked transgender people. Twitch suspended the channel for 14 days.
- **Cause, according to the makers.** After the change of model they had not connected the moderation tool properly.
- **Planned repair.** Safeguards back in place, plus a second moderation system in case the first one drops out while live.

[Vice](https://www.vice.com/en/article/ai-generated-seinfeld-show-nothing-forever-banned-on-twitch-after-transphobic-standup-bit) quotes a staff message from the same night that explains it differently: the moderation tool was in use and did not work with Curie. It also says that they will not use Curie as a fallback again.

## What to do with it

- Put the filter behind the switch between models, so every path to the public passes through it. A backup model inherits the checks or does not run.
- If the filter does not answer, say nothing or play an approved line.
- Rehearse the outage before launch: turn the main model off and read what comes out.
- Prefer silence to a weaker model when nobody is watching the output.

## Terms

- **fallback** — what a system uses when its first choice is unavailable.

## Caveats

- Two press reports from the same day and no technical postmortem. The two explanations do not match, and neither is confirmed by logs.
- The link between the routine and the suspension is the makers' reading. Twitch did not comment.
- Models and tools of early 2023. The gap between main path and backup path is not tied to that generation.
