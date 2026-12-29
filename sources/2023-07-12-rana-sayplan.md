---
type: source
title: "SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning"
author: "Krishan Rana, Jesse Haviland, Sourav Garg, Jad Abou-Chakra, Ian Reid, Niko Sünderhauf"
publisher: "Queensland University of Technology, CSIRO Data61 and University of Adelaide; Conference on Robot Learning 2023; arXiv"
url: https://arxiv.org/abs/2307.06135
published: 2023-07-12
ingested: 2026-12-29
kind: paper
read: partial
concepts: [world-perception]
---

# SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning

**In one line:** Store a large building as a tree of floors, rooms and objects, show the model only the top, let it open and close branches, and check each plan in a simulator before the robot moves.

## What it says

- **Test (research).** A robot arm on wheels plans errands in an office floor with 37 rooms and in a three-storey house. The model is GPT-4 or GPT-3.5.
- **The world as a tree.** Floors contain rooms, rooms contain furniture and appliances, and those contain objects. Each entry has a name, a state, possible actions and a position, written as JSON.
- **Start collapsed.** The office takes 6,731 tokens in full and 878 collapsed. The house takes 6,598 and 1,817.
- **Two calls to look around.** The model may expand a branch and contract it again when nothing useful is there. Contracting keeps the prompt about the same size during a long search. A list of branches already opened stops repeats.
- **Search quality.** GPT-4 found the right part of the tree in 86.7% of simple and 73.3% of complex requests. GPT-3.5 almost never did.
- **Leave walking to a planner.** The model names rooms. Dijkstra's algorithm fills in the route.
- **Rehearse.** A simulator runs the plan on the tree and answers in words, for example that a mug cannot be picked up yet. After at most five rounds, 86.6% of long plans could be executed, against 13.3% for the model alone.
- **What stays weak.** "A room without a cabinet", counting and comparing distances.

## What to do with it

- Send a large world as an overview with calls to look closer, and let the agent close what it no longer needs.
- Give places and things telling names. The search runs on them.
- Do counting, distance and "which one lacks" in code.
- Use one checker both to rehearse a plan and to explain why a step fails.

## Terms

- **3D scene graph** — a tree of places and things with their states and relations.
- **semantic search** — here: finding the relevant branch by opening nodes with meaningful names.

## Caveats

- The world was mapped in advance and is assumed to stand still. The authors name this as a main limit, and a live world breaks it.
- Models of 2023, 90 tasks, a handful of long ones. No latency figures.
- The abstract gives 36 rooms and 140 items, the introduction 37 and 150. The savings in the text (82.1% and 60.4%) do not match the table, which gives 86.9% and 72.5%.
- Main text read, appendices not. Dated by arXiv version 1.
