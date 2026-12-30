---
updated: 2026-12-29
---

# Watchlist

Where new material for the brain comes from. The `brain-refresh` skill reads this file.

Last checked: 2026-12-29 for agents in games and live worlds. Everything else: 2026-11-18 (seed on 17 November, then research on agent platforms and durable runtimes).

## Feeds

| Source | Where | Why it is here |
|---|---|---|
| Anthropic engineering blog | https://www.anthropic.com/engineering | All 29 articles ingested at seed. New ones appear a few times a quarter. |
| Addy Osmani | https://x.com/addyosmani | Writes long pieces on verification and review from inside the Claude Code team. |
| Boris Cherny | https://x.com/bcherny | Leads Claude Code. Posts on features and working practice. |
| Theo Browne | https://x.com/theo, https://t3.gg/blog, YouTube "Theo - t3.gg" | Harness and interface vocabulary, and the view from above several harnesses. |
| Dan Shipper and Every Frontier | https://x.com/danshipper, https://frontier.every.to | Experiments with skills and shared company agents. |
| Harrison Chase | https://x.com/hwchase17 | Framing articles on memory, agent architecture and company knowledge. |
| John Suh | https://x.com/john_ssuh | Platform extension points, agent interfaces and company memory. Follow the November blueprint for implementations and measured outcomes. |
| Andrej Karpathy | https://x.com/karpathy | Source of the LLM wiki pattern. Quiet on these topics since July 2026. |
| Google Developers Blog | https://developers.googleblog.com | Harness engineering and behavioural evals. |
| Red Hat Developer | https://developers.redhat.com | A series on `AGENTS.md` and Agent Skills. Part one ingested; later parts cover skill writing and trigger testing. |
| Loams | https://www.loams.dev/blog | Detailed harness teardowns. |
| kepano | https://x.com/kepano | Obsidian as the reading side of agent-written wikis. |
| Garry Tan | https://x.com/garrytan | GBrain, a large personal knowledge system. |
| Tobi Lütke | https://x.com/tobi | How a large engineering organisation standardises agent configuration. |
| Simon Willison | https://simonwillison.net | Names things early (prompt injection, the lethal trifecta) and follows agent security and tooling week by week. |
| Hamel Husain | https://hamel.dev | Eval practice from consulting work: error analysis, judges, annotation. The evals FAQ written with Shreya Shankar is kept current. |
| Drew Breunig | https://www.dbreunig.com | How contexts fail and how to manage them, with pointers to the papers behind each claim. |
| Chip Huyen | https://huyenchip.com/blog | Long, structured essays from her book on AI engineering. |
| Cognition | https://cognition.com/blog | A coding-agent builder's view from outside the labs. |
| Chroma research | https://www.trychroma.com/research | Measured studies of retrieval and long-context behaviour across many models. |
| Claude articles and platform docs | https://claude.com/resources/articles, https://platform.claude.com/docs, https://code.claude.com/docs | Always-on and self-hosted agents, Managed Agents, hosting the Agent SDK. The docs are undated and change without notice. |
| OpenAI developer blog and API docs | https://developers.openai.com/blog, https://developers.openai.com/api/docs, https://openai.com/index | Agents SDK, Agents API, and how OpenAI runs its own agents. Some pages on openai.com refuse automated fetches and have to be read by hand. |
| LangChain blog and docs | https://www.langchain.com/blog, https://docs.langchain.com | Runtime design, fault tolerance, interrupts, proactive agents. |
| Durable execution vendors | https://temporal.io/blog, https://restate.dev/blog, https://www.inngest.com/blog, https://www.dbos.dev/blog, https://hatchet.run/blog | Each argues for its own design and they answer each other, so read them together. All have something to sell. |
| Jack Vanlightly | https://jack-vanlightly.com/blog | Independent analysis of durable execution and of recovery after an agent's mistake. |
| Armin Ronacher and Earendil | https://lucumr.pocoo.org, https://earendil.com/posts | Durable execution on Postgres, the Pi harness, session portability. |
| Cloudflare | https://blog.cloudflare.com, https://developers.cloudflare.com/agents, https://developers.cloudflare.com/changelog | Agents as actors. The changelog carries behaviour changes that the blog does not. |
| Vercel | https://vercel.com/blog, https://vercel.com/kb | Workflow SDK, durable harness adapters, and a guide to what the application still owns. |
| Fly.io, Rivet, E2B | https://fly.io/blog, https://rivet.dev/blog, https://docs.e2b.dev | Where harnesses and sandboxes run: durable machines, actors, snapshots. |
| MCP and A2A | https://blog.modelcontextprotocol.io, https://modelcontextprotocol.io/seps, https://a2a-protocol.org | Protocol revisions that change how state and long-running calls work. |
| Cloud agent runtimes | https://aws.amazon.com/blogs/machine-learning, https://learn.microsoft.com/en-us/azure/foundry, https://developers.googleblog.com | Limits, guarantees and pricing models of hosted runtimes, and customer cases. |
| Engineering blogs of companies that run agents | Stripe (stripe.dev/blog), Ramp (builders.ramp.com), Shopify (shopify.engineering), Spotify (engineering.atspotify.com), Dropbox (dropbox.tech), DoorDash (careersatdoordash.com/blog), Uber (uber.com/blog), Harvey (harvey.ai/blog), Sierra (sierra.ai/blog), Linear (linear.app/now), Notion (notion.com/blog), Atlassian (atlassian.com/blog), GitHub (github.blog), Meta (engineering.fb.com), Cognition (cognition.com/blog), Cursor (cursor.com/blog) | Accounts from teams that run agent platforms in production: the most useful kind of source for the runtime pages. |
| AI Engineer talks | https://ai.engineer | Talks by teams that run agent platforms. Transcripts are rough, so check figures against the slides. |
| IETF WIMSE working group | https://datatracker.ietf.org/wg/wimse/documents/ | Drafts on agent identity. Drafts expire and are replaced. |

For agents in games and live worlds:

| Source | Where | Why it is here |
|---|---|---|
| Game AI Pro | http://www.gameaipro.com | Free chapters on shipped game AI. The last volume is from 2021. |
| GDC Vault, AI and Games Conference, AI and Games | https://gdcvault.com, https://www.aiandgamesconference.com, https://www.aiandgames.com | Where studios tell how it was done. Often video only, so look for slides or a studio's own write-up. |
| arXiv, by game and by lab | https://arxiv.org/list/cs.AI/recent, https://arxiv.org/list/cs.HC/recent | Electronic Arts, King, Riot, Ubisoft, Tencent, NetEase, KRAFTON, Sony and Google DeepMind publish here. Check whether the clock ran during the test. |
| Epic documentation and news | https://dev.epicgames.com/documentation | Fortnite conversations, StateTree, the engine's MCP server. Pages carry an edit date. Changes of model, with speed and error figures, are announced in the [developer forum](https://forums.unrealengine.com/) and not in the documentation. |
| Roblox newsroom, creator docs and developer forum | https://about.roblox.com/newsroom, https://create.roblox.com/docs, https://devforum.roblox.com | Moderation at scale, script capabilities, experience configs, generation during play. |
| Artificial Analysis | https://artificialanalysis.ai | Independent latency and price figures for speech models, decision models and guard models. |
| LiveKit and Twilio blogs | https://livekit.com/blog, https://www.twilio.com/en-us/blog | Turn detection and voice latency. Both sell the tools. |
| Thinking Machines Lab, TypeSafe AI | https://thinkingmachines.ai, https://typesafe.ai | Models that listen while they talk, and small models that only choose. |
| Hidden Door and Latitude | https://www.hiddendoor.co/blog, https://latitude.io | Two studios whose product is a model that narrates. Hidden Door writes about method. |
| Worlds with agents as players | https://www.spacemolt.com/news, https://github.com/Julian-adv/OpenMMO, https://agentickingdoms.com | Field reports on tools, limits, bandwidth and abuse. |
| European Commission on the AI Act | https://digital-strategy.ec.europa.eu | Guidelines and the first enforcement cases on disclosure. |

## Open leads

Things the ingested sources cite or imply that are not in the brain yet.

- GBrain's own documentation. The post gives no detail, and the figures in the seeding brief are unverified.
- Every's article on Headway's internal agent, linked from the Every post.
- The study on auto-generated context files cited by Red Hat (arXiv 2602.11988).
- The Meta-Harness paper cited by Harrison Chase.
- Anthropic's post on how code review works there, cited by Addy Osmani.
- The Agent Skills specification (agentskills.io) and the `AGENTS.md` specification.
- Current Claude Code documentation on instruction files and skills, which changes faster than blog posts.
- Cloudflare's "Code Mode" write-up, cited in the code execution article.
- The work behind the terms in Addy Osmani's essay: cognitive surrender (Shaw and Nave), and Anthropic's research on the paradox of supervision.
- Drew Breunig's earlier post "How Long Contexts Fail", where the four context failure modes are argued.
- The two papers behind the tool-count figures, "RAG MCP" and "Less is More", cited by Drew Breunig.
- The paper of six design patterns against prompt injection and Google DeepMind's CaMeL, both cited by Simon Willison.
- The rest of Hamel Husain and Shreya Shankar's evals FAQ. Only its entry on error analysis is in the brain.
- Hamel Husain's longer pieces on judges, "Creating a LLM-as-a-Judge That Drives Business Results" and "Your AI Product Needs Evals", and the paper behind criteria drift, "Who Validates the Validators?" by Shankar and others.
- A re-run of Chroma's context rot tests on models released after July 2025. The code is public.

Found during the research on agent platforms and durable runtimes (18 November 2026) and not read in full:

- OpenAI, "Unlocking the Codex harness: how we built the App Server" and "Inside OpenAI's in-house data agent". The site refused automated fetches.
- Coinbase's post on its agent platform, Mux. The site refused automated fetches.
- AI Engineer CODE 2026 talks: "Agentic SDLC at Uber", Warp on its Oz cloud agent platform, and Ramp on its internal agent.
- Spotify's series on its background coding agent, parts 2 and 4. Parts 1 and 3 are ingested.
- Follow-up posts that Ramp and DoorDash may publish on their platforms.
- Talks from Temporal's Replay 2026 by companies that run agents on it. No transcripts were found.
- Trigger.dev's documentation on its AI Agents SDK, which freezes an idle run instead of replaying it. A fifth mechanism for [durable execution](concepts/durable-execution.md), if it holds up.
- Vercel, "The best workflow engine is a programming language" (August 2026).
- Cloudflare: "Your agent needs a computer, not a container" (August 2026), "Building durable agents with Durable Objects", and the Agents documentation on durable execution.
- AWS, "Building ambient agents with Amazon Bedrock AgentCore" (October 2026), and its general guidance on multi-tenant agents beyond the one customer case ingested.
- Google's documentation for its agent runtime and sessions.
- Restate's customer story on Replit. Undated when checked, so not ingested.
- First-hand incident accounts: Alexey Grigorev, "How I Dropped Our Production Database and Now Pay 10% More for AWS" (March 2026), and Lan Tian, "AI Agent Bankrupted Their Operator While Trying to Scan DN42".
- Birgitta Böckeler, "Harness engineering for coding agent users" (martinfowler.com, April 2026): the builder's harness against the user's. For the [harness](concepts/harness.md) page.
- arXiv 2609.00006, "Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents", a source-code study. Check its date before ingesting.
- Armin Ronacher, "Agent design is still hard" (November 2025). Not about the runtime: for the harness and context pages.
- Steve Yegge's write-ups of Gas Town: disposable agents with durable work state.
- LangChain's 2025 writing on ambient agents, the background to its November 2026 article on proactive agents.
- MCP: enterprise-managed authorization, and the roadmap after the 2026-07-28 revision.
- OpenTelemetry's GenAI semantic conventions for agents, and anything on tracing a run across pauses and resumes.
- The IETF drafts that Uber says it tracks for agent authentication.

Found during the research on agents in games and live worlds (29 December 2026).

Talks known only from an abstract, a report or slides:

- GDC: "Behavior is Brittle" and "AI Arborist" (2017), Electronic Arts on Battlefield V test bots, automated testing in The Division (both 2019), Final Fantasy VII Remake quality assurance (2021), "Growing an AI Director into a Full Adventure Director" (2025), "Learning to Move" on ARC Raiders, and Tencent and the University of Bristol on speaking characters (2026).
- [Hierarchical dynamic pathfinding for large voxel worlds](https://gdcvault.com/play/1025151/Hierarchical-Dynamic-Pathfinding-for-Large) (GDC 2018), the closest lead on path search in block worlds.
- [Dimensional Double Shift session](https://www.aiandgamesconference.com/schedule/from-multiplayer-to-single-player-shipping-generative-ai-temps-in-dimensional-double-shift/) (October 2026): says that a stale view of the world hurts more than latency. The game ships in 2027.
- "AI Commander Mode" in Honor of Kings: a customer page that could not be read.

Papers read in part or by abstract:

- [State World Models](https://arxiv.org/abs/2610.26811): code runs the rules and a model draws the picture.
- [Structured knowledge trees for a detective game](https://arxiv.org/abs/2609.23043): fewer false clues from a model narrator, with a user study.
- [SharedKV-BT](https://arxiv.org/abs/2610.07327): a menu of options for each node of a behaviour tree. [LAGEN](https://arxiv.org/abs/2612.08038): latency as part of the test. [PlanFence](https://arxiv.org/abs/2609.03340): plans that went stale.
- [Human-like goalkeeping](https://arxiv.org/abs/2510.23216) and [human-like bots for tactical shooters](https://arxiv.org/abs/2501.00078): details and timings behind learned bots.
- [Script2Play](https://arxiv.org/abs/2611.11136): scripts as teachers for a generated game's bots.
- [When AI Deceives](https://arxiv.org/abs/2606.27689): what players say in reviews when they notice a deceiving character.
- [Worth the wait?](https://arxiv.org/abs/2611.33050): how waiting and streaming change the judgement of an answer.
- [Real AI agents with fake memories](https://arxiv.org/abs/2503.16248): false memories planted in agents that move money.
- [Bandits in Prod](https://arxiv.org/abs/2609.01335): choosing an agent's settings on live traffic.
- [AI Native Games: a survey and roadmap](https://arxiv.org/abs/2607.00527), and a study of open against hidden balancing between unequal players ([CHI 2014](https://doi.org/10.1145/2556288.2556963)).
- Electronic Arts' paper on dynamic difficulty (WWW 2017). No readable copy was used.
- The paper behind BotPrize 2026, and the study of players replaced by a model of themselves (CHI 2020).

Posts, documentation and cases:

- OpenAI, [Expanding on what we missed with sycophancy](https://openai.com/index/expanding-on-sycophancy/) (May 2025): release gates for behaviour that no eval had caught. For the eval pages.
- Law and companion characters in games: [a review of US law for studios](https://journals.law.harvard.edu/jsel/2026/08/ai-companion-legislation-in-the-united-states-what-it-means-for-the-video-game-industry/) (August 2026) and [a table of state laws](https://astraea.law/insights/ai-companion-chatbot-laws-by-state). Both age within months.
- Figma, [An update on plugin security](https://www.figma.com/blog/an-update-on-plugin-security/) (October 2019): swapping the sandbox under third-party code that is already in use.
- [Real-Time World Crafting](https://arxiv.org/abs/2510.16952): players make spells in a safe small language.
- Mantella, [Real-time NPCs](https://art-from-the-machine.github.io/Mantella/pages/real_time_npcs.html): settings that make a popular speaking mod quick, such as transcribing while the player still talks.
- Commentators and cameras: Rocket League's director mode, the automatic director in CS:GO, Unity's CineCast, [Proact-VL](https://arxiv.org/abs/2603.03447). Nothing on this was read in full.
- Not looked at: NVIDIA's ACE Game Agent SDK, SkyrimNET, the advisor in Total War: PHARAOH, the StarfallEx MCP server.

## Gaps to fill

From the end of [overview.md](overview.md): guidance from labs other than Anthropic, fine-tuning, multimodal products, pricing, and product design for AI features.

Added after a design review on 17 November 2026. For each, look first for a primary source from a team that runs it in production:

- Serving many customers: the brain has one production case of keeping tenants apart. Still missing: data residency, noisy neighbours, and limits per customer beyond a spend cap.
- Model gateways: routing, fallback to another model, and evals that cover the fallback.
- Agents that operate an application's interface: browser and computer use, and tools a page declares for the agent.
- Figures for the same practices measured on models from other labs.

Added after the research on agents in games and live worlds on 29 December 2026. No published answer was found to any of these:

- A model as director of a live session, measured against a rule-based director.
- A model that tunes a live game's rules in production, with the results.
- Free code written by a model and run in a large public world, with an account of what went wrong.
- Several bots and several people measured together in one running world, by text or by voice.
- One character followed with real players over months: cost, drift and whether people come back.
- First-token times from a shipped game, and a model in the browser measured while a game is drawing.
- Postmortems by the studios themselves on speaking characters that failed in public.

Added after the research on agent platforms and durable runtimes on 18 November 2026:

- Failure rates and cost per run of background agents. Companies publish adoption figures.
- How reliably a model resolves a tool call whose outcome is unknown after a crash.
- Approvals that go stale while they wait.
- Tracing and debugging a run across pauses, resumes and machines.
- Calls between agents (A2A) as run by a team in production, beyond passing identity.
- Failure and throughput figures for durable agent runs from a team that does not sell an engine.

Linked from Harrison Chase's article on the knowledge factory (21 November 2026) and not read:

- LangChain's posts on its internal go-to-market agent, its content studio agent, and the components of its company harness. They may hold the practice and figures the article lacks.
- LangChain's post introducing Context Hub, and the Open Knowledge Format (OKF) repository, named as a candidate format for knowledge that is not a procedure.
- Any account of a curator agent in production that says how often it writes something wrong, and whether a person approves its updates.

These leads follow from Suh's platform blueprint. [Suh, Nov 2026](sources/2026-11-22-suh-agent-platform-2027.md)

- Production evidence for editable harness hooks and tenant-defined listeners and workflows, including isolation, recovery and upgrade behaviour.
- Comparative outcomes for a conversation view, a session view and an approval inbox, and maintenance costs for apps customized by agents.
- *Formalizing Fermat's Last Theorem*, to check the tool-set example and Suh's inference about bespoke agent definitions.
- Memory correctness under concurrent writers, conflicting evidence and access scopes for the proposed log/current-state layout.
