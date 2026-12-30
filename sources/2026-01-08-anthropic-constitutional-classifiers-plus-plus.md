---
type: source
title: "Constitutional Classifiers++: Efficient Production-Grade Defenses against Universal Jailbreaks"
author: "Hoagy Cunningham, Jerry Wei, Zihan Wang, Andrew Persic, Alwin Peng and others"
publisher: "Anthropic, arXiv"
url: https://arxiv.org/abs/2601.04603
published: 2026-01-08
ingested: 2026-12-29
kind: paper
read: partial
concepts: [public-character-safety]
---

# Constitutional Classifiers++: Efficient Production-Grade Defenses against Universal Jailbreaks

**In one line:** Judge every reply next to the question that caused it, run a nearly free check on all traffic, and send only the suspicious few percent to a strong classifier; the filter becomes both cheaper and harder to break.

## What it says

- **What it is (vendor research, final system tested silently on production traffic).** Filters that keep Claude from giving detailed help with chemical, biological, radiological and nuclear weapons.
- **Separate checks leak.** One filter on the input and one on the output missed requests split into harmless pieces, and coded replies that make sense only beside the question.
- **Exchange classifier.** One classifier follows the reply as it is generated, with the input in view. It cost about 50% more. Attackers found 2 serious holes in 226K queries, against 13 in 695K for the previous system.
- **Cascade.** A light classifier reads everything and passes about 10% to a stronger one. That was 5.4 times cheaper than the exchange classifier, with 5 holes in 569K queries. A first-stage flag means a second look and not a refusal, so that stage may be oversensitive.
- **Probes.** A linear probe reads the guarded model's own activations at almost no extra cost. Its errors differ from those of a separate classifier, so the pair beats either one. Averaging over 16 tokens keeps one odd token from raising the alarm.
- **Final system.** A probe on everything, and about 5.5% passed to a classifier built from Claude Haiku 4.5. Its compute overhead was 3.5% of the previous generation's. From 1 December 2025 to 1 January 2026 it flagged 0.05% of Claude Sonnet 4.5 traffic. The earlier paper had reported 0.38% refusals.
- **Attack test.** An estimated 1,736 hours and about 198K attempts produced one serious hole, found after 30 hours, and no universal jailbreak.

## What to do with it

- Give the filter both the player's line and the character's reply. An echo or a riddle can look harmless when read alone.
- Build two stages: a small check on every line, a larger model for the few that look wrong. The first stage escalates and never refuses.
- Run a new filter silently on live traffic and read its flag rate before it may block.
- Track holes per thousand attack attempts and the share of normal traffic refused, per release.
- Train on rules for your own domain. These results hold for one narrow topic.

## Terms

- **Constitutional classifier** — a filter trained on synthetic examples generated from written rules.
- **Linear probe** — a very small classifier on a model's internal activations.
- **Universal jailbreak** — one method that gets past the safeguards on most questions of a domain.

## Caveats

- Anthropic measures its own product, on one topic, in text. No delay in milliseconds is given.
- Probes need the model's activations. With a model behind someone else's API you can copy the cascade, not the probe. (Our reading.)
- The systems guarded different models, and bounty rules and questions changed, so comparisons are approximate.
- Experts outside the bounty did find universal jailbreaks for the cascade without probes, a footnote says.
- Main text read in full, appendices not.
