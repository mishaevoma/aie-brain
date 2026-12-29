---
type: source
title: "Blockmate: What we learned from the old project"
author: "kaiffeetasse"
publisher: "Blockmate, GitHub"
url: https://github.com/kaiffeetasse/blockmate/blob/main/docs/LESSONS.md
published: 2026-12-29
ingested: 2026-12-29
kind: docs
read: full
concepts: [embodied-control, real-time-agents]
---

# Blockmate: What we learned from the old project

**In one line:** A Minecraft companion got cheaper and more reliable when the language model stopped steering each step and only turned wishes into plans for tested game code.

## What it says

- **Context (open-source project, own measurements).** From 6 to 15 December 2026 the project ran its own bot with a model in control. Nine days in, it could do 9 or 10 of 13 simple tasks. Its replacement builds on AltoClef, a bot made of ordinary code, and reached the End on the second try.
- **Division of work now.** Code walks, digs, fights and eats for 0 tokens. Fixed rules read the common wishes. A small model is asked only when the rules do not understand a sentence.
- **Token counts (8 December, `deepseek-chat`).** Ten wood with the model at every step: 28,000. Eight torches: 305,000. A stone pickaxe: 623,000. Ten stone while stuck and unnoticed: 3,900,000, or $0.69, with no stone. Twenty wood by finished program: 0.
- **Stuck test.** If inventory, position and goal stay the same three times, the job stops and reports.
- **Tools.** At most 15 for a small model. Waiting is a tool of its own. Without it the model polled a growing field every two seconds.
- **Proof.** Only the state on the server counts. An agent reported a finished shelter that did not exist. A test passed because the items had been in the inventory from the start. A delivery was announced although the player had received nothing.
- **Stop and danger.** Words that mean stop never pass through a model. Code in the body handles danger, since a network call takes as long as a hit.
- **Alive is not online.** The bot lay dead for two days while its page said that it was playing.
- **Chat.** The game server kicks fast talkers: 20 points per message, one point back per tick, limit 200.
- **Reading free sentences** ([model page](https://github.com/kaiffeetasse/blockmate/blob/main/docs/MODELS.md)). `deepseek-flash` read 15 sentences four times each. With thinking 60 of 60 were right, median 1.5 s, longest 7.2 s. Without it 53 of 59, median 0.7 s, longest 17.1 s. A sentence costs at most $0.0005.

## What to do with it

- Write frequent jobs as code. Use the model to read wishes, plan and judge.
- Watch for progress and health, not for activity or a live connection. Stop a job that gets nowhere.
- Confirm a result through the server and at the receiving player.
- Route stop and danger around the model.
- Let a classifier answer "unsure" instead of guessing.
- Do not call a model when nothing has changed.

## Terms

- **body and brain** — the game code that acts, and the part that understands orders and checks results.

## Caveats

- One small project, a few weeks old, known only by the author's handle. Counts come from single runs or small sets.
- The comparison is uneven: a homemade bot of nine days against one built on an existing project.
- The [README](https://github.com/kaiffeetasse/blockmate) shows 59 of 81 companion tests passing and 0 of 25 abilities achieved in real play so far.
- The date is the last change to the file; the first version under this name is from 18 December 2026.
