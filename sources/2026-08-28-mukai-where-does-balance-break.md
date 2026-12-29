---
type: source
title: "Where Does Balance Break? Boundary Discovery for Game Balance Testing under a Finite Simulation Budget"
author: "Hiroki Mukai, Yusaku Kato, Norihiro Yoshida, Erina Makihara, Katsuro Inoue"
publisher: "arXiv; ASE 2026 (IEEE/ACM International Conference on Automated Software Engineering)"
url: https://arxiv.org/abs/2608.28364
published: 2026-08-28
ingested: 2026-12-29
kind: paper
read: full
concepts: [live-parameters]
---

# Where Does Balance Break? Boundary Discovery for Game Balance Testing under a Finite Simulation Budget

**In one line:** use bot matches to find how far a setting can move before one side wins too often, and keep those edge settings as tests for the next patch.

## What it says

- **Games** [demo]. Turnbased is the authors' own duel, with attack, speed and defence as parameters. Generals is generals.io on an adapted open-source simulator. The paper names neither the bots nor the Generals parameters varied, and mentions no language model in the tests.
- **Balanced** means winning 0.4 to 0.6 of matches against a fixed opponent. The main tests sought the upper limit, 0.60, and counted a setting as found when its measured win rate was within 0.01 of it.
- **Search.** The tool, BBExplorer, moves each parameter one step up and one down. Every candidate gets a few quick matches. The one closest to the limit gets ten times as many and becomes the next centre; the step shrinks.
- **Matches.** 200 quick and 2,000 full in Turnbased, 20 and 200 in Generals. With five Generals parameters a search averaged about 9,000 matches, against 15,000 with a fixed step. The 30 trials took about 65 minutes on one PC.
- **Failures.** All Turnbased searches succeeded. In Generals the share that reached the limit was 0.550, 0.600 and 0.500 with three, four and five parameters, so nearly half found nothing. Random sampling reached 0.017 at best, a fixed step 0.200.
- **Causes given:** starts far from the limit, noisy quick matches, and parameters that must move together.
- **Repeat check.** Replaying the 15 settings found with five parameters, 1,000 matches under each of 5 new seeds, gave a mean shift of 0.014 (standard deviation 0.027).
- **As tests.** The authors propose replaying the stored edge settings after every patch. One that has left the balanced range is inspected, rebalanced or made a guardrail test. This was not tried on real patches.

## What to do with it

- Give a tuning agent the edges of the safe range as hard limits, not one best value.
- Treat a search that finds nothing as unknown, never as safe.
- Repeat the search against several kinds of opponent, then check the limits with people.

## Terms

- **boundary-near input** — a setting whose measured win rate lies within the tolerance of a limit.

## Caveats

- No people played, the opponent was fixed and other strategies were not tried, so the limits hold only for those bots (my reading). For human-driven games the authors call choosing representative conditions the main challenge.
- Two small games, at most five parameters, no comparison with Bayesian or evolutionary search.
- Over 200 matches, chance alone can move a win rate by more than 0.01 (my arithmetic). "Found" means near the limit.
- Main text read in full. Zenodo refused the replication package, which may name the bots. Dated by the first arXiv version.
