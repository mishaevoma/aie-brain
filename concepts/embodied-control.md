---
type: concept
title: "Embodied control"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Embodied control

**Definition:** A language model decides what a body in a running world should do, and ordinary code decides how, on every tick. The contract between them is the design: what the model may set, how long it holds, and what may overrule it.

## Why it matters

Either half alone does badly. In StarCraft II, ten games each against the strongest built-in opponent that does not cheat, the fast model JEV alone won none, and GPT-6 Astra choosing every action won none. Plans by Astra won two as advice to JEV and nine when code enforced them, though prompts and transport differed too. In a cleaner test enforcement won seven against three, which is not significant. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md)

A model at every step is also expensive. In Blockmate, a hobby project, fetching ten wood took `deepseek-chat` 28,000 tokens when it steered each step. Finished code fetched twenty for none. [Blockmate, Dec 2026](../sources/2026-12-29-kaiffeetasse-blockmate-lessons.md)

## What to do

**Draw the line between model and code**

- Build the code layer so that it can play alone, then let the model steer it. A late or missing answer should cost quality, never control. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)
- Give the model two handles: a one-off action that ends by itself, and a standing mode that opens or closes whole branches. Keep survival reflexes above both. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) (That is what the paper's text says. Its priority figure puts a player's command first.)
- Let the character's own program call the model. OpenMMO first let an outside model steer the world's own characters through tools, and removed that in March 2026. [OpenMMO characters, Nov 2026](../sources/2026-11-02-openmmo-npc-agent-client.md) Players may still bring an agent of their own. [Agent parity, Jul 2026](../sources/2026-07-22-openmmo-remote-agent-parity.md)
- Tie every promise to something the code layer can do. In a Ubisoft demo the squadmates acted through trees. The helper that ran on the model alone described health packs that the game did not have. [Teammates, Nov 2025](../sources/2025-11-25-gamesbeat-ubisoft-teammates.md)
- Treat the *plan as a commitment*: turn it into limits that code enforces (allowed options, budgets, thresholds), not into advice for the fast layer. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md)
- Keep "stop" and danger away from the model. A network call takes as long as a hit. [Blockmate, Dec 2026](../sources/2026-12-29-kaiffeetasse-blockmate-lessons.md)

**Keep the two halves in step**

- Give each plan a version, an expiry and a list of events that cancel it. Leave the last valid plan in force while the next one is written. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md)
- Store with each remaining step what it depends on, and plan again when that breaks, not only on a timer. With accidents in a cooking game a tuned 7B planner finished 94.1% of runs this way, 82.3% without replanning and 23.5% on a timer, in few runs. In a second game timers came much closer. Give every wait a time limit too: the paper's check for deadlocks misses a wait that never comes true. [SyncPlan, Aug 2026](../sources/2026-08-03-you-syncplan-replan-on-invalid.md)
- Declare what may interrupt a state. Unreal's StateTree chooses again only when a transition fires, so staying with a decision is the default. [StateTree, Dec 2026](../sources/2026-12-18-epic-statetree-overview.md)
- Hand over the newest value, not a queue, and let the fast layer read the world itself. A humanoid robot study found that splitting slow and fast control gained nothing until both held: fresh input for the controller, and practice with late input from above. [DASH, Nov 2026](../sources/2026-11-09-xpeng-dash-decoupled-fast-slow-control.md)
- List the requests for which the fast part has to wait, such as an explicit plan or a tool result. Everything else proceeds on what is known. [Talker-Reasoner, Oct 2024](../sources/2024-10-10-deepmind-talker-reasoner.md)
- Run model calls outside the world loop. Let the answer come back as the same kind of input a person sends, and check it on arrival. [AI Town, Oct 2023](../sources/2023-10-26-jayakar-ai-town-architecture.md)
- Let one component decide and let speech report that decision. [Project Sid, Oct 2024](../sources/2024-10-31-altera-project-sid.md) In a two-week live beta some players complained that a teammate acknowledged requests and did not carry them out. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)
- Watch for progress in code. If inventory, position and goal stay the same three times, stop and report. [Blockmate, Dec 2026](../sources/2026-12-29-kaiffeetasse-blockmate-lessons.md)

**Let the model write behaviour, not only choose it**

- Prefer behaviour written ahead of time. A model writes a behaviour tree in a small language, a parser checks it, trial matches rank the candidates, and nothing in the match waits for a model. [PORTAL, Mar 2025](../sources/2025-03-17-tencent-portal-behavior-trees.md)
- When a model writes the control program itself (*code as policy*), spend the effort on the functions it may call. On simulated robot arms no model matched human programs (88.5%) in a single attempt. Gemini 3 Pro went from 24% to 66% with text feedback, a library of helpers and several drafts merged into one, and to 68% with drafts from three models. [CaP-X, Mar 2026](../sources/2026-03-23-fu-cap-x-coding-agents.md)
- Send errors and changes back as text. In the same study raw camera images lowered success, and a written description of what had changed raised it. [CaP-X, Mar 2026](../sources/2026-03-23-fu-cap-x-coding-agents.md)
- Save a program as a skill only after a separate check of its outcome. Without that check one Minecraft agent found 73% fewer items. [Voyager, May 2023](../sources/2023-05-25-wang-voyager.md) What happens to such a library as it grows is on [skills](skills.md).

## Where sources disagree

**When should a model be in the loop at all?**

- **Before play.** Live calls are too slow, so the model is the author of behaviour and not the player. [PORTAL, Mar 2025](../sources/2025-03-17-tencent-portal-behavior-trees.md) A Hearthstone Battlegrounds bot built by language-model agents got 91% of test decisions right in 0.03 seconds each, with the game's simulator to call. GPT-6 Astra, without the simulator, got 63%. On plans for a whole turn, without that help, the bot scored 75% and the best language model 54%. With one second per decision, nearly every language model fell to 0%. [Build, don't play, Oct 2026](../sources/2026-10-24-ma-build-dont-play.md)
- **On events.** A small model on the player's machine is woken by events and sets intent. Players rated the talk above the play. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)
- **All the time, at two speeds.** This won most games, yet seven plans saved from earlier games and enforced in the same way won all ten, against one built-in opponent. The authors do not take that as proof that live planning is unnecessary. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md)

**Does a planner above the fast layer pay?** It did in StarCraft II, where plans stay valid for a minute. [JEV-Star, Sep 2026](../sources/2026-09-23-ma-jev-star.md) In the cooperative level of a shooter that stepped every 40 ms, extra rounds of reasoning before each action gained nothing for Gemini 3.1 Pro (0.03 against 0.04), and lifted a small local model, Qwen 3.5 9B, from 0.00 to 0.04. [ROAR, Oct 2026](../sources/2026-10-16-wang-roar.md)

This brain's reading, which is a synthesis: start with behaviour that code or a model wrote in advance. Add live choice among approved options next. Add live planning last, and only where a plan outlives the time it takes to write.

## Related

[Agents in real time](real-time-agents.md) · [Classical game AI](classical-game-ai.md) · [Showing a world to a model](world-perception.md) · [Skills](skills.md) · [Agents and workflows](agents-and-workflows.md) · [Tool design](tool-design.md) · [Harness](harness.md)
