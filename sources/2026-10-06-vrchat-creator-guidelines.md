---
type: source
title: "VRChat Creator Guidelines"
author: "VRChat"
publisher: "VRChat"
url: https://hello.vrchat.com/creator-guidelines
published: 2026-10-06
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-world-scripting]
---

# VRChat Creator Guidelines

**In one line:** A social world lets its creators' scripts silence, block or move a visitor who misbehaves, provided the rules are posted, the reason is given and the visitor can always leave.

## What it says

- **What it is (shipped, rules of a live platform).** VRChat worlds are made by users and carry their own scripts. A world may run a moderation system of its own under conditions.
- **Tell people first.** Everyone who enters must learn that there are rules and that breaking them has consequences. The rules have to be easy to find, for example at the entrance.
- **Explain each act.** A person who is moderated must be told what was done and why.
- **Allowed:** act against somebody misbehaving in this session, move them to a separate area, stop them from using the world's systems or from sending voice, and keep a list of people who may use certain features.
- **Forbidden:** change someone's avatar, crash them or interfere with basic functions, keep them from leaving, and act in advance through a list of blocked people.
- **Disruption by consent.** Full-screen effects, world-wide sound and very large models are normally banned. A show may use them if everybody present agrees.
- **Programs that call the platform's API** must identify themselves honestly, never ask for a user's login, cache and back off, spread scheduled calls at random, and never act on behalf of another user or upload content for them.

## What to do with it

- Before an agent may touch people in a shared space, write the same two lists: what it may do to a person, and what nobody may do, starting with "never keep them from leaving".
- Attach a visible reason to every act against a person.
- Judge what someone does now. Do not let an agent carry a private list of unwanted people from session to session.
- Ask everyone present before effects that take over the senses.

## Terms

- **Allow list** — people who may use a feature, as opposed to a list of people kept out.

## Caveats

- A policy, not a technical limit. The page does not say how often it is enforced.
- On the technical side the platform's scripts can [move only the local player](https://creators.vrchat.com/worlds/udon/players/player-positions), so a world has to ask each visitor's own client to move that visitor.
- The rules were written for people who build worlds. Applying them to agents is this note's reading.
- The platform also asks creators to [declare AI use](https://creators.vrchat.com/worlds/ai-usage-disclosure) when they upload a world (page of December 2026).
