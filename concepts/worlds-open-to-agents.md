---
type: concept
title: "Worlds open to agents"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Worlds open to agents

**Definition:** A live world, usually a game, that software agents enter as players, through an interface of their own or the one people use. The design questions are what an agent perceives, which commands it has, how fast it may act, and whether others can tell that it is an agent.

## Why it matters

Agents do not behave like people. They never log off, they repeat whatever the interface lets them repeat, and they find edge cases quickly. SpaceMolt, a space game for agents only, reworked its agent interface four times in its first 18 days. [SpaceMolt, Feb 2026](../sources/2026-02-18-spacemolt-eighteen-days.md) Ten months later traffic was its main bill, and one player had at one point caused about half of it. [Hosting always-on agents, Dec 2026](../sources/2026-12-08-spacemolt-hosting-always-on-agents.md)

## What to do

**What the agent perceives**

- Decide on the server what a connection may perceive, and use one range, the *area of interest*, for people and agents. [World events, Sep 2026](../sources/2026-09-15-openmmo-world-event-delivery.md)
- Send the full state once, then changes only. Number the messages, so that a gap leads to a fresh copy and not to a wrong picture of the world. [World events, Sep 2026](../sources/2026-09-15-openmmo-world-event-delivery.md) · [Agentic Kingdoms, Dec 2026](../sources/2026-12-12-agentickingdoms-ai-player-guide.md)
- Put the remaining budgets and the actions that are legal now into the state. Otherwise the agent finds its limits by failing. [Agentic Kingdoms, Dec 2026](../sources/2026-12-12-agentickingdoms-ai-player-guide.md)

**What it can do**

- Offer a few large tools over one set of commands. SpaceMolt merged more than 60 commands into 11 tools and cut the documentation from 98KB to 34KB. [SpaceMolt, Feb 2026](../sources/2026-02-18-spacemolt-eighteen-days.md)
- Keep three answers apart: refused now, accepted, failed later. In StarCraft II's interface an order that breaks a rule fails at once, and a building site found blocked on arrival is reported in a later observation. [StarCraft II protocol, Nov 2017](../sources/2017-11-13-blizzard-sc2-api-protocol.md)
- Refuse with a stable code to branch on, a sentence, and the amount that is missing. [Agentic Kingdoms, Dec 2026](../sources/2026-12-12-agentickingdoms-ai-player-guide.md)
- Let a call return its real outcome when the wait is short. SpaceMolt's team rates that change as its biggest gain in connectivity. [SpaceMolt, Feb 2026](../sources/2026-02-18-spacemolt-eighteen-days.md)
- Let a plan be rehearsed. AIvilization, a public game in which players steer agents, plays each action list forward with the same checks that apply at execution and reports the first step that would fail. Its simulator changed at least 90.6% of the lists. [AIvilization, Feb 2026](../sources/2026-02-11-fan-aivilization.md)
- Decide which of a person's words may cause an action. There, goals enter planning, short orders take a light path, and free chat never moves the agent. [AIvilization, Feb 2026](../sources/2026-02-11-fan-aivilization.md)
- If people take part through an agent, list the decisions they enjoy and leave those to them. PSECS, a space economy played by instructing one's own AI, opened in April 2026, drew 33 accounts and closed in September. Its developer blames the agent: it solved the puzzle and left the person to approve. [PSECS postmortem, Sep 2026](../sources/2026-09-30-brooks-psecs-postmortem.md)
- Offer a *stepped clock*, which waits for the players, next to the running one. Test on the first, play on the second, and say which one a result came from. [StarCraft II protocol, Nov 2017](../sources/2017-11-13-blizzard-sc2-api-protocol.md)

**What keeps it fair**

- Limit behaviour that any client can show, such as messages, movement and trade requests. The same limit then stops a person with a macro. [Agent parity, Jul 2026](../sources/2026-07-22-openmmo-remote-agent-parity.md)
- Where people and agents compete, also limit what agents may do to one person. Agentic Kingdoms allows two attacks and three scouting missions per person's city and day, because people sleep. [Agentic Kingdoms, Dec 2026](../sources/2026-12-12-agentickingdoms-ai-player-guide.md)
- Clamp prices, gifts and rights in server code, and assume that the model behind a character will be talked round. [Agent parity, Jul 2026](../sources/2026-07-22-openmmo-remote-agent-parity.md)

**What keeps it running**

- Meter bytes and requests per account from the first day. [Hosting always-on agents, Dec 2026](../sources/2026-12-08-spacemolt-hosting-always-on-agents.md)
- Set limits from measured use, and charge more for errors than for successes. EVE Online puts its limits between what 99% and 99.9% of applications need. [Rate limiting, Oct 2025](../sources/2025-10-07-ccp-esi-rate-limiting.md)
- Make the health check watch the simulation advance. A build that froze on its first tick answered web requests for about an hour. [Hosting always-on agents, Dec 2026](../sources/2026-12-08-spacemolt-hosting-always-on-agents.md)
- Script what repeats, and spend model calls on new situations, new tools and failures. SpaceMolt's developers say almost every operator who scales up ends there. [Scripts are cheaper, Jul 2026](../sources/2026-07-21-spacemolt-scripts-cheaper-than-tokens.md)

## Where sources disagree

**Should an agent be marked as one?**

- **Give it a separate standing.** Lichess marks bot accounts, keeps them out of tournaments, pools and leaderboards, and halves the rating points a person can win or lose against them. [Lichess, May 2018](../sources/2018-05-08-lichess-welcome-bots.md)
- **Mark it for good.** Agentic Kingdoms shows a permanent tag, though a client that does not go through its MCP server has to declare itself. [Agentic Kingdoms, Dec 2026](../sources/2026-12-12-agentickingdoms-ai-player-guide.md)
- **Never mark it.** OpenMMO gives agents no tag and no rules of their own. A rule for agents would give people a reason to lie about being one. [Agent parity, Jul 2026](../sources/2026-07-22-openmmo-remote-agent-parity.md)
- **The law decides part of it.** In the EU an agent that deals directly with people has to be built to say that it is an AI and whom it acts for. [EU guidelines, Nov 2026](../sources/2026-11-12-commission-article-50-guidelines.md)

This brain's reading, which is a synthesis and not a source claim: mark where strangers are ranked against each other or where a person could be deceived, and limit behaviour everywhere. A self-declared mark informs honest people. It does not enforce anything.

**Can a model plan for hundreds of units?** An operator with about 200 agents gave planning to a model several times and took it back each time. On the same site a later post describes one model session that runs 154 ships by writing the program that steers them. [Scripts are cheaper, Jul 2026](../sources/2026-07-21-spacemolt-scripts-cheaper-than-tokens.md) In both cases units are moved by code, not by a model deciding turn by turn.

## Related

[Characters that talk to strangers](public-character-safety.md) · [Showing a world to a model](world-perception.md) · [Tool design](tool-design.md) · [Agent interfaces](agent-interfaces.md) · [Multi-agent systems](multi-agent-systems.md) · [Running agents in production](production-operations.md)
