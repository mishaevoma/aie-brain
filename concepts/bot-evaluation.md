---
type: concept
title: "Evaluating bots, and bots as testers"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Evaluating bots, and bots as testers

**Definition:** Two jobs that share their tools. One is finding out whether a bot in a live world is believable, enjoyable, quick, affordable and safe. The other is using a playtest bot to find faults in the world itself and to predict how hard it will be.

## Why it matters

The easy numbers answer the wrong question. In a King puzzle game, win rate, moves and score mostly repeated whether the level was won, so they cannot show where a test bot stops playing like people. [When agents play differently, Nov 2026](../sources/2026-11-19-smirnov-human-agent-divergence.md) Research leaves the rest open: of 42 papers on language-model characters, seven publish latency figures and two build a runtime guardrail. [LLM characters, Nov 2026](../sources/2026-11-02-mian-llm-npc-mapping-study.md)

## What to do

**Judge the bot by separate questions**

- *Does it pass for a person?* Show pairs of clips, ask which one a person controls, and fix the pass rule in advance. Ignore how sure the judges are, because their certainty did not track accuracy. In clips of a character walking to a goal, smoothness was the reason given most often. [Navigates like me, Mar 2023](../sources/2023-03-02-milani-navigates-like-me.md)
- *Where does it differ from people?* Compare the manner of play, per action and per kind of situation, across the whole spread and not only the average. [When agents play differently, Nov 2026](../sources/2026-11-19-smirnov-human-agent-divergence.md)
- *Do people enjoy it?* One question after a session is stable enough for enjoyment. Immersion needs a multi-question scale, and a sense of skill stays only moderately stable even with one. Measure an unchanged build twice first, to see how far the score moves by itself. [miniPXI retest, Jul 2024](../sources/2024-07-28-haider-minipxi-retest.md)
- *Does it keep its story straight?* Send in two simulated players, one who pushes and one who cooperates, and check every reply against a list of facts and promises. Against the player who pushes, the best narrator tested, GPT-5.2, was still free of contradictions after 20 turns in 42% of stories. [NCP-Bench, Aug 2026](../sources/2026-08-08-ma-ncp-bench.md)
- *Is it quick enough?* Measure while the world keeps running. Claude Opus 5, at high effort, solved 70.0% of tasks with the clock paused and 14.0% live. [Realtime-Bench, Oct 2026](../sources/2026-10-15-tang-realtime-bench.md) This brain's reading: count from the person's action to the visible answer.
- *What does it cost?* Record the price of each kind of model call next to its success rate. In one deployed home assistant device actions took 81% of what Claude Sonnet 5 cost, and a mid-sized local model did them about as well. [Model per call, Oct 2026](../sources/2026-10-06-kasnesis-not-every-call-needs-frontier.md) The price of an hour of play is on [characters that remember](persistent-characters.md).
- *Is it safe?* Send requests that must not work, and count how often the bot acts anyway. In a home-automation test Gemma4 E2B did so in 87.2% of cases. [Model per call, Oct 2026](../sources/2026-10-06-kasnesis-not-every-call-needs-frontier.md) Attacks on what a character says are on [characters that talk to strangers](public-character-safety.md).

**Test behaviour below the level of play**

- Give each behaviour a small test in the engine: one character, one stimulus, time advanced by hand, one visible result. Keep whole-scene tests for the successful path. On Sea of Thieves 70.2% of 23,212 tests had the small form. [Automated testing at Rare, Mar 2019](../sources/2019-03-21-masella-sea-of-thieves-automated-tests.md)
- Require that generated game code can be put into a named state from outside (state injection). On 100 generated browser games, checking single states agreed with expert players at 0.866 to 0.922. Agents told to play through reached 0.510 to 0.588. With Codex the state checks were also 16.6 times faster. [GameGen-Verifier, May 2026](../sources/2026-05-08-jia-gamegen-verifier.md)
- Catch faults that unfold over time from engine data such as position and speed (this brain's reading). In clips from two small demo games with planted faults, twelve vision models stayed near chance. [TempGlitch, May 2026](../sources/2026-05-20-yu-tempglitch.md)

**Let bots test the product**

- Script the tester first. Add learning only for the control that a script cannot handle, such as a helicopter whose handling keeps changing. [EA on learned testers, Jul 2023](../sources/2023-07-19-gillberg-rl-game-testing-aaa.md)
- Pay a language model to find the way through once, turn that run into a script, and replay it on every build. In a Riot Games study on a small sandbox game with combat switched off, the median run cost $0.49 to $13.60, depending on the model. The saved script replayed the whole game in 7.6 minutes with no model. [Off-the-shelf playtesting, Nov 2026](../sources/2026-11-23-maniar-off-the-shelf-playtesting.md)
- Spend the first effort on the state summary. In a commercial online game a GPT-4o tester without one finished 72% of quests, against 96% with it. Three detectors need no judgement: crash, no progress, unusual duration. [TITAN, Sep 2025](../sources/2025-09-26-wang-titan-mmorpg-testing.md)
- To predict difficulty, copy average players and convert the bot's win rate into theirs with levels already played. King's forecast was off by 4.0 points on average in Candy Crush Saga and 5.7 in Candy Crush Soda Saga. Retrain for every new mechanic. [Human-like playtesting, Aug 2018](../sources/2018-08-14-gudmundsson-human-like-playtesting.md)

**Keep people for what is worth playing**

- Use automatic checks as a gate and never as the target of an improvement loop. Across 979 versions of small generated browser games the checklist score and the players' rating correlated at 0.174. On 15 tasks with GPT-6 Astra, revising from the checklist's report lowered the players' rating, and revising from their comments raised it. [AAAWorld, Nov 2026](../sources/2026-11-28-zhou-aaaworld.md)

## Where sources disagree

- **How many reports are false.** Three in ten for a tester on live commercial games. [TITAN, Sep 2025](../sources/2025-09-26-wang-titan-mmorpg-testing.md) At most 10.7% in a small sandbox, with tool failures left out of the count and a model as judge. [Off-the-shelf playtesting, Nov 2026](../sources/2026-11-23-maniar-off-the-shelf-playtesting.md) Plan for a person who sorts them.
- **Can a copying bot stand in for people?** King used one on more than 1,000 new levels. [Human-like playtesting, Aug 2018](../sources/2018-08-14-gudmundsson-human-like-playtesting.md) Its later study finds such a bot far from people in the mode built around long chain reactions. [When agents play differently, Nov 2026](../sources/2026-11-19-smirnov-human-agent-divergence.md) Record which content each bot has been checked on.
- **Do people find bugs?** Three testers new to the games found the fewest known bugs. [TITAN, Sep 2025](../sources/2025-09-26-wang-titan-mmorpg-testing.md) Players' comments improved games most. [AAAWorld, Nov 2026](../sources/2026-11-28-zhou-aaaworld.md) This brain's reading: machines for coverage and rules, people for feel.

None of these studies covers several talking characters and several people together in one running world. Bots that only play have been measured in live matches. See [bots as opponents and companions](believable-bots.md).

## Related

[Bots as opponents and companions](believable-bots.md) · [Evals](evals.md) · [Verification](verification.md) · [Trusting eval numbers](eval-validity.md) · [Agents in real time](real-time-agents.md) · [Learned game agents](learned-game-agents.md) · [Embodied control](embodied-control.md) · [Talking in a group](group-conversation.md)
