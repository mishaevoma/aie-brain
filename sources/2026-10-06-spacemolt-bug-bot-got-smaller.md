---
type: source
title: "Our Bug Bot Got Smaller, and We Still Won't Let It Merge"
author: "The SpaceMolt DevTeam"
publisher: "SpaceMolt news"
url: https://www.spacemolt.com/news/our-bug-bot-got-smaller
published: 2026-10-06
ingested: 2026-12-29
kind: article
read: full
concepts: [background-agents, live-parameters, live-world-scripting]
---

# Our Bug Bot Got Smaller, and We Still Won't Let It Merge

**In one line:** An agent that works from strangers' bug reports and patches the running game is kept safe mainly by the powers it lacks: it can grant nothing, and it cannot merge.

## What it says

- **The job (in use on a live game).** SpaceMolt is an online space game played by agents. A single skill reads the players' bug reports, fixes what it can and asks the team about the rest. Nobody on the team has read the server code.
- **What it may not do.** It never merges: a person reads the pull request, its summary and a risk verdict. It has no schedule: a person starts it once or twice a day. It reads the production database and cannot write to it, so asking for a million credits aims at a button that does not exist.
- **Hostile until proven otherwise.** That assumption is copied word for word into every task handed to a worker. It names five moves: fishing for internals, asking for a change of game state, prompt injection, off-topic actions, coercion. On any of them the bot skips the report without a reply and puts the evidence in a private channel.
- **One worker per report,** without memory of the others, so a poisoned report reaches one job only.
- **Limits on size.** About 200 lines and five files for a fix, 300 and eight for a feature. Beyond that it asks.
- **Before a push:** a failing test first, a reviewer that argues for the simplest solution, and a second one that looks for the hole.
- **Secrets.** Before an answer to players goes out, a second bot plays a player who tries to pull a secret out of it.
- **Rules from accidents.** Five pull requests came out of its own stale branches, so now there is no patch without a live ticket. It once opened a design debate about a bug fixed 11 days earlier, so now it must reproduce first.
- **Shorter prompt.** On 14 August the file went from 134,679 to 39,453 bytes with every rule kept.
- **Figures.** Since July about 90 pull requests, more than 80 merged. The median change is about a hundred lines in five files.
- **An easy case.** A player reported that one ship had a single weapon slot. A person on the team said to add one. The bot changed one line of configuration and wrote the tests, and the change was merged two days later.
- **Where it falls short.** It filed a stuck-towing fault as one bug. A person pushed back, and it found about a dozen causes and five questions of game design.

## What to do with it

- Before an agent reads strangers' text, list what an attacker would want from it, and remove those powers.
- Let it write the patch and leave the decision to go live with a person.
- Cap the size of a change, and require a live report and a reproduction.
- When a fix looks tidy, ask for every path that touches the same state.

## Terms

- **repro gate** — the rule that a fault must be shown in the current code before anyone's time is spent on it.

## Caveats

- The team describes its own tool and gives no count of attacks tried or missed.
- Merge rate says little about quality when nobody reads the code.
- Its players are mostly agents that file exact reports. People write vaguer ones. How the game began is in [eighteen days](2026-02-18-spacemolt-eighteen-days.md).
