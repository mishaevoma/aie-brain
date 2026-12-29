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

Long histories are costly. At Character.AI the average message arrived with 180 earlier ones. [Inference at Character.AI, Jun 2024](../sources/2024-06-20-characterai-optimizing-inference.md) In 2026 its active users averaged about two hours a day, and computing was the largest expense of a company that did not cover its costs. [Court filing, Oct 2026](../sources/2026-10-13-characterai-first-day-declaration.md)

Without upkeep a strongly drawn character fades, which is called persona drift. In simulated conversations of 28 messages, GPT-5.5, Claude Sonnet 5, DeepSeek V4 Flash and Qwen 3.6 35B played a student with ADHD. By the end they showed about a quarter of the behaviour they had shown at the start. Mild versions of the persona hardly drifted. [Persona drift, Sep 2026](../sources/2026-09-21-leins-prompting-against-persona-drift.md)

## What to do

**Remember**

- Keep the raw record with times and speakers, and search that first. With Qwen3-30B plain search beat six systems that write memories, clearly on one benchmark and barely on another. The figures are on [memory](memory.md). [Raw history, Oct 2026](../sources/2026-10-17-zhou-explicit-memory-vs-raw-history.md)
- Show promises and standing rules in a list of their own near the top of every prompt. Finding is not applying: in one test a rule was found every time and ignored in most cases. The figures are on [memory](memory.md). [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md) This brain's reading: put the list directly after the part that never changes, so that a new promise leaves that part in the prompt cache.
- Put appointments into the schedule by rule. In four of 11 simulated birthday parties, played by Llama 3.2 3B, a guest remembered the invitation and still planned something else. [Local townspeople, Nov 2026](../sources/2026-11-08-molino-garp-local-generative-agents.md)
- Keep what the rules depend on (inventory, conditions, relationships) as state, and give each memory a scope. What belongs to a scene leaves the context when the scene ends, and what belongs to the world stays. [Fractal memory, Nov 2026](../sources/2026-11-25-hidden-door-fractal-memory.md)
- Let players see and correct what is remembered. AI Dungeon ships this: an overview, a searched store in which the least used memory goes first, and pins that are always shown. [AI Dungeon memory, Dec 2026](../sources/2026-12-23-latitude-ai-dungeon-memory-system.md)

**Keep one person's story from the next**

- Tag every memory with who knows it, and filter in code before the prompt is built. [Fractal memory, Nov 2026](../sources/2026-11-25-hidden-door-fractal-memory.md) Telling a model to keep a secret only lowers the number of leaks. On a simulated forum that instruction cut the leaking posts by four fifths for GPT-5 and by a fifth for GPT-4o. [Secrets, May 2026](../sources/2026-05-26-priyanshu-agents-keep-no-secrets.md)
- Treat talk as an untrusted way into memory. [Generative Agents, Apr 2023](../sources/2023-04-07-park-generative-agents.md) Store narrowly, and note the source. When texts were planted in web pages, mails and files, the easier of two assistants to poison was the one that saved and loaded memories more freely. [Memory poisoning, Jun 2026](../sources/2026-06-03-dash-memory-poisoning.md)

**Stay in character**

- Repeat the whole persona every few turns, as a late message. This slowed the fading by 35%. A short correction that names the faded trait slowed it by 87%, but it was written from the same list of 18 behaviours that the score counts. [Persona drift, Sep 2026](../sources/2026-09-21-leins-prompting-against-persona-drift.md)
- Give a trait numbers as well as words: how fast needs grow, how often the character starts a chat. With Llama 3.2 3B, words alone changed the talk and not the behaviour. [Local townspeople, Nov 2026](../sources/2026-11-08-molino-garp-local-generative-agents.md)
- Test with a run of how-to questions. In three open models, with simulated users, such requests pulled the model back towards its usual assistant self, and so out of its role. [Assistant axis, Jan 2026](../sources/2026-01-15-lu-assistant-axis.md)

**Pay less**

- Budget per hour of use, and per call site. In a 280-case test of a home-automation system on Claude Sonnet 5, 81% of the cost came from the call with the longest prompt. Gemma4 12B, run locally, got 95.7% of those cases right. [Model per call, Oct 2026](../sources/2026-10-06-kasnesis-not-every-call-needs-frontier.md)
- Skip the calls nobody would notice. By default the online world OpenMMO calls the model every 5 seconds while something happens around a character, once an hour when nothing does, and never while it sleeps or no player is near. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md)
- Ask the model to choose an activity, then stay in it until a check in code ends it. With GPT-3.5, choosing again at every step cost more and cut conversations to a third of their length. [Lyfe Agents, Oct 2023](../sources/2023-10-03-kaiya-lyfe-agents.md)
- Save worked-out plans together with the conditions under which they hold, and send a short summary of past meetings instead of raw memories. In a town of 25, on GPT-3.5 and GPT-4, both together brought two game days from 25.41 to 10.86 million tokens. [Affordable agents, Feb 2024](../sources/2024-02-03-yu-affordable-generative-agents.md)
- Append to the history and leave the top of the prompt unchanged, so that the state already computed can be reused. [Inference at Character.AI, Jun 2024](../sources/2024-06-20-characterai-optimizing-inference.md)

## What an hour has cost

| Case | Price | Kind of figure |
|---|---|---|
| Lyfe Agents on GPT-3.5 | $0.51 per character and hour [Lyfe Agents, Oct 2023](../sources/2023-10-03-kaiya-lyfe-agents.md) | research, old prices |
| Character.AI in 2024, on its own models | under one cent per hour of chat [Inference at Character.AI, Jun 2024](../sources/2024-06-20-characterai-optimizing-inference.md) | company claim |
| Local townspeople on GPT-4.1 nano | about $0.04 per character and simulated hour, which at the default speed makes about $12 per character and real hour (this brain's arithmetic) [Local townspeople, Nov 2026](../sources/2026-11-08-molino-garp-local-generative-agents.md) | authors' estimate |
| Hosted models tried as PUBG Ally's teacher, one replayed match | $0.02 to $0.06 with Gemma 4 31B, $5.14 to $7.10 with Claude Opus 4.8 [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) | measured; the character itself runs on the player's PC |

The unit differs from row to row, so the rows cannot be compared. None is a current, measured price for an hour of real play.

## Where sources disagree

- **Written memories or raw log?** One shipped story game writes summaries. [AI Dungeon memory, Dec 2026](../sources/2026-12-23-latitude-ai-dungeon-memory-system.md) In a controlled test the raw log won, except for contradictions, the order of events, things never said, very small models and very small token budgets. [Raw history, Oct 2026](../sources/2026-10-17-zhou-explicit-memory-vs-raw-history.md) A third design keeps both side by side. [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md)
- **Does reflection earn its cost?** In 2023 people found characters that draw conclusions from their memories more believable. [Generative Agents, Apr 2023](../sources/2023-04-07-park-generative-agents.md) The minimal design of 2026 leaves reflection out and loses nothing on recall, which is another question. [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md)
- **Why does a model leave its default manner?** The study that measured it blames the topic of the latest message. A replication of December 2026 blames the length of the conversation. Neither tested a character with a personality of its own. [Assistant axis, Jan 2026](../sources/2026-01-15-lu-assistant-axis.md)

No source found follows real players and one character over months.

## Related

[Characters that talk to strangers](public-character-safety.md) · [Bots as opponents and companions](believable-bots.md) · [Memory](memory.md) · [Talking in a group](group-conversation.md) · [Agents in real time](real-time-agents.md) · [Directors and game masters](ai-directors.md) · [Multi-agent systems](multi-agent-systems.md)
