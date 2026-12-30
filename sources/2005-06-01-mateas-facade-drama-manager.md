---
type: source
title: "Structuring Content in the Façade Interactive Drama Architecture"
author: "Michael Mateas, Andrew Stern"
publisher: "AAAI, AIIDE 2005"
url: https://cdn.aaai.org/AIIDE/2005/AIIDE05-016.pdf
published: 2005-06-01
ingested: 2026-12-29
kind: paper
read: full
concepts: [ai-directors]
---

# Structuring Content in the Façade Interactive Drama Architecture

**In one line:** Façade's drama manager wakes only between scenes and picks the next one by preconditions and fit to a tension curve; the method worked, but 27 scenes were too few to let players steer the plot.

## What it says

- **Setting** [demo, research project]. A first-person, one-act drama of about 20 minutes. The player visits a couple whose marriage is collapsing and can type anything.
- **Selection rule.** The story is cut into beats, and one runs at a time. The drama manager sleeps until a beat ends or is aborted. It then takes an unused beat whose preconditions hold and whose effect on tension best fits the next stretch of an author-drawn arc. Weights and priorities also count.
- **Faster layers below.** Reactions inside a beat, and side topics that can cut into almost any beat, run in parallel. A line cut off before its gist point is repeated later, after a short lead back to the topic.
- **Coherence through independence.** Most beats do not depend on each other, so their order rarely matters. Most behaviours have 3 to 5 versions for different affinity and tension, and the matching tone makes unrelated lines seem connected.
- **Cost.** About 2,500 joint dialog behaviors and 27 beats took roughly three person-years to write. A run shows about 15 beats and at most 25% of the content.
- **Agency, by the authors' own estimate.** The system responds as intended about 25% of the time, partly about 40%, shallowly about 25%, and hardly or not at all about 10%.
- **Admitted failures.** Good moment-to-moment response came at the expense of influence over the plot, and the drama manager was underused. The hidden social scores were hard to show. Language understanding fails about 30% of the time, and free text input raised expectations.

## What to do with it

- Run the slow director at scene boundaries. Give live reactions to a faster layer.
- Give each scene preconditions, an effect and a used flag, so that code can check any choice, including one a language model makes.
- Write a way back for every scene that can be interrupted.
- Count the content before building a selector. Few scenes mean few orders that differ in meaning.
- Test whether players can read the hidden state.

## Terms

- **Beat** — a scene unit of 10 to 100 joint dialog behaviors around one narrative goal.
- **Drama manager** — the component that chooses the next beat.
- **Gist point** — the author-marked moment after which a line counts as delivered.
- **Local and global agency** — influence on the immediate reaction, and on the shape of the whole story.

## Caveats

- The percentages are the authors' estimates and informal evaluations. There is no user study.
- All content is hand-written. Generated dialogue may ease the writing cost, but this paper cannot show that.
- Date: Crossref's record for the DOI (10.1609/aiide.v1i1.18722).
- The authors' 2003 paper on the selection algorithm could not be opened.
