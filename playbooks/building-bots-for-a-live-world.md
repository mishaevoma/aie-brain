---
type: playbook
title: "Building bots for a live world"
updated: 2026-12-29
reviewed: 2026-12-29
---

# Building bots for a live world

The order of decisions for agents that act and talk inside something people are using at that moment: a game, a shared space, a simulation. Each step works without the ones after it, so stop when the bot is good enough. Three parts are due earlier than their number: steps 4 and 5 together with step 3, the scripted baseline of step 10 before step 3, and step 9 before the first stranger talks to the bot. The order is this brain's reading of the sources. For agents in general see [building an agent product](building-an-agent-product.md).

## 1. Decide what the bot is for

- List the decisions people enjoy and leave those to them. A small game (33 accounts) that people played only through their own agent closed within half a year. Its developer concluded first of all that the agent had done the part that was meant to be fun. [PSECS postmortem, Sep 2026](../sources/2026-09-30-brooks-psecs-postmortem.md)
- Choose between an opponent that wants to win and one that gives a good fight. The choice sets its goals and its forbidden tactics. [Playing to lose, Aug 2010](../sources/2010-08-30-johnson-playing-to-lose.md)
- If people instruct the bot, say which of their words may cause an action. [AIvilization, Feb 2026](../sources/2026-02-11-fan-aivilization.md)

Detail: [bots as opponents and companions](../concepts/believable-bots.md), [directors and game masters](../concepts/ai-directors.md), [worlds open to agents](../concepts/worlds-open-to-agents.md).

## 2. Make it work with no model at all

- Build a body that can play alone in code. In a two-week live beta a teammate's behaviour tree kept acting while a model call was open. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)
- Put human limits into senses and hands, and keep them as data. Build the skill levels from them. [Counter-Strike bot, Mar 2004](../sources/2004-03-22-booth-counter-strike-bot.md)
- Set the time budget first and load-test what is expensive: 45 fighting bots cost far more than 50 walking ones. [Colyseus load test, Jul 2026](../sources/2026-07-25-costanzo-colyseus-load-test.md)
- Train a network only for one skill that a script does badly. [EA, Jun 2026](../sources/2026-06-18-sestini-augmenting-game-ai-rl.md)

Detail: [classical game AI](../concepts/classical-game-ai.md), [bot movement and sensing](../concepts/bot-movement-and-sensing.md), [learned game agents](../concepts/learned-game-agents.md).

## 3. Give the model the slots where it has time

Work from the slowest slot to the fastest.

- **Before play:** let a model write behaviour, tests and simulators. A Hearthstone Battlegrounds bot built by language-model agents got 91% of test decisions right with its simulator at hand, and GPT-6 Astra without it 63%. [Build, don't play, Oct 2026](../sources/2026-10-24-ma-build-dont-play.md)
- **Between sessions:** let a strong model study failures and write short rules for a fast one, after trying them on saved states and at the fast model's own speed. [The world won't wait, Oct 2026](../sources/2026-10-14-pan-world-wont-wait.md)
- **During play, on events:** let it pick from actions you approved. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) Choose on purpose the default that runs when no answer arrives in time, because it will run often. [AgileThinker, Nov 2025](../sources/2025-11-07-wen-agilethinker.md)
- **During play, all the time:** only where a decision outlives the time it takes (this brain's reading). In a shooter that stepped every 40 ms, Gemini 3.1 Pro fell from 0.87 to 0.34, roughly what a scripted bot scored. [ROAR, Oct 2026](../sources/2026-10-16-wang-roar.md)

Detail: [agents in real time](../concepts/real-time-agents.md).

## 4. Write the contract between model and body

- Let the character's own program call the model, not the other way round, and keep one process alive for all characters. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md)
- Turn the model's plan into limits that code enforces. In StarCraft II, ten games each, plans by GPT-6 Astra won seven when code enforced their spending limits and three without. The gap is not statistically significant. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md)
- Give every plan an expiry and the events that cancel it. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md) Plan again when an assumption breaks, not only on a timer. [SyncPlan, Aug 2026](../sources/2026-08-03-you-syncplan-replan-on-invalid.md)
- Keep "stop" and danger in code. [Blockmate, Dec 2026](../sources/2026-12-29-kaiffeetasse-blockmate-lessons.md)
- Let one part decide and let speech report it. [Project Sid, Oct 2024](../sources/2024-10-31-altera-project-sid.md)

Detail: [embodied control](../concepts/embodied-control.md).

## 5. Show it the world in words

- Send engine state as sentences with relative places. In one small game some open models walked away from a goal given as coordinates, though no drop in score was significant. [State design, Jan 2026](../sources/2026-01-25-wong-state-design-matters.md)
- Compute distance, reach and counts in code, and mark guesses as guesses. [Measured and guessed, Nov 2026](../sources/2026-11-04-banwait-measured-and-guessed-perception.md)
- Leave out what the character could not see or hear. [ParliRobo, Oct 2023](../sources/2023-10-29-zheng-parlirobo-lightweight-bots.md)

Detail: [showing a world to a model](../concepts/world-perception.md).

## 6. Let it talk, and mostly let it wait

- Aim for about a second to the first word, and accept two (this brain's reading). Epic measured a median of 1 second for its hosted characters in internal tests. [Fortnite's model change, Nov 2026](../sources/2026-11-30-epic-npc-dialogue-model-switch.md)
- Decide whether to speak apart from what to say, with silence as a normal answer. [GroupGPT, Mar 2026](../sources/2026-03-01-shen-groupgpt.md)
- Put a name on every line the model reads. [MP-Bench, Sep 2026](../sources/2026-09-11-shih-mp-bench.md)
- Limit in code how long agents may answer each other. [Bounded autonomy, Apr 2026](../sources/2026-04-06-kotoko-bounded-autonomy.md)

Detail: [voice agents](../concepts/voice-agents.md), [talking in a group](../concepts/group-conversation.md).

## 7. Let it remember, at a known price

- Keep the raw log and search it. Write each new promise and standing rule into a short list that heads every prompt. [Raw history, Oct 2026](../sources/2026-10-17-zhou-explicit-memory-vs-raw-history.md) · [Minimal memory, Nov 2026](../sources/2026-11-17-liu-rag-in-a-trenchcoat.md)
- Record who knows each fact and filter in code. [Fractal memory, Nov 2026](../sources/2026-11-25-hidden-door-fractal-memory.md)
- Price an hour of play for every call site and give each the cheapest model that passes. [Model per call, Oct 2026](../sources/2026-10-06-kasnesis-not-every-call-needs-frontier.md) One replayed match through hosted models cost from $0.02 with Gemma 4 31B to $7.10 with Claude Opus 4.8. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)

Detail: [characters that remember](../concepts/persistent-characters.md).

## 8. Open its powers one at a time

- Before any of this, time a full restore. Guild Wars 2's European servers needed a snapshot and an ordered log to get a weekend back. [ArenaNet, Jul 2021](../sources/2021-07-15-arenanet-live-game-outage-analysis.md)
- **Over people:** a named effect with a target, a duration, a refusal, a stop and a dry run. [Crowd Control's message format, May 2026](../sources/2026-05-11-crowdcontrol-simplejson-structure.md) Ask one person at a time, for named powers, and keep a one-step release. [Second Life permissions, Nov 2025](../sources/2025-11-20-linden-llrequestpermissions.md)
- **Over values:** a type, bounds and an owner, checked where changes are published. [Configuration at Facebook, Oct 2015](../sources/2015-10-04-facebook-holistic-configuration-management.md)
- **Over outcomes:** rules settle defeat and death and, by this brain's reading, prizes and scores. The model tells the story. [Hidden Door on consequences, Oct 2026](../sources/2026-10-12-hidden-door-choose-your-own-demise.md)
- **Over code, last:** copies instead of live objects, a budget for the whole family of scripts, and a switch for each level. [isolated-vm escape, Aug 2026](../sources/2026-08-20-endor-isolated-vm-escape.md) · [Grey goo fence, May 2006](../sources/2006-05-10-linden-grey-goo-fence.md)
- An agent that changes the product from players' reports gets no power to grant or to merge. [Bug bot, Oct 2026](../sources/2026-10-06-spacemolt-bug-bot-got-smaller.md)

Detail: [scripts in a live world](../concepts/live-world-scripting.md), [live parameters](../concepts/live-parameters.md), [side effects and approvals](../concepts/side-effects.md).

## 9. Guard it and say what it is

- Assume the character will be talked round, and give it nothing to hand out. [Tricked characters, Nov 2025](../sources/2025-11-25-pcgamesn-where-winds-meet-tricked-characters.md)
- Judge each reply beside the line that caused it, and send backup models through the same gate. [Classifiers++, Jan 2026](../sources/2026-01-08-anthropic-constitutional-classifiers-plus-plus.md) · [Nothing, Forever, Feb 2023](../sources/2023-02-06-techcrunch-nothing-forever-fallback.md)
- Say that it is an AI by first contact. In the EU that is the law, except where it is obvious. The Commission's example is a single-player game, so by this brain's reading a shared world has to say it. [EU guidelines, Nov 2026](../sources/2026-11-12-commission-article-50-guidelines.md)

Detail: [characters that talk to strangers](../concepts/public-character-safety.md).

## 10. Measure it while the world runs

- Keep a scripted bot as the baseline and test at the world's real rate. [ROAR, Oct 2026](../sources/2026-10-16-wang-roar.md)
- Judge likeness, enjoyment, speed and cost separately. A generated game that passes an automatic checklist is not yet one that people like. [AAAWorld, Nov 2026](../sources/2026-11-28-zhou-aaaworld.md)
- Let a model find a way through once, then replay it as a script on every build. [Off-the-shelf playtesting, Nov 2026](../sources/2026-11-23-maniar-off-the-shelf-playtesting.md)

Detail: [evaluating bots, and bots as testers](../concepts/bot-evaluation.md).

## What nobody has shown yet

This brain searched until 29 December 2026 and found no published case of the following, so treat a design that rests on one of them as an experiment:

- a language model that directs a live session, compared with a rule-based director ([directors](../concepts/ai-directors.md));
- a language model that tunes a live game's rules in production without a person deciding each change ([live parameters](../concepts/live-parameters.md));
- code that a model writes during play and that runs unreviewed inside a large public world ([scripts](../concepts/live-world-scripting.md));
- several language-model characters and several people who talk by voice in one running world ([talking in a group](../concepts/group-conversation.md));
- one character followed with real players over months ([characters that remember](../concepts/persistent-characters.md));
- a language model in the player's browser, timed while a game draws on the same graphics card ([agents in real time](../concepts/real-time-agents.md));
- a studio's full account of why a public character failed ([characters that talk to strangers](../concepts/public-character-safety.md));
- a trained bot that keeps its quality after a rule change without more training ([learned game agents](../concepts/learned-game-agents.md)).
