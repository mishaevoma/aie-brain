---
type: source
title: "Evolving Programmatic Skill Networks"
author: "Haochen Shi, Xingdi Yuan, Bang Liu"
publisher: "Université de Montréal, Mila, Microsoft Research; arXiv"
url: https://arxiv.org/abs/2601.03509
published: 2026-01-07
ingested: 2026-12-29
kind: paper
read: partial
concepts: [skills]
---

# Evolving Programmatic Skill Networks

**In one line:** A library of code skills keeps working as it grows only if somebody maintains it: find the skill that caused a failure, leave proven skills alone, merge overlaps as you go, and undo a merge that hurts.

## What it says

All results are research demos in Minecraft and in the simpler game Crafter, with GPT-5-mini or the open-weight Qwen3-Coder-Next.

- **Structure.** Each skill is a program with parameters, preconditions and effects, and it may call other skills. The planner works backwards from the goal and asks the model for new code only when no stored skill fits.
- **Repair.** After a failure the system follows the call trace to the guilty skill. More than half of repair rounds touched several skills.
- **Proven skills are protected.** The better a skill's record, the less often it may be edited.
- **Clean-up while running.** Five kinds of overlap are looked for after successful runs. Of 139 proposed rewrites 96 passed static checks. A rewrite is undone if success on three recent tasks drops by more than 20%.
- **Result.** With GPT-5-mini all six runs reached diamond tools, in 35 iterations on average. The authors' rerun of [Voyager](2023-05-25-wang-voyager.md) reached them in two of six. The goal after that, obsidian, was reached in one run of six and by Voyager in none. Voyager's flat library also lost skills it had mastered earlier.
- **One big clean-up is weaker.** A strong model refactored Voyager's 58 skills once. Success was 0.6875, against 0.8462 with continuous refactoring.
- **What breaks.** In 1,059 repair records, miscounted resources lead (49.9%), then misuse of an API (27.8%) and missing preconditions (24.3%). Calls to functions that do not exist were 0.3%, with a checker in front. In a small replay (20 cases) that checker cut interface bugs from 65% to 35%.
- **Cost.** About 107K tokens per task against 30K for Voyager, and about $1.76 per run to reach diamond tools. A finished skill runs without a model call.

## What to do with it

- Store with every skill what it needs, what it guarantees and its success record.
- Parse generated code and resolve every name against the real API before running it.
- Rerun older tasks after each change to the library. Growth in skill count is not progress.
- Refactor in small steps, each one reversible.
- Decide whether you need learning at all: in the same comparison 183 hand-written skills from another project succeeded on the first attempt every time (six goals, three trials each), while learned skills needed up to three.

## Terms

- **maturity gating** — a skill with a good record is edited less often.
- **backward interference** — learning new skills breaks old ones.

## Caveats

- Preprint under review. Version 2 (22 June 2026) was read: main text and appendices I to M. Dated by arXiv version 1.
- Few runs (three to six per setting). The cost table reports Voyager as never reaching diamond tools in three runs, while the main table says two of six.
- One agent, no human players, no live server. The iteration counts say nothing about delay.
- The authors' own system is compared with their rerun of a 2023 baseline.
