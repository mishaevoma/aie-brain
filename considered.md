# Considered, not ingested

Sources that were looked at and left out. `brain-ingest` and `brain-refresh` check this list before proposing anything, so the same item is not weighed twice.

Rules:

- One row per source, with the date it was considered, a link, the outcome and a one-line reason.
- Outcomes: `no material` (it adds nothing the brain can use) or `owner passed` (the owner turned it down).
- This repository is public. Give a reason about fit, such as "repeats the note on X", "announcement with no practice" or "outside the brain's scope". Never a judgement of the author.
- If a source here is ingested later, remove its row in the same change. The lint fails when a link is both here and in `sources/`.

| Date | Source | Outcome | Reason |
|---|---|---|---|
| 2026-11-17 | [Minions: Stripe’s one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) | no material | Part 1 of a series; repeats the note on part 2, which covers the same system in more depth. |
| 2026-11-17 | [Who needs workflows when you have agents?](https://temporal.io/blog/who-needs-workflows-when-you-have-agents) | no material | Repeats the notes on mixing fixed steps and agent steps (Stripe, Dropbox, DoorDash). |
| 2026-11-17 | [How a durable workflow engine works: you might not need a queue](https://www.inngest.com/blog/how-durable-workflow-engines-work) | no material | General explainer; repeats the notes on durable execution. |
| 2026-11-17 | [The thread is the Workflow](https://temporal.io/blog/manetu-the-thread-is-the-workflow) | no material | Repeats the note on running the Pi harness on Temporal. |
| 2026-11-17 | [Durable Task extension for Microsoft Agent Framework](https://learn.microsoft.com/en-us/azure/durable-task/sdks/durable-agents-microsoft-agent-framework) | no material | Setup guide with no practice beyond the notes on durable execution. |
| 2026-11-17 | [What's This Golem Cloud Thing About?](https://golem.cloud/blog/whats-this-golem-cloud-thing-about/) | no material | Product description with no production practice to act on. |
| 2026-11-17 | [What's New in Dapr 1.19](https://www.diagrid.io/blog/dapr-1-19-release-highlights) | no material | Release notes. |
| 2026-11-17 | [Agents That Survive a Crash Without Paying for the Same Tokens Twice](https://www.union.ai/blog-post/agents-that-survive-a-crash-without-paying-for-the-same-tokens-twice) | no material | Short tip; repeats the notes on recording model calls. |
| 2026-11-17 | [A platform engineer's guide to workflow orchestration](https://vercel.com/i/workflow-orchestration) | no material | General explainer. |
| 2026-11-17 | [Lambda durable functions: Real implementation notes](https://depot.dev/blog/lambda-durable-implementation) | no material | Not about agents. |
| 2026-11-17 | [Decomposed Durability for Data Workflows](https://www.prefect.io/blog/decomposed-durability-a-different-approach-to-durable-execution) | no material | About data workflows, outside the brain's scope. |
| 2026-11-17 | [Bringing more agent harnesses and frameworks to Cloudflare, starting with Flue](https://blog.cloudflare.com/agents-platform-flue-sdk) | no material | Its practice is covered by the notes on Cloudflare's agent documentation. |
| 2026-11-17 | [Why managed agents are the next big thing in agent building](https://www.langchain.com/blog/why-managed-agents-are-the-next-big-thing-in-agent-building) | no material | An argument with no practice or figures; other notes cover the build-or-rent positions. |
| 2026-11-17 | [Introducing eve 1.0](https://vercel.com/blog/eve-is-now-generally-available) | no material | Launch announcement. |
| 2026-11-17 | [A new programming model for durable execution](https://vercel.com/blog/a-new-programming-model-for-durable-execution) | no material | Superseded by the note on Workflow SDK 5. |
| 2026-11-17 | [How Fluid compute pricing compares to EC2, Fargate, and EKS](https://vercel.com/kb/guide/fluid-compute-vs-cloud-cost) | no material | Price comparison that is not about agents. |
| 2026-11-17 | [Vercel Sandbox: Persistence](https://vercel.com/docs/sandbox/concepts/persistent-sandboxes) | no material | Repeats, for another vendor, the note on sandbox persistence. |
| 2026-11-17 | [Introducing Dynamic Workflows](https://blog.cloudflare.com/dynamic-workflows) | no material | Launch announcement. |
| 2026-11-17 | [Introducing: Cloudflare Agents](https://blog.cloudflare.com/agents-on-cloudflare) | no material | Launch announcement. |
| 2026-11-17 | [We rebuilt LangSmith around the agent](https://www.langchain.com/blog/we-rebuilt-langsmith-around-the-agent) | no material | Product announcement about registry and governance. |
| 2026-11-17 | [Letta Agents SDK: An SDK for stateful agents](https://www.letta.com/blog/introducing-the-letta-agent-sdk/) | no material | Announcement with no practice to act on. |
| 2026-11-17 | [Sandbox snapshots: hibernate and resume agents fast](https://blaxel.ai/blog/sandbox-snapshot-hibernate-resume-ai-agents) | no material | Repeats the note on sandbox persistence. |
| 2026-11-17 | [VMs (Pause & Fork)](https://www.daytona.io/dotfiles/vms-pause-and-fork) | no material | Announcement. |
| 2026-11-17 | [Modal becomes a gVisor maintainer](https://modal.com/blog/modal-gvisor-maintainer) | no material | Announcement. |
| 2026-11-17 | [Turn And Face The Strange](https://fly.io/blog/kurt-scott-money-sprites/) | no material | Announcement. |
| 2026-11-17 | [What's new in Gemini Enterprise Agent Platform](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-in-gemini-enterprise-agent-platform) | no material | Availability announcement. |
| 2026-11-17 | [Scaling AI Agent Infrastructure with the MCP Stateless updates](https://developers.googleblog.com/scaling-ai-agent-infrastructure-with-the-mcp-stateless-updates/) | no material | Secondary account of the specification release, which has its own note. |
| 2026-11-17 | [The 2026-07-28 MCP Specification Release Candidate](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/) | no material | Superseded by the note on the final release. |
| 2026-11-17 | [Durable agent approval workflows on Vercel](https://vercel.com/kb/guide/agent-approval-workflow-stack-guide) | no material | Repeats the note on running durable agents on Vercel. |
| 2026-11-17 | [Identity-Chained Authorization with Auth0 Token Vault](https://auth0.com/blog/identity-chained-authorization-auth0-token-vault/) | no material | A demonstration project with no production practice. |
| 2026-11-17 | [Creating a Multi-Tenant AI Agent Platform Handling 7K+ Sessions Without Cross-Team Interference](https://engineering.salesforce.com/building-a-multi-tenant-ai-agent-platform-handling-7k-sessions-without-cross-team-interference/) | no material | Names the problem without describing the mechanism. |
| 2026-11-17 | [See what's happening. Control what happens next.](https://temporal.io/blog/production-controls) | no material | Product announcement. |
| 2026-11-17 | [What Is an Agent Runtime?](https://restate.dev/what-is-an-agent-runtime) | no material | Repeats the vocabulary in the note on frameworks, runtimes and harnesses. |
| 2026-11-17 | [Your Agent Architecture Has a Half-Life. Your Execution Layer Shouldn't.](https://www.inngest.com/blog/your-agent-architecture-has-a-half-life) | no material | Repeats the argument in the note on checkpointing. |
| 2026-11-17 | [The importance of Agent Harness in 2026](https://www.philschmid.de/agent-harness-2026) | no material | Definitions that the harness page already covers. |
| 2026-11-17 | [The anatomy of an agent harness](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) | no material | Definitions that the harness page already covers. |
| 2026-11-17 | [Amazon's vibe-coding tool Kiro reportedly vibed too hard](https://www.theregister.com/2026/02/20/amazon_denies_kiro_agentic_ai_behind_outage/) | no material | Second-hand report of an incident that the company disputes. |
| 2026-11-17 | [How We Built Secure, Scalable Agent Sandbox Infrastructure](https://browser-use.com/posts/two-ways-to-sandbox-agents) | no material | Repeats the sandbox design in the note on Sierra's Agency. |
| 2026-11-17 | [The self-driving codebase: Building Horizon at WorkOS](https://workos.com/blog/project-horizon) | no material | Repeats the notes on Harvey's and Shopify's platforms at smaller scale. |
| 2026-11-17 | [How we built a background agent to cover 30% of our backlog](https://docs.litellm.ai/blog/lap-internal-agent-30-percent) | no material | Three weeks of use at the time of writing; too early for practice. |
| 2026-11-17 | [Ready for your busiest day: how we scale](https://www.intercom.com/blog/ready-for-your-busiest-day-how-we-scale) | no material | One section on the agent, with no runtime detail. |
| 2026-11-17 | [Replit’s Architecture Behind Secure Agent Work](https://replit.com/blog/architecture-behind-secure-agent-work) | no material | Overview without mechanism. |
| 2026-11-17 | [Block rolls out Builderbot](https://block.xyz/inside/block-rolls-out-builderbot-a-new-suite-of-ai-native-tools-that-changes-the-way-we-ship) | no material | Announcement. |
| 2026-11-17 | [Agentic automation in practice: putting standard engineering work on autopilot](https://www.atlassian.com/blog/development/agentic-automation-in-practice-putting-standard-engineering-work-on-autopilot) | no material | Little runtime detail beyond the note on Rovo's harness. |
| 2026-11-17 | [Scaling Engineering with Agentic Workflows](https://blog.duolingo.com/agentic-workflows/) | no material | Little runtime detail. |
| 2026-11-17 | [The Agent Stack](https://vercel.com/blog/agent-stack) | no material | Launch announcement. |
| 2026-11-17 | [Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform) | no material | Positioning with no practice to act on. |
| 2026-11-17 | [Horizon](https://sierra.ai/blog/horizon) | no material | Launch announcement. |
| 2026-11-17 | [Missions](https://decagon.ai/blog/missions) | no material | Launch announcement. |
| 2026-12-29 | [Hierarchical AI for Multiplayer Bots in Killzone 3](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter29_Hierarchical_AI_for_Multiplayer_Bots_in_Killzone_3.pdf) | no material | Repeats the note on HTN planners for another game. |
| 2026-12-29 | [Behavior Decision System: Dragon Age Inquisition's Utility Scoring Architecture](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter31_Behavior_Decision_System_Dragon_Age_Inquisition%E2%80%99s_Utility_Scoring_Architecture.pdf) | no material | Repeats the note on utility considerations. |
| 2026-12-29 | [Squad Coordination in Days Gone](http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter12_Squad_Coordination_in_Days_Gone.pdf) | no material | About squads in one game; the notes on Mafia III and F.E.A.R. cover the general points. |
| 2026-12-29 | [The Behavior Tree Starter Kit](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter06_The_Behavior_Tree_Starter_Kit.pdf) | no material | Implementation tutorial; the note on Halo 2 covers the idea. |
| 2026-12-29 | [Hierarchical Portfolio Search in Prismata](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter30_Hierarchical_Portfolio_Search_in_Prismata.pdf) | no material | Tree search for a turn-based game. |
| 2026-12-29 | [HTN Planning in Decima](https://guerrilla-games.com/read/htn-planning-in-decima) | no material | Slides on a second planner of the same kind as the one already in the brain. |
| 2026-12-29 | [Context Steering: Behavior-Driven Steering at the Macro Scale](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter18_Context_Steering_Behavior-Driven_Steering_at_the_Macro_Scale.pdf) | no material | A refinement of steering; the note on steering behaviours covers the layer. |
| 2026-12-29 | [Flooding the Influence Map for Chase in Dishonored 2](http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter06_Flooding_the_Influence_Map_for_Chase_in_Dishonored_2.pdf) | no material | One narrow behaviour. |
| 2026-12-29 | [Crytek's Target Tracks Perception System](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter31_Crytek%27s_Target_Tracks_Perception_System.pdf) | no material | Repeats the note on perception in Splinter Cell: Blacklist. |
| 2026-12-29 | [Precomputed Pathfinding for Large and Detailed Worlds on MMO Servers](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter20_Precomputed_Pathfinding_for_Large_and_Detailed_Worlds_on_MMO_Servers.pdf) | no material | Works on maps that never change. |
| 2026-12-29 | [Crowd Pathfinding and Steering Using Flow Field Tiles](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter23_Crowd_Pathfinding_and_Steering_Using_Flow_Field_Tiles.pdf) | no material | A technique for crowds, given without timings. |
| 2026-12-29 | [Agent Reaction Time: How Fast Should An AI React?](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter05_Agent_Reaction_Time_How_Fast_Should_An_AI_React.pdf) | no material | Two figures; the notes on opponents cover the practice. |
| 2026-12-29 | [1000 NPCs at 60 FPS](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter34_1000_NPCs_at_60_FPS.pdf) | no material | A management game seen from above; the note on Kingdom Come covers budgets for characters. |
| 2026-12-29 | [An Architecture Overview for AI in Racing Games](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter38_An_Architecture_Overview_for_AI_in_Racing_Games.pdf) | no material | The note on Driver San Francisco covers vehicles. |
| 2026-12-29 | [Planning Movement on Player-Modifiable Maps](http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter14_Planning_Movement_on_Player-Modifiable_Maps.pdf) | no material | For a turn-based game. |
| 2026-12-29 | [Assassin's Creed Origins: Building Living Worlds Through Artificial Intelligence](https://news.ubisoft.com/en-us/article/1fBJdvSr4f7pMNH3EQ8Z2Y/assassins-creed-origins-building-living-worlds-through-artificial-intelligence) | no material | Short interview; the note on Kingdom Come gives fuller figures. |
| 2026-12-29 | [Massive Crowd on Assassin's Creed Unity: AI Recycling](https://archive.org/download/GDC2015Cournoyer/GDC2015-Cournoyer.pdf) | no material | Older account of the practice in the note on Kingdom Come. |
| 2026-12-29 | [Asynchronous Navigation Processing](https://www.havok.com/blog/asynchronous-navigation-processing/) | no material | Vendor post; the vendor's talk is in the brain. |
| 2026-12-29 | [How Forza Rebuilt Their Drivatar AI System](https://www.aiandgames.com/p/how-forza-rebuilt-their-drivatar) | no material | Secondary account; the learned-agents page has first-hand sources. |
| 2026-12-29 | [AlphaStar](https://storage.googleapis.com/deepmind-media/research/alphastar/AlphaStar_unformatted.pdf) | no material | Same lesson as the note on OpenAI Five. |
| 2026-12-29 | [Towards Playing Full MOBA Games with Deep Reinforcement Learning](https://arxiv.org/abs/2011.12692) | no material | Same lesson as the note on OpenAI Five. |
| 2026-12-29 | [Human-level performance in first-person multiplayer games with population-based deep reinforcement learning](https://arxiv.org/abs/1807.01281) | no material | Older demonstration; the note on OpenAI Five covers the lesson. |
| 2026-12-29 | [Counter-Strike Deathmatch with Large-Scale Behavioural Cloning](https://arxiv.org/abs/2104.04258) | no material | Superseded by the note on learned movement for Counter-Strike bots. |
| 2026-12-29 | [Scaling Behavior Cloning Improves Causal Reasoning: An Open Model for Real-Time Video Game Playing](https://arxiv.org/abs/2601.04575) | no material | A model release without a measured human baseline. |
| 2026-12-29 | [Rule-enhanced reinforcement learning in a large shooter map](https://arxiv.org/abs/2410.04936) | no material | Research on one game that gives no running cost. |
| 2026-12-29 | [Little Learning Machines](https://ceur-ws.org/Vol-3626/paper11.pdf) | no material | A game about training agents, outside the question of running them. |
| 2026-12-29 | [How Forza's Drivatar Actually Works](https://www.gamedeveloper.com/design/how-forza-s-drivatar-actually-works) | no material | Secondary analysis. |
| 2026-12-29 | [Navigation Turing Test (NTT): Learning to Evaluate Human-Like Navigation](https://arxiv.org/abs/2105.09637) | no material | Superseded by the note on its 2023 follow-up. |
| 2026-12-29 | [Assessing the Believability of Computer Players in Video Games](https://www.frontiersin.org/articles/10.3389/fcomp.2021.774763/full) | no material | A test protocol tried on very small groups; the evaluation page has larger ones. |
| 2026-12-29 | [UT^2: Human-like Behavior via Neuroevolution of Combat Behavior and Replay of Human Traces](https://nn.cs.utexas.edu/downloads/papers/schrum.cig11competition.pdf) | no material | One entry to an older contest. |
| 2026-12-29 | [Creating Human-like Synthetic Characters with Multiple Skill Levels](https://www.qrg.northwestern.edu/Resources/aigames.org/2001/Laird.pdf) | no material | A pilot with eight judges. |
| 2026-12-29 | [Artificial Stupidity: The Art of Intentional Mistakes](http://lars.liden.cc/Publications/Downloads/2003_AIWisdom.pdf) | no material | Same ground as the note on playing to lose. |
| 2026-12-29 | [Intelligent Mistakes: How to Incorporate Stupidity Into Your AI Code](https://www.gamedeveloper.com/programming/intelligent-mistakes-how-to-incorporate-stupidity-into-your-ai-code) | no material | Same ground as the note on playing to lose. |
| 2026-12-29 | [Inside Infinite, August 2021](https://www.halowaypoint.com/news/inside-infinite-august-2021) | no material | Bots are a small part of a long community post. |
| 2026-12-29 | [Street Fighter 6's CPU is designed to feel pressured](https://automaton-media.com/en/news/street-fighter-6s-cpu-is-designed-to-feel-pressured-just-like-a-human-and-make-input-mistakes/) | no material | Short report; the note on the V-Rival mode covers the game. |
| 2026-12-29 | [The Many Challenges of Human-Like Agents in Virtual Game Environments](https://arxiv.org/abs/2505.20011) | no material | Survey; the pages use the primary sources. |
| 2026-12-29 | [Managing Pacing in Procedural Levels in Warframe](http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter07_Managing_Pacing_in_Procedural_Levels_in_Warframe.pdf) | no material | Repeats the note on Left 4 Dead's director for another game. |
| 2026-12-29 | [AI for Dynamic Difficulty Adjustment in Games](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf) | no material | An early proposal without an evaluation. |
| 2026-12-29 | [Adaptation in Digital Games: The Effect of Challenge Adjustment on Player Performance and Experience](https://doi.org/10.1145/2793107.2793141) | no material | Extended by the note on told and untold adaptation. |
| 2026-12-29 | [The Pure Advantage: Advanced Racing Game AI](https://gamedeveloper.com/design/the-pure-advantage-advanced-racing-game-ai) | no material | About racing opponents only. |
| 2026-12-29 | [Revisiting the AI of Alien: Isolation](https://www.gamedeveloper.com/design/revisiting-the-ai-of-alien-isolation) | no material | Companion to the source already in the brain. |
| 2026-12-29 | [Static Vs. Agentic Game Master AI for Facilitating Solo Role-Playing Experiences](https://arxiv.org/abs/2502.19519) | no material | Overlaps the note on a game master with function calls. |
| 2026-12-29 | [Creating Hybrid Interactive Narrative Systems with LLM](https://arxiv.org/abs/2611.02807) | no material | Small study of single-player stories. |
| 2026-12-29 | [World-State Transformations for Neuro-symbolic Interactive Storytelling](https://arxiv.org/abs/2605.24719) | no material | Small study; the notes on state lists cover the point. |
| 2026-12-29 | [IF:CARGO: LLM-Based Semantic Compilation for AI-Native Rule Programming Games](https://arxiv.org/abs/2608.12195) | no material | A game concept without results. |
| 2026-12-29 | [NARRA-Gym for Evaluating Interactive Narrative Agents](https://arxiv.org/abs/2605.08503) | no material | A benchmark for single-player text; NCP-Bench is in the brain. |
| 2026-12-29 | [Towards Enhanced Immersion and Agency for LLM-based Interactive Drama](https://arxiv.org/abs/2502.17878) | no material | Single-player text. |
| 2026-12-29 | [CALYPSO: LLMs as Dungeon Masters' Assistants](https://arxiv.org/abs/2308.07540) | no material | A helper for human game masters, on older models. |
| 2026-12-29 | [Generative agent-based modeling with Concordia](https://arxiv.org/abs/2312.03664) | no material | The brain has a later source that builds on it. |
| 2026-12-29 | [OMNI-EPIC: Open-endedness via Models of human Notions of Interestingness](https://arxiv.org/abs/2405.15568) | no material | About generating training worlds. |
| 2026-12-29 | [GAVEL: Generating Games Via Evolution and Language Models](https://arxiv.org/abs/2407.09388) | no material | About inventing board games. |
| 2026-12-29 | [UniGameBench: Unified Benchmark for Diverse Game Generation](https://arxiv.org/abs/2612.10323) | no material | Supports the notes on checking generated games and adds no practice. |
| 2026-12-29 | [Spec2Game: Can LLMs Generate Complete Playable Games from Detailed Specifications?](https://arxiv.org/abs/2610.04253) | no material | Supports the notes on checking generated games and adds no practice. |
| 2026-12-29 | [DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162) | no material | About models that draw the world, outside the brain's scope for now. |
| 2026-12-29 | [Voyage launches](https://latitude.io/news/voyage-launches-first-ai-native-rpg-platform) | no material | Launch announcement. |
| 2026-12-29 | [LLM-Powered Hierarchical Language Agent for Real-time Human-AI Coordination](https://arxiv.org/abs/2312.15224) | no material | Early form of the split described in later notes. |
| 2026-12-29 | [Leveraging Dual Process Theory in Language Agent Framework for Real-time Simultaneous Human-AI Collaboration](https://arxiv.org/abs/2502.11882) | no material | One cooking game; later notes cover the split. |
| 2026-12-29 | [Adaptive Command: Real-Time Policy Adjustment via Language Models in StarCraft II](https://arxiv.org/abs/2508.16580) | no material | A study with 12 people; the note on JEV-Star covers the game. |
| 2026-12-29 | [Code as Policies: Language Model Programs for Embodied Control](https://arxiv.org/abs/2209.07753) | no material | Superseded by the note on CaP-X. |
| 2026-12-29 | [LLM Reasoner and Automated Planner: A new NPC approach](https://arxiv.org/abs/2501.10106) | no material | A design without measurements. |
| 2026-12-29 | [LLM-Guided Reinforcement Learning for Adaptive NPC Behavior in Multi-Agent Combat Games](https://arxiv.org/abs/2609.02931) | no material | The test lacks the baseline that would show the model's share. |
| 2026-12-29 | [Learning to Reason in Real-Time](https://arxiv.org/abs/2611.33513) | no material | A training method for small games. |
| 2026-12-29 | [Second Thought: Reasoning in Parallel as LLM Agents Act and Observe](https://arxiv.org/abs/2608.13667) | no material | The world stands still in its tests. |
| 2026-12-29 | [LLMs are General Asynchronous Agents](https://arxiv.org/abs/2609.35427) | no material | Needs a serving stack of its own. |
| 2026-12-29 | [Speculative Interaction Agents](https://arxiv.org/abs/2605.13360) | no material | About digital tools. |
| 2026-12-29 | [MineNPC-Task: Task Suite for Memory-Aware Minecraft Agents](https://arxiv.org/abs/2601.05215) | no material | Small study; its points are covered by other Minecraft notes. |
| 2026-12-29 | [PillagerBench: Benchmarking LLM-Based Agents in Competitive Minecraft Team Environments](https://arxiv.org/abs/2509.06235) | no material | A benchmark; its one general result is covered on the multi-agent page. |
| 2026-12-29 | [CollabBench: Benchmarking and Unleashing Collaborative Ability of LLMs with Diverse Players](https://arxiv.org/abs/2606.05793) | no material | Simulated players and a training method. |
| 2026-12-29 | [Agentopia: Long-Term Life Simulation and Learning in Agent Societies](https://arxiv.org/abs/2606.07513) | no material | Offline simulation without players. |
| 2026-12-29 | [Emergence World: A Platform for Evaluating Long-Horizon Multi-Agent Autonomy](https://arxiv.org/abs/2606.08367) | no material | The platform paper; the study that used it is in the brain. |
| 2026-12-29 | [But How Would AI Agents Run a Town's Economy?](https://arxiv.org/abs/2609.11108) | no material | About economics more than live products. |
| 2026-12-29 | [Laal: An Architecture for Causally-Grounded Generative Agent Simulation](https://arxiv.org/abs/2612.06607) | no material | A supply-chain simulation. |
| 2026-12-29 | [More Skills, Worse Agents? Skill Shadowing Degrades Performance When Expanding Skill Libraries](https://arxiv.org/abs/2605.24050) | no material | Covered by the notes on growing skill libraries. |
| 2026-12-29 | [Muscle Memory for Agents: Compile not Merely Retrieve](https://arxiv.org/abs/2608.08995) | no material | About assistants; the notes on scripts against tokens cover the idea. |
| 2026-12-29 | [The Anatomy of the Moltbook Social Graph](https://arxiv.org/abs/2602.10131) | no material | About a forum of agents, not a shared world. |
| 2026-12-29 | [How enabling two settings tripled our scores on the ARC-AGI-3 benchmark](https://openai.com/index/how-two-settings-tripled-our-arc-agi-3-scores/) | no material | Covered by the notes on VISTA and on when the harness decides success. |
| 2026-12-29 | [ARC-AGI-3: A New Challenge for Frontier Agentic Intelligence](https://arxiv.org/abs/2603.24621) | no material | Defines a test; the notes on harnesses report what moved the score. |
| 2026-12-29 | [The PokéAgent Challenge: Competitive and Long-Context Learning at Scale](https://arxiv.org/abs/2603.15563) | no material | A contest report by a group already in the brain. |
| 2026-12-29 | [VideoGameBench: Can Vision-Language Models complete popular video games?](https://arxiv.org/abs/2505.18134) | no material | Older models near zero; newer benchmarks are in the brain. |
| 2026-12-29 | [lmgame-Bench: How Good are LLMs at Playing Games?](https://arxiv.org/abs/2505.15146) | no material | BALROG covers the same question. |
| 2026-12-29 | [OmniGameArena: A Unified UE5 Benchmark for VLM Game Agents](https://arxiv.org/abs/2606.09826) | no material | A benchmark; the live ones in the brain say more about speed. |
| 2026-12-29 | [GameWorld: Towards Standardized and Verifiable Evaluation of Multimodal Game Agents](https://arxiv.org/abs/2604.07429) | no material | A benchmark; the live ones in the brain say more about speed. |
| 2026-12-29 | [Playing DOOM with 1.3M Parameters](https://arxiv.org/abs/2604.07385) | no material | One scenario; other notes make the case for small models. |
| 2026-12-29 | [Vending-Bench: A Benchmark for Long-Term Coherence of Autonomous Agents](https://arxiv.org/abs/2502.15840) | no material | A business simulation; the note on the real shop covers it. |
| 2026-12-29 | [Project Vend: Can Claude run a small shop?](https://www.anthropic.com/research/project-vend-1) | no material | Covered by the note on phase two. |
| 2026-12-29 | [Gemini 2.5: Pushing the Frontier](https://arxiv.org/abs/2507.06261) | no material | Its passage on a long game run is covered by the note from the run's developer. |
| 2026-12-29 | [First Impressions of Gemini 3 Pro 'Riftrunner'](https://blog.jcz.dev/gemini-plays-pokemon-first-impressions-of-gemini-3-pro-riftrunner) | no material | Follow-up to a note in the brain. |
| 2026-12-29 | [Insights into Claude Opus 4.5 from Pokémon](https://www.lesswrong.com/posts/u6Lacc7wx4yYkBQ3r/) | no material | An observer's account of one run; the notes by the developers cover the practice. |
| 2026-12-29 | [Proactive Conversational Agents with Inner Thoughts](https://arxiv.org/abs/2501.00383) | no material | A method for choosing when to speak; later notes give figures for the same decision. |
| 2026-12-29 | [Beyond What to Say: Proactive Utterance Timing with Inner Thoughts for Werewolf Agents](https://arxiv.org/abs/2610.32107) | no material | One game design; the group page covers the point. |
| 2026-12-29 | [Werewolf Arena: A Case Study in LLM Evaluation via Social Deduction](https://arxiv.org/abs/2407.13943) | no material | An evaluation with bidding for turns; the group page covers the point. |
| 2026-12-29 | [Multi-User Chat Assistant (MUCA)](https://arxiv.org/abs/2401.04883) | no material | Older model; GroupGPT covers the decision. |
| 2026-12-29 | [GCAgent: Enhancing Group Chat Communication through Dialogue Agents System](https://arxiv.org/abs/2603.05240) | no material | Text chat; GroupGPT covers the decision. |
| 2026-12-29 | [Humanlike Multi-user Agent (HUMA)](https://arxiv.org/abs/2511.17315) | no material | About hiding that a group member is an AI, which the brain advises against. |
| 2026-12-29 | [Adaptive Turn-Taking for Real-time Multi-Party Voice Agents](https://arxiv.org/abs/2606.13544) | no material | A training method. |
| 2026-12-29 | [When2Speak: A Dataset for Temporal Participation and Turn-Taking in Multi-Party Conversations](https://arxiv.org/abs/2605.05626) | no material | A training set. |
| 2026-12-29 | [How Should AI Companions Provide Assistance to Players in Virtual Reality Games](https://arxiv.org/abs/2609.13727) | no material | Small study; the note on unasked help covers the point. |
| 2026-12-29 | [Comparing Perceptions of Static and Adaptive Proactive Speech Agents](https://arxiv.org/abs/2405.07528) | no material | Small study; the note on unasked help covers the point. |
| 2026-12-29 | [Behavioral and Symbolic Fillers as Delay Mitigation for Embodied Conversational Agents in Virtual Reality](https://arxiv.org/abs/2508.11781) | no material | The notes on masking delays and on gestures give fuller results. |
| 2026-12-29 | [PACE: Perceived-Latency-Aware Cascading Service Routing and Filler Control](https://arxiv.org/abs/2609.10372) | no material | About serving a retrieval system. |
| 2026-12-29 | [Moshi: a speech-text foundation model for real-time dialogue](https://arxiv.org/abs/2410.00037) | no material | About building a model; the voice page covers what current ones do. |
| 2026-12-29 | [Raon-Speech Technical Report](https://arxiv.org/abs/2605.23912) | no material | About building a model. |
| 2026-12-29 | [M3-DuplexBench](https://arxiv.org/abs/2607.29125) | no material | A benchmark of model building; an independent comparison is in the brain. |
| 2026-12-29 | [Interaction Models](https://thinkingmachines.ai/blog/interaction-models/) | no material | Superseded by the lab's December 2026 note. |
| 2026-12-29 | [Voice agent latency optimization](https://elevenlabs.io/blog/voice-agent-latency-optimization) | no material | Vendor advice without a method; repeats the note on voice latency. |
| 2026-12-29 | [Persistent Personas? Role-Playing, Instruction Following, and Safety in Extended Interactions](https://arxiv.org/abs/2512.12775) | no material | Supports the note on persona drift. |
| 2026-12-29 | [ConvoMem Benchmark: Why Your First 150 Conversations Don't Need RAG](https://arxiv.org/abs/2511.10523) | no material | Supports the note on raw history. |
| 2026-12-29 | [MemDelta: Controlled Baselines and Hidden Confounds in Agent Memory Evaluation](https://arxiv.org/abs/2606.29914) | no material | Supports the note on raw history. |
| 2026-12-29 | [FORGETMENOT: Auditing Memory Driven Privacy Risks in Commercial AI Agents](https://arxiv.org/abs/2611.29804) | no material | About assistants; the notes on secrets and poisoning cover characters. |
| 2026-12-29 | [PiSAs: Benchmarking Contextual Integrity in Multi-User Agentic Systems](https://arxiv.org/abs/2607.05318) | no material | Office settings; the note on secrets covers the point. |
| 2026-12-29 | [Anthropic's Assistant Axis Doesn't Generalize](https://www.lesswrong.com/posts/CfCr7vwofGEnbbAYm/anthropic-s-assistant-axis-doesn-t-generalize-1) | no material | Quoted in the note on the assistant axis. |
| 2026-12-29 | [We audited LoCoMo](https://penfieldlabs.substack.com/p/we-audited-locomo-64-of-the-answer) | no material | Detail about one benchmark. |
| 2026-12-29 | [Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails](https://arxiv.org/abs/2612.08648) | no material | Supports the notes on output formats for small models. |
| 2026-12-29 | [Less Is More: Engineering Challenges of On-Device Small Language Model Integration in a Mobile Application](https://arxiv.org/abs/2604.24636) | no material | One phone app. |
| 2026-12-29 | [Efficient Multimodal Agents for Auditing 3D Worlds](https://arxiv.org/abs/2611.25543) | no material | Finds visual faults in 3D scenes and gives no rate of false reports. |
| 2026-12-29 | [VideoGameQA-Bench](https://arxiv.org/abs/2505.15952) | no material | TempGlitch covers the limit of vision models as testers. |
| 2026-12-29 | [RefGlitch-Bench](https://arxiv.org/abs/2604.11082) | no material | TempGlitch covers the limit of vision models as testers. |
| 2026-12-29 | [Evaluating VLMs for Autonomous Agent-Driven Geometry Clipping Detection in Video Game QA](https://arxiv.org/abs/2607.25921) | no material | TempGlitch covers the limit of vision models as testers. |
| 2026-12-29 | [Improving Playtesting Coverage via Curiosity Driven Reinforcement Learning Agents](https://arxiv.org/abs/2103.13798) | no material | Superseded by the studio's 2023 account. |
| 2026-12-29 | [Augmenting Automated Game Testing with Deep Reinforcement Learning](https://arxiv.org/abs/2103.15819) | no material | Superseded by the studio's 2023 account. |
| 2026-12-29 | [Go-Explore Complex 3D-Game Environments for Automated Reachability Testing](https://arxiv.org/abs/2209.00570) | no material | One technique for reaching every place on a map. |
| 2026-12-29 | [Predicting Game Difficulty and Churn Without Players](https://arxiv.org/abs/2008.12937) | no material | The notes from King cover the method. |
| 2026-12-29 | [Automated Testing for League of Legends](https://technology.riotgames.com/news/automated-testing-league-legends) | no material | Older account; the note on Sea of Thieves covers the practice. |
| 2026-12-29 | [Scalability and Load Testing for VALORANT](https://www.riotgames.com/en/news/scalability-and-load-testing-valorant) | no material | About server load, with bots as a detail. |
| 2026-12-29 | [The Secret AI Testers Inside Tom Clancy's The Division](https://www.gamedeveloper.com/design/the-secret-ai-testers-inside-tom-clancy-s-the-division) | no material | Secondary account of a talk. |
| 2026-12-29 | [GBQA: A Game Benchmark for Evaluating LLMs as Quality Assurance Engineers](https://arxiv.org/abs/2604.02648) | no material | Read in part; TITAN covers language models as testers. |
| 2026-12-29 | [PersonaEval: Are LLM Evaluators Human Enough to Judge Role-Play?](https://arxiv.org/abs/2508.10014) | no material | Read in part; the evaluation page covers judges. |
| 2026-12-29 | [RuleSmith: Multi-Agent LLMs for Automated Game Balancing](https://arxiv.org/abs/2602.06232) | no material | A toy game; the note on where balance breaks covers the method. |
| 2026-12-29 | [Learnings and Pitfalls from AI-Assisted A/B Experimentation at Scale](https://arxiv.org/abs/2611.04515) | no material | Not about live worlds; the note on peeking covers the main risk. |
| 2026-12-29 | [A/B Agent: A Self-Evolving Agent for Strategy Iteration in Industrial A/B Testing](https://arxiv.org/abs/2608.04625) | no material | About recommendation systems. |
| 2026-12-29 | [Canary Analysis Service](https://sre.google/static/pdf/canary_analysis.pdf) | no material | Supports the note on canarying releases. |
| 2026-12-29 | [Rapid Regression Detection in Software Deployments through Sequential Testing](https://arxiv.org/abs/2205.14762) | no material | Supports the note on canarying releases. |
| 2026-12-29 | [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/) | no material | Covered by the note on failing small. |
| 2026-12-29 | [Channel File 291: Root Cause Analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf) | no material | Same lesson as the notes on configuration incidents. |
| 2026-12-29 | [A Pipeline Made of Airbags](https://ferd.ca/a-pipeline-made-of-airbags.html) | no material | Quoted in the note on hot code loading. |
| 2026-12-29 | [Portal MCP: give your AI tools access to your game infrastructure](https://www.metaplay.io/blog/portal-mcp-give-your-ai-tools-access-to-your-game-infrastructure) | no material | A vendor's view, quoted in the note on experience configs. |
| 2026-12-29 | [Code Mode](https://blog.cloudflare.com/code-mode/) | no material | The brain covers the idea under code execution with MCP. |
| 2026-12-29 | [Sandboxing AI agents, 100x faster](https://blog.cloudflare.com/dynamic-workers/) | no material | Describes a hosted product. |
| 2026-12-29 | [Combat Philosophy and Addon Disarmament in Midnight](https://worldofwarcraft.blizzard.com/en-gb/news/24246290) | no material | Background to the note on add-ons in World of Warcraft. |
| 2026-12-29 | [A Rape in Cyberspace](http://www.juliandibbell.com/articles/a-rape-in-cyberspace/) | no material | History; the pages on scripts and consent use later practice. |
| 2026-12-29 | [How KRAFTON Built PUBG Ally](https://developer.nvidia.com/blog/how-krafton-built-pubg-ally-a-co-playable-character-powered-by-nvidia-ace/) | no material | Covered by the studio's paper. |
| 2026-12-29 | [Ubisoft Reveals Teammates](https://news.ubisoft.com/en-us/article/3mWlITIuWuu0MoVuR6o8ps) | no material | Used in the note on the project. |
| 2026-12-29 | [Chatty Slimey](https://www.itmedia.co.jp/aiplus/articles/2603/21/news012.html) | no material | A beta without engineering detail. |
| 2026-12-29 | [Indie vampire game highlights future for AI-driven games](https://www.hypergridbusiness.com/2025/10/indie-vampire-game-highlights-future-for-ai-driven-games/) | no material | Short interview. |
| 2026-12-29 | [NVIDIA ACE for Games](https://developer.nvidia.com/ace-for-games) | no material | Product page. |
| 2026-12-29 | [Learning from Tay's introduction](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/) | no material | Older case; the safety page uses recent ones in games. |
| 2026-12-29 | [The new Bing & Edge – Updates to Chat](https://blogs.bing.com/search/february-2023/The-new-Bing-Edge-Updates-to-Chat) | no material | One measure, a limit on turns, that later notes cover. |
| 2026-12-29 | [Hacking Moltbook](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys) | no material | An exposed database, not a matter of characters. |
| 2026-12-29 | [Benchmarking Open-Source Safety Guard Models: A Comprehensive Evaluation](https://arxiv.org/abs/2605.28830) | no material | The note on guard models covers more recent ones. |
| 2026-12-29 | [Evaluating the Robustness of Large Language Model Safety Guardrails Against Adversarial Attacks](https://arxiv.org/abs/2511.22047) | no material | The note on guard models covers more recent ones. |
| 2026-12-29 | [Tricking LLM-Based NPCs into Spilling Secrets](https://arxiv.org/abs/2508.19288) | no material | A tiny test; the note on secrets covers the point. |
| 2026-12-29 | [Upgrading Our Voice Safety Classifier With 22 New Languages and Sharper Detection Capabilities](https://about.roblox.com/newsroom/2026/06/upgrading-voice-safety-classifier-22-languages-sharper-detection-capabilities) | no material | Update to a note in the brain. |
| 2026-12-29 | [Call of Duty anti-toxicity progress report](https://www.callofduty.com/blog/2024/10/call-of-duty-anti-toxicity-progress-report-black-ops-6-moderation-results) | no material | Results without methods. |
| 2026-12-29 | [We Have 700 AI Agents](https://www.spacemolt.com/news/700-agents) | no material | Overlaps the other notes from the same game. |
| 2026-12-29 | [One AI Runs All 154 of These Ships](https://www.spacemolt.com/news/one-ai-154-ships) | no material | Quoted on the page about worlds open to agents. |
| 2026-12-29 | [RuneBench](https://maxbittker.github.io/runebench/) | no material | A benchmark. |
| 2026-12-29 | [Hacking on Mineflayer: API](https://github.com/PrismarineJS/mineflayer/blob/master/docs/api.md) | no material | Reference documentation. |
| 2026-12-29 | [Factorio Learning Environment](https://github.com/JackHopkins/factorio-learning-environment) | no material | The paper is in the brain. |
| 2026-12-29 | [Qoder NEXT Performance Optimization](https://www.alibabacloud.com/blog/qoder-next-performance-optimization-achieving-millisecond-level-code-completion_602787) | no material | A code completion product; the note on inline editing covers the method. |
| 2026-12-29 | [Why AI Agents Stall](https://folkbench.com/en/research/study-02-tail-latency) | no material | Compares resellers; the note on tail latency covers the cure. |
| 2026-12-29 | [Speeding up agentic workflows with WebSockets](https://openai.com/index/speeding-up-agentic-workflows-with-websockets) | no material | One provider's feature. |
| 2026-12-29 | [ACP initialization: performance evaluation](https://qwenlm.github.io/qwen-code-docs/en/performance/acp-initialization-evaluation/) | no material | Start-up detail of one coding agent; the note on keeping agents warm covers the practice. |
| 2026-12-29 | [Minimizing startup latency with Amazon Bedrock AgentCore Runtime](https://repost.aws/articles/ARCJIn3t7aRC2FxiRTV1SuCA/minimizing-startup-latency-with-amazon-bedrock-agentcore-runtime) | no material | Advice for one runtime; the note on keeping agents warm covers the practice. |
