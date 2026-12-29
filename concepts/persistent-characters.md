---
type: concept
title: "Characters that remember"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Characters that remember

**Definition:** Characters that keep memories, relationships and a personality from one session to the next. The craft is to do so at a bearable price for each hour of play.

## Why it matters

History is the bill. At Character.AI the average message arrived with 180 earlier ones. [Inference at Character.AI, Jun 2024](../sources/2024-06-20-characterai-optimizing-inference.md) In 2026 its users stayed about two hours a day, and computing was the largest expense of a company that did not cover its costs. [Court filing, Oct 2026](../sources/2026-10-13-characterai-first-day-declaration.md)

Without upkeep a character fades, which is called persona drift. In simulated conversations of 28 messages, four current models kept about a quarter of the persona they had shown at the start. [Persona drift, Sep 2026](../sources/2026-09-21-leins-prompting-against-persona-drift.md)

## What to do

**Remember**

- Keep the raw record with times and speakers, and search that first. With Qwen3-30B it answered 78.0% of questions about the past, and the best of six systems that write memories 64.0%. A better embedding model alone was worth 14.8 points. [Raw history, Oct 2026](../sources/2026-10-17-zhou-explicit-memory-vs-raw-history.md)
- Show promises and standing rules at the top of every prompt. Finding is not applying: a rule was retrieved in all 20 test cases and mostly ignored, until listing it separately raised success from 52.6% to 94.7%. [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md)
- Put appointments into the schedule by rule. In four of 11 simulated birthday parties a guest remembered the invitation and still planned something else. [Local townspeople, Nov 2026](../sources/2026-11-08-molino-garp-local-generative-agents.md)
- Keep what the rules depend on (inventory, relationships, who has died) as state, and give each memory a scope that ends: this scene, this session, this world. [Fractal memory, Nov 2026](../sources/2026-11-25-hidden-door-fractal-memory.md)
- Let players see and correct what is remembered. AI Dungeon ships this: an overview, a searched store in which the least used memory goes first, and pins that are always shown. [AI Dungeon memory, Dec 2026](../sources/2026-12-23-latitude-ai-dungeon-memory-system.md)

**Keep one person's story from the next**

- Tag every memory with who knows it, and filter in code before the prompt is built. [Fractal memory, Nov 2026](../sources/2026-11-25-hidden-door-fractal-memory.md) Telling a model to keep a secret only lowers the number of leaks: by four fifths for GPT-5, by a fifth for GPT-4o. [Secrets, May 2026](../sources/2026-05-26-priyanshu-agents-keep-no-secrets.md)
- Treat talk as an untrusted way into memory. Store narrowly, and note the source. Of two assistants, the one that saved and loaded memories more freely was the easier to poison. [Memory poisoning, Jun 2026](../sources/2026-06-03-dash-memory-poisoning.md)

**Stay in character**

- Repeat the whole persona every few turns, as a late message. This slowed the fading by 35%. A short correction that names the faded trait slowed it by 87%, in a test that partly rewards itself. [Persona drift, Sep 2026](../sources/2026-09-21-leins-prompting-against-persona-drift.md)
- Give a trait numbers as well as words: how fast needs grow, how often the character starts a chat. Words alone changed the talk and not the behaviour. [Local townspeople, Nov 2026](../sources/2026-11-08-molino-garp-local-generative-agents.md)
- Test with a run of how-to questions. They pull a model back towards its usual assistant self. [Assistant axis, Jan 2026](../sources/2026-01-15-lu-assistant-axis.md)

**Pay less**

- Budget per hour of use, and per call site. In one deployed system, 81% of the hosted bill came from the call that carried the longest prompt, and a 12B model handled it well. [Model per call, Oct 2026](../sources/2026-10-06-kasnesis-not-every-call-needs-frontier.md)
- Skip the calls nobody would notice. One online world calls the model every 5 seconds while something happens around a character, once an hour when nothing does, and never while it sleeps or no player is near. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md)
- Ask the model to choose an activity, then stay in it until a check in code ends it. Choosing again at every step cost more and cut conversations to a third of their length. [Lyfe Agents, Oct 2023](../sources/2023-10-03-kaiya-lyfe-agents.md)
- Save worked-out plans together with the conditions under which they hold. In a town of 25 this brought two game days from 25.41 to 10.86 million tokens. [Affordable agents, Feb 2024](../sources/2024-02-03-yu-affordable-generative-agents.md)
- Append to the history and leave the top of the prompt unchanged, so that the state already computed can be reused. [Inference at Character.AI, Jun 2024](../sources/2024-06-20-characterai-optimizing-inference.md)

## What an hour has cost

| Case | Price | Kind of figure |
|---|---|---|
| Lyfe Agents on GPT-3.5 | $0.51 per character and hour [Lyfe Agents, Oct 2023](../sources/2023-10-03-kaiya-lyfe-agents.md) | research, old prices |
| Character.AI, own models | under one cent per hour of chat [Inference at Character.AI, Jun 2024](../sources/2024-06-20-characterai-optimizing-inference.md) | company claim |
| Local townspeople on a small cloud model | about $0.04 per character and simulated hour [Local townspeople, Nov 2026](../sources/2026-11-08-molino-garp-local-generative-agents.md) | authors' estimate |
| PUBG Ally, one replayed match | $0.02 to $0.06 with Gemma 4 31B, $5.14 to $7.10 with Claude Opus 4.8 [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) | measured |

The unit differs from row to row, so read the table as a range and not as a ranking.

## Where sources disagree

- **Written memories or raw log?** Shipped products write summaries. [AI Dungeon memory, Dec 2026](../sources/2026-12-23-latitude-ai-dungeon-memory-system.md) In a controlled test the raw log won, except for contradictions, things never said and very small models. [Raw history, Oct 2026](../sources/2026-10-17-zhou-explicit-memory-vs-raw-history.md) A third design keeps both side by side. [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md)
- **Does reflection earn its cost?** In 2023 people found characters that draw conclusions from their memories more believable. [Generative Agents, Apr 2023](../sources/2023-04-07-park-generative-agents.md) The minimal design of 2026 leaves reflection out and loses nothing on recall, which is another question. [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md)
- **Why does a persona fade?** The first account blames the latest topic, a replication the length of the talk. [Assistant axis, Jan 2026](../sources/2026-01-15-lu-assistant-axis.md)

No source found follows real players and one character over months.

## Related

[Characters that talk to strangers](public-character-safety.md) · [Bots as opponents and companions](believable-bots.md) · [Memory](memory.md) · [Talking in a group](group-conversation.md) · [Agents in real time](real-time-agents.md) · [Directors and game masters](ai-directors.md) · [Multi-agent systems](multi-agent-systems.md)
