# Log

Append-only, newest at the bottom. Every entry starts with `## [YYYY-MM-DD] operation | title`, so `grep "^## \[" log.md | tail` shows recent activity. Operations: `init`, `ingest`, `lint`, `refresh`, `edit`.

Entries are written by `python3 tools/lint.py --sync --log "operation | title"`, which lists the files changed since the last commit. Add a line of explanation under an entry by hand when the title is not enough.

## [2026-11-17] init | Repository created

Structure, schema (`AGENTS.md`), four skills (`brain-consult`, `brain-ingest`, `brain-lint`, `brain-refresh`) and `tools/lint.py`.

## [2026-11-17] ingest | Seed: 50 sources

- 29 Anthropic engineering articles, September 2024 to November 2026: every article listed on anthropic.com/engineering on this date.
- 6 other articles: Red Hat, Google, Loams, t3.gg, Every Frontier, and Karpathy's idea file.
- 4 X articles (Osmani twice, Chase twice), 10 X posts, 1 video.
- Read levels: 48 full, 2 partial (the GBrain post and the Every post, where only the post text was read).
- How they were read: web articles through a fetch tool by reader agents, two passes each. X posts, X articles and the video transcript in a browser.
- Compiled from them: 20 concept pages, 3 playbooks, the glossary and the overview.

## [2026-11-17] lint | Seed check

- `tools/lint.py --sync` passes with no errors and no warnings. It checks, among other things, that every figure on a cited line appears in a source note that line cites.
- Spot check against originals: 33 claims from five Anthropic notes (infrastructure noise, agent memory, auto mode, containment, demystifying evals) were re-checked against the articles. 31 confirmed and one was a badly worded check. One was overstated and has been corrected: the containment note said all three pre-trust bugs were settings-file hooks, where the article says only the most direct one was.
- Not checked against originals: the other 28 article notes beyond the readers' own two passes.

## [2026-11-17] edit | Changes after the first review of a whole design

An agent used the brain to review a product design end to end and reported what made the brain hard to use. These edits answer that report. Nothing about the design itself is recorded here.

- `brain-consult`: a procedure for reviewing a whole design by walking a playbook, with a verdict of aligned, gap or silent for each step. It also says where each kind of give-back goes, asks for the brain's version in answers that will be kept, and says how to use the brain when it is not on the machine. `brain-root.sh` reads `AIE_BRAIN` and fails with instructions when it finds no brain.
- `index.md`: a "By decision" section, from a question to the pages that answer it, split into building a product and setting up coding agents.
- `concepts/retrieval.md`, `concepts/context-engineering.md`: the 2024 advice to put a small corpus whole into a cached prompt and the 2025 and 2026 advice to load on demand now stand side by side, followed by this brain's reading of when each applies.
- Whose models a figure comes from: a rule in `AGENTS.md`, applied to lines on `concepts/memory.md`, `concepts/tool-design.md`, `concepts/retrieval.md`, `concepts/multi-agent-systems.md` and `concepts/sandboxing-and-permissions.md`, and said once for the whole brain in `overview.md`.
- `tools/lint.py --ages`: for each concept page and playbook, how many cited lines rest only on sources older than a year, with the oldest and newest source date. `brain-lint` and `brain-refresh` now use it.
- `overview.md`, `watchlist.md`: four gaps the review exposed: durable execution, serving many customers, model gateways, and agents that operate an application's interface.
- `AGENTS.md`: nothing from a private project goes into this repository.
- `README.md`: reviewing a design, using the brain without installing it, citing the version read.
- Considered and left out: a folder for filed answers. Most answers are about a private project, and the general part of an answer already has a home: a concept page, a playbook, or the lists of gaps.

## [2026-11-17] lint | After the edit

- `tools/lint.py --sync` passes with no errors and no warnings. It moved one backlink: the contextual retrieval note is now also used by the context engineering page.
- `--ages` at its default of 365 days: 81 of 384 cited lines rest only on sources older than a year. Tool design (11 of 16 lines) and context engineering (10 of 17) lean on old sources the most.
- The figures on the edited lines were confirmed in their source notes. They were not checked again against the original articles.

## [2026-11-17] edit | Freshness lint, log command, ledger, decision table, installable consult skill

- AGENTS.md
- README.md
- considered.md
- index.md
- .agents/skills/brain-consult/SKILL.md
- .agents/skills/brain-consult/brain-root.sh
- .agents/skills/brain-ingest/SKILL.md
- .agents/skills/brain-ingest/concept-template.md
- .agents/skills/brain-lint/SKILL.md
- .agents/skills/brain-refresh/SKILL.md
- concepts/ (20 files)
- playbooks/building-an-agent-product.md
- playbooks/reviewing-agent-work.md
- playbooks/setting-up-a-repo-for-coding-agents.md
- tools/lint.py

Built in parallel with the edit above, from the same starting point, and merged with it afterwards. Where both had built the same thing, the names already published were kept: the `AIE_BRAIN` variable, the "By decision" section of `index.md` (it took over the rows of this change's decision table), and `--ages` with `--old-days` in the lint. `--old-days` now also sets the age at which a concept page whose newest source is old raises a warning.

## [2026-11-17] edit | Install in one line, MIT licence, social preview image

- LICENSE
- README.md
- .agents/skills/brain-consult/SKILL.md
- .agents/skills/brain-consult/brain-root.sh
- .github/social-preview.html
- .github/social-preview.png
- tools/lint.py

The README now opens with the install: `git clone` into `~/.aie-brain` plus one line for `AGENTS.md`, then `npx skills add mishaevoma/aie-brain`. `brain-root.sh` clones the brain on first use, into `~/.aie-brain` or into `AIE_BRAIN`, and brings that copy up to date at most once a day. Files use the repository's new name, `aie-brain`.

- Checked: the script in a throwaway home under three shells (33 checks), and one first use by a fresh agent that had only the installed skill folder. Its remarks on wording went into `SKILL.md`.
- Not checked: `npx skills add` itself was not run. The skill folder was compared with the installer's own rules instead.

## [2026-11-17] ingest | Nine sources from outside Anthropic

- README.md
- glossary.md
- index.md
- overview.md
- watchlist.md
- concepts/ (15 files)
- playbooks/building-an-agent-product.md
- sources/ (9 files)

- The notes: Chip Huyen on agents (January 2025), 12-factor agents (March 2025), Hamel Husain's field guide (March 2025) and the FAQ entry on error analysis he wrote with Shreya Shankar (June 2025), Cognition against multi-agent designs (June 2025), Simon Willison on the lethal trifecta and on the term context engineering (June 2025), Drew Breunig on fixing a context (June 2025), and Chroma's context rot report (July 2025).
- How they were read: all nine in full, from saved copies of the pages. Five by the maintaining agent. Four long ones by reader agents with a second pass over every figure, after which the maintaining agent checked a sample of each note's figures against the saved text. Charts were not visible in the saved copies, so the Chroma note gives directions and the few rates stated in prose.
- Disagreements now recorded side by side: one agent or several (`concepts/multi-agent-systems.md`), adopt a harness or own the loop (`concepts/harness.md`), fix eval criteria first or let them emerge (`concepts/eval-validity.md`), where evals start and what a grader returns (`concepts/evals.md`), what counts as an agent (`concepts/agents-and-workflows.md`), and a small corpus sent whole against selection (`concepts/retrieval.md`).
- One new page, `concepts/error-analysis.md`, since the idea has a name and two notes behind it and would have overgrown the evals page. `concepts/evals.md` moved from `settled` to `evolving`. "An existing harness before your own" left the list of what the sources agree on in `overview.md` and became a live debate.
- Anthropic now accounts for 29 of 59 sources. All nine additions are older than a year, so `--ages` went from 81 of 384 cited lines resting only on old sources to 148 of 454.

## [2026-11-18] ingest | Agent platforms and durable runtimes (79 sources)

- considered.md
- glossary.md
- index.md
- overview.md
- watchlist.md
- concepts/ (16 files)
- playbooks/building-an-agent-product.md
- sources/ (80 files)

Research into how agents run in production, as of November 2026: durable execution, agent platforms, managed runtimes, background agents, identity and tenancy. About 600 pages were captured in six discovery passes; 79 became source notes and 49 went to `considered.md` with a reason. 78 notes rest on a full reading of the source, most of them from a saved capture, and one on part of a specification. 52 were drafted by subagents and checked by the session that wrote this entry, and a script compared each note's figures, date and authors with the capture and looked for copied runs of nine or more words. Six reviewers then checked every cited line of the new and edited pages against its notes, and their 87 findings were applied: mostly figures without the company they were measured at, dropped qualifiers, and two vendors' advice merged into one. Undated documentation is dated by the day it was read, 17 November 2026, and says so under Caveats.

- New concept pages: agent platforms, durable execution, side effects and approvals, managed agent runtimes, background agents, agent identity and tenancy.
- Edited: harness, agents and workflows, verification, long-running agents, running agents in production, permissions and sandboxing, multi-agent systems, human judgment, MCP, memory. The product playbook gains a step, "Decide where it runs".
- `overview.md`: a sixth layer for the agent platform, two items of consensus, three live debates, additions to the timeline, and a revised list of gaps. `glossary.md`: 37 terms. `watchlist.md`: feeds, open leads and gaps for this area.
- Left open: eleven concept pages are over the guide of about 600 words, the longest about 810.

## [2026-11-18] edit | Launch a sourced project review from a URL or an installed skill

- AGENTS.md
- README.md
- index.md
- .agents/skills/brain-consult/SKILL.md
- .agents/skills/brain-consult/brain-root.sh
- .agents/skills/brain-consult/references/project-review.md
- site/agentfiles.py

## [2026-11-18] edit | Check the public review entry point before merge

- README.md
- .github/workflows/lint.yml
- site/test_review_publication.py

## [2026-11-18] edit | Show the first review and put the change beside its check

- README.md
- .agents/skills/brain-consult/references/project-review.md

## [2026-11-19] edit | Project review shows what to upgrade, with an eval suite

- AGENTS.md
- README.md
- index.md
- .agents/skills/brain-consult/SKILL.md
- .agents/skills/brain-consult/references/project-review.md
- .github/review-demo.gif
- evals/ (120 files)
- playbooks/upgrading-an-agent-app.md
- site/agentfiles.py
- site/quartz.config.yaml
- site/test_review_publication.py
- tools/lint.py

## [2026-11-19] edit | Scorecard from the published review, with the README example and GIF from that run

- README.md
- .github/review-demo.gif
- evals/ (32 files)

## [2026-11-19] edit | Demo GIF shows three real upgrades, with a memory fixture behind the third

- README.md
- .github/review-demo.gif
- evals/ (11 files)

## [2026-11-19] edit | Demo GIF names the primitive and the gist of each upgrade

- README.md
- .github/review-demo.gif
- evals/README.md
- evals/demo/demo.html
- evals/demo/make_gif.py
- evals/demo/showcases.json

## [2026-11-19] edit | Drop the review demo GIF

- README.md
- .github/review-demo.gif
- evals/README.md
- evals/demo/demo.html
- evals/demo/make_gif.py
- evals/demo/showcases.json

## [2026-11-19] edit | README shows the concept graph as a dependency wheel

- README.md
- .github/knowledge-graph.gif
- evals/README.md
- site/graph_gif.html
- site/graph_gif.py

## [2026-11-22] ingest | How to build a knowledge factory

- glossary.md
- index.md
- overview.md
- watchlist.md
- .github/knowledge-graph.gif
- concepts/compounding.md
- concepts/context-layer.md
- concepts/knowledge-factory.md
- concepts/llm-wiki.md
- concepts/memory.md
- concepts/retrieval.md
- concepts/skills.md
- sources/ (9 files)

## [2026-11-22] edit | Link directly to original sources from GitHub Pages

- index.md
- site/agentfiles.py
- site/quartz.config.yaml
- tools/lint.py

## [2026-11-22] ingest | Agent platform of 2027

- glossary.md
- index.md
- overview.md
- watchlist.md
- concepts/ (11 files)
- playbooks/building-an-agent-product.md
- sources/2025-03-30-humanlayer-12-factor-agents.md
- sources/2026-04-07-harvey-building-spectre.md
- sources/2026-07-27-rivet-harness-outside-the-sandbox.md
- sources/2026-11-12-openai-securing-persistent-agents.md
- sources/2026-11-17-langchain-proactive-agents.md
- sources/2026-11-22-suh-agent-platform-2027.md

## [2026-12-29] ingest | Worlds open to agents (9 sources)

- glossary.md
- index.md
- concepts/production-operations.md
- concepts/tool-design.md
- concepts/worlds-open-to-agents.md
- sources/ (9 files)

First batch of a larger ingest on bots, characters and agents in real-time games and shared worlds. How the batches are made: one reader agent per area gathers and reads the originals, a second pass checks each note against a saved copy of its original, figure by figure, before it goes in.

- New page: worlds open to agents. Two notes rest on our own translation from Korean.
- Recorded side by side: whether an agent in a shared world should be marked as one (Lichess and Agentic Kingdoms mark, OpenMMO refuses to).

## [2026-12-29] ingest | Agents in real time and embodied control (28 sources)

- glossary.md
- index.md
- concepts/embodied-control.md
- concepts/real-time-agents.md
- sources/ (28 files)

Second batch on agents in live worlds. All but four notes rest on a full reading of the original; the exceptions are marked partial.

- New pages: agents in real time, and embodied control.
- Recorded side by side: whether faster inference closes the gap between paused and live tests, when a language model should be in the loop at all, and whether a planner above the fast layer pays.
- The table of five speeds and the two closing recommendations are this brain's synthesis and are labelled so.

## [2026-12-29] ingest | Classical and learned game AI (25 sources)

- glossary.md
- index.md
- concepts/bot-movement-and-sensing.md
- concepts/classical-game-ai.md
- concepts/learned-game-agents.md
- sources/ (27 files)

Third batch: hand-built and trained game bots.

- New pages: classical game AI, bot movement and sensing, learned game agents.
- Recorded side by side: fixed order against scores, whether a planner is worth it, adding up steering forces or scoring directions, self-play against people, training in the real game or a fast copy, and whether players are told that an opponent is a bot.
- Conference talks were read as chapters, slides or developer posts. No recording could be watched, so talks that exist only as video are not cited.

## [2026-12-29] ingest | Directors and game masters (16 sources)

- glossary.md
- index.md
- concepts/ai-directors.md
- concepts/classical-game-ai.md
- sources/ (26 files)

Fourth batch: who arranges a live session.

- New page: directors and game masters. Ten source notes from earlier batches were tightened or corrected after their researchers re-checked them, and two lines on the classical game AI page now say how often shipped games choose and that a win-rate gap was not significant.
- Recorded side by side: hiding or announcing help, changing pace or strength, and the missing comparison between a model and a rule-based director.
- One talk was read only from its session page and a university record and is marked summary-only.

## [2026-12-29] ingest | Scripts in a live world (13 sources)

- glossary.md
- index.md
- concepts/live-world-scripting.md
- concepts/sandboxing-and-permissions.md
- sources/ (13 files)

Fifth batch: code that players or agents run inside a shared world.

- New page: scripts in a live world. The page on permissions and sandboxing now covers generated code inside a running product and links to it.
- Recorded side by side: failing, pausing or ending a script at its limit; whether the person, the world's owner or the developer decides about a person's body; whether a model may write free code in public.
- Three notes were read in part: release notes and sandbox files of one project, limit files of another, and the staff posts on a long page of interface changes. One reference site refuses automated reading, so its public documentation was used instead.

## [2026-12-29] ingest | Live parameters (10 sources)

- glossary.md
- index.md
- concepts/ai-directors.md
- concepts/live-parameters.md
- concepts/live-world-scripting.md
- concepts/production-operations.md
- sources/ (11 files)
- Sixth batch: values and rules that change while people are inside the product. Eight notes were drafted by research agents and checked against the originals here; two were written here.
- New page: Live parameters. It joins release engineering (configuration at Facebook, canaries at Google, three outages) with games (settings on a platform, a rule-changing fighting game, a rollback guide, a balance search).
- Recorded side by side: swapping code live or restarting, by one author nine years apart; blocking a bad change or notifying its owner; whether an agent may publish a setting.
- Not found: a published case of a language model that tunes a live game's rules in production. The guard against peeking was tested on simulated experiments only.

## [2026-12-29] ingest | Evaluating bots, and bots as testers (13 sources)

- glossary.md
- index.md
- concepts/bot-evaluation.md
- concepts/eval-validity.md
- concepts/evals.md
- concepts/real-time-agents.md
- concepts/verification.md
- sources/ (14 files)
- Seventh batch: how to judge a bot in a live world, and how to use bots to test one. Twelve notes were drafted by research agents and checked against the papers here; the narrator benchmark was read and written here.
- New page: Evaluating bots, and bots as testers. Extended: Verification (state injection, actor tests, one paid run saved as a script), Trusting eval numbers (a paused clock, a report that becomes the goal), Evals (bots need separate questions).
- Recorded side by side: 30% against at most 10.7% false reports from language-model testers; a copying bot used on 1,000 levels against a later study of where it differs from players; machines or people as bug finders.
- The studio account of automated testing was read from slides and speaker notes, not from the recording. No study found covers bots and several people together in one running world.

## [2026-12-29] ingest | Voice agents and talking in a group (18 sources)

- glossary.md
- index.md
- concepts/bot-evaluation.md
- concepts/group-conversation.md
- concepts/real-time-agents.md
- concepts/voice-agents.md
- sources/ (19 files)
- Eighth batch: talking by voice, and talking where several people and agents are present. Ten notes were drafted by research agents and checked against the originals; eight were read and written here.
- New pages: Voice agents (one person and one agent) and Talking in a group (several of each, and commentary on events).
- Recorded side by side: whether speed decides which agent people prefer; whether a speech model will absorb turn timing; whether prompted models talk too much or too little, which depends on who labelled the examples; when unasked remarks are welcome.
- Two figures on the speech model comparison, a median and a rank correlation, are this brain's calculation from the published table. The 2009 study of turn timing in ten languages is known only through a later paper.
- Not found: a measurement of several agents and several people who talk by voice in one running world.

## [2026-12-29] ingest | Characters that remember, and teams of agents in one world (20 sources)

- glossary.md
- index.md
- concepts/memory.md
- concepts/multi-agent-systems.md
- concepts/persistent-characters.md
- concepts/sandboxing-and-permissions.md
- concepts/tool-design.md
- concepts/worlds-open-to-agents.md
- sources/ (21 files)
- Ninth batch: memory, personality and running cost of characters, and several agents in one running world. Fourteen notes were drafted by research agents and checked against the originals; six were read and written here (a shipped memory system, finding against applying a memory, leaked secrets, planted memories, memory by scope, townspeople on one computer).
- New page: Characters that remember. Extended: Memory (re-read in full; a sentence saying that every figure came from Anthropic's models was narrowed, because it no longer holds), Multi-agent systems, Tool design, Permissions and sandboxing, Worlds open to agents.
- Recorded side by side: written memories against the raw log; whether reflection earns its cost; whether topic or length makes a persona fade.
- The cost table on the new page mixes units (hour of real time, simulated hour, one match), because no source gives a common one. One source is a sworn court filing.
- Not found: a study that follows real players and one character over months.

## [2026-12-29] ingest | Showing a world to a model, and lessons of long games (13 sources)

- glossary.md
- index.md
- concepts/ (9 files)
- sources/ (17 files)
- Tenth batch: how a language model sees a running world, and what agents that played long games taught about context, notes and tools. Seven notes were drafted by research agents and checked; six were read and written here (forms of state in small models, scene graphs, labels against coordinates, measured and guessed facts, context policy, a vendor's harness patterns).
- New page: Showing a world to a model. Extended after a full re-read: Long-running agents (a section of lessons from games) and Harness (how much it matters in unknown games). Also extended: Skills (libraries that an agent writes itself), Memory, Tool design.
- Recorded side by side: whether a picture helps or hurts, which changed between the models of 2024 and 2026; whether state must come from the engine; whether scheduled context resets are needed.
- Two papers claim more than their own runs show, and the notes say so: the study of measured facts (59.4 to 63.5 in full runs) and the scene-graph paper, whose text and table give different savings.
- Not found: a comparison of text, state and pictures in a 3D world that keeps running, other than one shooter.

## [2026-12-29] ingest | Bots as fair opponents and trusted companions (8 sources)

- glossary.md
- index.md
- concepts/believable-bots.md
- concepts/bot-evaluation.md
- concepts/classical-game-ai.md
- concepts/learned-game-agents.md
- concepts/persistent-characters.md
- sources/ (13 files)
- Eleventh batch: bots that people play against or beside. Six notes were drafted by research agents and checked; two were written here (a publisher's test of skill matching and a studio's test of bots as fill).
- New page: Bots as opponents and companions. It draws on earlier notes as well (trained fighting-game agents, movement judged as human, a model choosing skills, bot accounts on a chess site, telling players about adaptation).
- Recorded side by side: whether people must be told, with one studio that hid its bots and a court case over hidden ones; whether a companion may be moved unseen.
- The court opinion was read in full; the jury verdict, the July 2026 order and the appeal are known from later reports. One companion talk is known only through two press reports.
- Not found: a study of a companion shared by several players, and any evidence that announcing bots in a rivalry changes who stays.

## [2026-12-29] ingest | Characters that talk to strangers, and the guardrails that held (14 sources)

- glossary.md
- index.md
- concepts/ (12 files)
- sources/ (15 files)
- Twelfth batch: speaking characters in public, their failures and their guardrails. Nine notes were drafted by research agents and checked against the originals; five were written here (a show that lost its filter in a fallback, quest characters talked into paying out, a platform's own chat classifier, a test of 20 guard models, a study of manipulative goodbyes).
- New page: Characters that talk to strangers. It has a table of what held and what did not, with a figure where one was published.
- Extended: agent identity (account ID over display name), multi-agent systems (a boss on the same model), agents in real time (one owner per object), showing a world to a model (descriptions as content), embodied control (promises tied to abilities), directors (examples instead of an empty box), talking in a group (an endless exchange).
- Recorded side by side: ready-made guard models on public sets and on one platform's chat; narrow tasks against open chat; two explanations of the show's failure.
- The EU guidelines were checked against the Official Journal text. Rules for minors in US states, the UK and China were read about but not ingested, because they change by the month; see considered.md.
- Not found: published rates for small action menus, for human moderators of AI characters or for kill switches, and a postmortem from any studio.

## [2026-12-29] ingest | Slow models as builders and coaches, replanning, and a closed agent-only game (4 sources)

- index.md
- concepts/believable-bots.md
- concepts/embodied-control.md
- concepts/eval-validity.md
- concepts/learned-game-agents.md
- concepts/real-time-agents.md
- concepts/worlds-open-to-agents.md
- sources/2026-08-03-you-syncplan-replan-on-invalid.md
- sources/2026-09-30-brooks-psecs-postmortem.md
- sources/2026-10-14-pan-world-wont-wait.md
- sources/2026-10-24-ma-build-dont-play.md
- sources/2026-11-12-commission-article-50-guidelines.md
- Thirteenth batch: a long plan that is rewritten when it breaks, a strong model that coaches a fast one between games, agents that build a game bot instead of playing, and the postmortem of a game played only through agents. Two notes were drafted by research agents and checked; two were written here from the papers.
- Extended: agents in real time, embodied control, learned game agents, trusting eval numbers, worlds open to agents, bots as opponents and companions.
- The EU disclosure duty now stands next to the two older disagreements about marking agents and telling players.
- Three papers on language-model directors were checked by abstract. None compares a model director with a rule-based one, so that sentence on the directors page stands.

## [2026-12-29] edit | Playbook for building bots for a live world

- index.md
- playbooks/building-bots-for-a-live-world.md
- New playbook built from the concept pages on agents in games and live worlds: ten decisions in order, from what the bot is for to how it is measured, and a list of what nobody has shown yet.
- Every cited line was compared with its source note before the commit. The order of the steps is this brain's reading, and the page says so.

## [2026-12-29] ingest | Running characters and a repair agent in live worlds, and keeping agents warm (3 sources)

- index.md
- concepts/ (9 files)
- playbooks/building-an-agent-product.md
- playbooks/building-bots-for-a-live-world.md
- sources/ (11 files)
- Fourteenth batch: a live world's own characters and how their model calls are queued, a repair agent that reads hostile player reports, and what a cold agent process costs. All three were read in full; the first is a Korean document in our own translation.
- Extended: agents in real time, embodied control, talking in a group, characters that remember, scripts in a live world, background agents, and the playbook for live worlds.
- Also extended from sources already in the brain: side effects (rehearsed plans that go stale, timed effects, undo in a shared world), context engineering (order of the prompt, state as sentences, the price of dropping history), agents and workflows (code that runs all the time and calls the model on events).

## [2026-12-29] edit | Overview, watchlist and considered list for agents in games and live worlds

- considered.md
- overview.md
- watchlist.md
- Overview: a section on products that keep running while the model thinks, four more points of agreement, four live debates, a short history of agents in games, recounted gaps.
- Watchlist: feeds for this area, talks and papers that could not be read in full, and seven questions without a published answer.
- Considered: 163 sources that were opened during the research and left out, each with the reason.

## [2026-12-29] edit | Corrections to the pages on games and live worlds after an independent review

- glossary.md
- index.md
- overview.md
- concepts/ (29 files)
- playbooks/building-bots-for-a-live-world.md
- sources/ (55 files)
- Method: ten reviewers with no part in the writing compared the new pages and a sample of the notes with the original texts. Their findings were checked before they were applied.
- Mostly narrowed: claims broader than the study behind them, figures without the model or product they were measured on, two-week tests described as shipped products, and this brain's own advice that was not marked as such.
- Corrected figures or attributions in the notes on JEV-Star, ROAR, the decision index, LlamaWeb, latency optimization, Too fast to doubt, PUBG Ally, AIvilization and others. One note is now marked as read in part.
- Added: what a director is fed, values that no agent should touch, cost and safety checks for bots, and a longer list of what nobody has shown yet.

## [2026-12-29] edit | Wording after a last read of the corrected pages

- concepts/bot-evaluation.md
- concepts/live-world-scripting.md
- concepts/real-time-agents.md
- concepts/worlds-open-to-agents.md
- sources/ (10 files)
- Reworded eleven phrases in source notes that shared eight or more words with their originals, and four sentences on concept pages for precision.

## [2026-12-29] lint | After the ingest on games and live worlds: links between new and older pages

- index.md
- overview.md
- concepts/ (17 files)
- site/graph_gif.html
- sources/2026-02-11-hytale-npc-rundown.md
- sources/2026-03-10-warhorse-thousands-of-npcs.md
- sources/2026-03-31-singh-blom-arc-raiders-locomotion.md
- sources/2026-09-24-krafton-pubg-ally.md

- The new pages and the older ones hardly pointed at each other. Links from older pages to new ones went from 17 to 27, and from new to older from 27 to 33. Only believable bots and bot movement still have no older page that leads to them, because none fits.
- The index lines of skills, multi-agent systems, long-running agents, permissions and memory now name the sections added for live worlds.
- Classical game AI and believable bots rested mostly on old sources. Both now also cite notes from 2026 that were already here (Hytale, Kingdom Come 2, Arc Raiders, PUBG Ally).
- The overview held one bullet on evals twice. The shorter one is gone.
- `site/graph_gif.html` sets its spacing from the number of pages, so that 45 labels fit.

## [2026-12-29] edit | Corrections after a spot check, and links from notes to every page they rest on

- glossary.md
- index.md
- watchlist.md
- .github/knowledge-graph.gif
- concepts/harness.md
- concepts/live-parameters.md
- concepts/memory.md
- concepts/persistent-characters.md
- concepts/real-time-agents.md
- concepts/skills.md
- concepts/voice-agents.md
- playbooks/building-bots-for-a-live-world.md
- sources/ (72 files)

- Epic's latency and error figures were cited to a documentation page that does not hold them. The announcement of 30 November 2026 now has its own note, and voice agents and the playbook on live worlds cite it.
- Speed of decision models: two readings had been merged into one range and called medians. Real-time agents now gives 56 to 275 ms (article) and 61 to 360 ms (live page) apart.
- Continual Harness: the skill counts belong to Pokémon Emerald and were read off a chart that names no model. The note and the page on skills say so. The large model was Gemini 3.1 Pro, not Gemini 3 Pro.
- Notes that named a second page in words now link it, and notes on the same product, study or question link each other. A script then compared every figure with all the pages its note links to. What it could not match is dates, arithmetic, other number formats and values read off charts.
- A reader who did not know the wiki answered three questions from it and stumbled over a few sentences. Those were rewritten.
- Left open: all 16 new pages are over 600 words, as 20 of the 29 older ones were. `index.md` has more than doubled, and most of it is the generated list of sources. 32 of the new notes rest on a partial reading.
