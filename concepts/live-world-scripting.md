---
type: concept
title: "Scripts in a live world"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Scripts in a live world

**Definition:** Code that players or agents write and that runs inside a world other people are using at that moment. It needs isolation from the server, a budget, a list of powers, and rules for acting on people.

## Why it matters

Platforms have let users script shared worlds for decades, so most of the failures are known. This brain's reading of the cases below: the engine that isolates the code usually holds. What breaks is the bridge between script and host, a set-up step that nobody tests, and any limit counted per object while objects can copy themselves. A model that writes the script adds two things: far more code, and an author that players can talk into anything.

Four questions are separate, and a design has to answer each:

| Question | Weak answer | Stronger answer |
|---|---|---|
| Can it reach the server? | A block list around the live object | Copied data and a few narrow functions, in a process without secrets |
| How much may it use? | A limit per script | A budget per owner and per family of copies |
| What may it touch? | One "trusted" flag | Named powers in nested containers that can only shrink |
| Whom may it act on? | Anyone in range | People who agreed, or visitors under posted rules |

None of these is proven. The budget per family did not end the attacks on Second Life. [Grey goo fence, May 2006](../sources/2006-05-10-linden-grey-goo-fence.md) Roblox's nested containers are an experimental beta. [Roblox capabilities, Dec 2026](../sources/2026-12-18-roblox-script-capabilities.md)

## What to do

**Isolate, and prove it is on**

- Pass copies of data, never live objects. In August 2026 researchers showed that one shared reference was enough to take over the host through isolated-vm, a widely used JavaScript sandbox. It has been repaired since. Run the sandbox in its own process. [isolated-vm escape, Aug 2026](../sources/2026-08-20-endor-isolated-vm-escape.md)
- Replay a known escape at start-up and refuse to run if it works. Mindcraft's sandbox for model-written code was silently off for 17 months. [Mindcraft, Dec 2026](../sources/2026-12-14-mindcraft-code-sandbox.md)

**Budget by owner and by family**

- Add up the time of all scripts of one owner and stop the heaviest. StarfallEx, for the game Garry's Mod, allows each player 5 ms per tick by default, averaged over 100 samples. [StarfallEx, Dec 2026](../sources/2026-12-19-starfallex-limits-in-code.md)
- Count a *script family* as one: give everything a script creates the identity of its root, and charge the root. Second Life learned this from objects that copied themselves. [Grey goo fence, May 2006](../sources/2006-05-10-linden-grey-goo-fence.md)
- Count instructions when runs must repeat exactly; use a clock when they only must not hang. [Wasmtime, Nov 2026](../sources/2026-11-21-bytecodealliance-wasmtime-interrupting.md)
- Decide what an overrun does. Pausing is kinder than ending, but after a pause every earlier check is stale. [Battlecode, Jan 2026](../sources/2026-01-29-battlecode-2026-specs.md)

**Split powers by consequence**

- Keep apart: touch the world, touch a person, punish a person, spend money, use the network. A nested container gets only what its parent also has. [Roblox capabilities, Dec 2026](../sources/2026-12-18-roblox-script-capabilities.md)
- Decide separately what a script may show and what it may act on. [World of Warcraft, Oct 2025](../sources/2025-10-23-blizzard-midnight-combat-addons.md) Existence, count and size give secrets away as well as values. [Aura containers, Jun 2026](../sources/2026-06-18-blizzard-wow-aura-containers.md)
- When an engine can expose its functions to agents in a released game, tag a few verbs of your own and leave the console out. Unreal's version is experimental and has no authentication, so keep it on the local machine. [Unreal MCP, Dec 2026](../sources/2026-12-11-epic-unreal-mcp.md)

**Ask before touching people**

- Request named powers from one person at a time. Let each request replace the last one, limit how often anybody may ask, say who acted and where, and offer a one-step release. [Second Life permissions, Nov 2025](../sources/2025-11-20-linden-llrequestpermissions.md)
- Write down what a world may do to a person and what nobody may. On VRChat a world may act against a visitor who misbehaves if its rules are posted and the reason is given. It may never force a change of avatar or keep somebody from leaving. [VRChat, Oct 2026](../sources/2026-10-06-vrchat-creator-guidelines.md)

**Let a model fill in a form before it writes code**

- Start with schemas. In a Roblox beta limited to cars and one-piece objects, players generate working objects during play, usually in 20 to 40 seconds. The developer writes the behaviour. [4D generation, Feb 2026](../sources/2026-02-04-roblox-4d-generation-beta.md)
- Check generated code against the functions that exist, return errors to the model a few times, then give up. Mindcraft allows five attempts. [Mindcraft, Dec 2026](../sources/2026-12-14-mindcraft-code-sandbox.md)
- Keep switches that stop one script, one family, one owner and everything. Second Life had to turn off all scripts in the world on 18 September 2006. [Grey goo fence, May 2006](../sources/2006-05-10-linden-grey-goo-fence.md) Widen the audience in steps, from a private copy of the world to everyone. (The steps are this brain's reading.)
- Go back by rule and not by hand (this brain's reading): when a new script fails or overruns, restore the last version that worked. No source here describes this for scripts, but careful services treat their settings this way. [Fail small, May 2026](../sources/2026-05-01-cloudflare-fail-small.md) Which actions should wait for a person is on [side effects](side-effects.md).

**When an agent patches the world from players' reports**

- Remove the powers an attacker would ask for. SpaceMolt's repair agent treats every report as hostile, can read the production database, and can neither grant anything nor merge. A person starts it and a person merges. [Bug bot, Oct 2026](../sources/2026-10-06-spacemolt-bug-bot-got-smaller.md)
- Give each report a worker of its own, cap the size of a change, and ask for a reproduction in today's code. When a fix looks tidy, ask for every path that touches the same state: one "single" fault turned out to have about a dozen causes. [Bug bot, Oct 2026](../sources/2026-10-06-spacemolt-bug-bot-got-smaller.md)

## Where sources disagree

- **What happens at the limit?** Second Life failed the calls, which were for creating objects. Delaying them was considered, with the worry that a delayed swarm wakes up later. [Grey goo fence, May 2006](../sources/2006-05-10-linden-grey-goo-fence.md) Battlecode pauses the script and continues next turn. [Battlecode, Jan 2026](../sources/2026-01-29-battlecode-2026-specs.md) StarfallEx ends it. [StarfallEx, Dec 2026](../sources/2026-12-19-starfallex-limits-in-code.md)
- **Who decides about a person's body?** The person, through a list of named powers, except that the owner of the land decides about pushing. [Second Life permissions, Nov 2025](../sources/2025-11-20-linden-llrequestpermissions.md) The world's owner: moving or pushing players is for administrators by default. [StarfallEx, Dec 2026](../sources/2026-12-19-starfallex-limits-in-code.md) On Roblox the powers come from the developer, and the documentation says nothing about asking the player. [Roblox capabilities, Dec 2026](../sources/2026-12-18-roblox-script-capabilities.md)
- **May a model write free code in public?** Mindcraft's code runs on the bot owner's computer. The project leaves it off by default and advises against it on public servers. [Mindcraft, Dec 2026](../sources/2026-12-14-mindcraft-code-sandbox.md) In SpaceMolt one model writes and operates the program behind a fleet of 154 ships, which is a client of the game and not part of its server. [Scripts are cheaper, Jul 2026](../sources/2026-07-21-spacemolt-scripts-cheaper-than-tokens.md) No account turned up by December 2026 of model-written code that runs inside a large world's server without a person's approval, so nobody has shown that it works, or that it cannot.

## Related

[Permissions, sandboxing and containment](sandboxing-and-permissions.md) · [Worlds open to agents](worlds-open-to-agents.md) · [Embodied control](embodied-control.md) · [Directors and game masters](ai-directors.md) · [Live parameters](live-parameters.md) · [Skills](skills.md) · [Background agents](background-agents.md) · [Side effects and approvals](side-effects.md)
