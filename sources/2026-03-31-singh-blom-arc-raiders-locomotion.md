---
type: source
title: "The Magic of Machine Learning That Powers Enemy AI in Arc Raiders"
author: "Martin Singh-Blom, David Jagneaux"
publisher: "80 Level"
url: https://80.lv/articles/inside-the-magic-of-machine-learning-that-powers-enemy-ai-in-arc-raiders
published: 2026-03-31
ingested: 2026-12-29
kind: article
read: full
concepts: [classical-game-ai, learned-game-agents]
---

# The magic of machine learning that powers enemy AI in Arc Raiders

**In one line:** The robots that players call clever learned only how to walk; where they go is decided by ordinary behaviour trees, and what feels like intelligence comes from physics.

## What it says

- **Shipped** in October 2025 in an online shooter by Embark Studios. The speaker leads machine learning research there.
- **Only locomotion is learned.** Walking on many legs through a physical world had no working hand-made solution. Drones fly with classical control. Choosing where to go and what to do stays with behaviour trees and utility scoring.
- **Physics breaks patterns.** An enemy can be pushed anywhere, so scripts that expect a fixed position fail. Everything has to correct itself, and players read that as intent.
- **No learning during play.** Players believe the robots adapt to them. In fact the team watches videos, picks behaviour it likes and builds randomised training scenes that encourage it.
- **What it cost.** Five to ten people for years. The system was nearly cut several times because the walk did not look good enough.
- **What saved it.** The designers valued the unplanned situations, and a method that rewards movement resembling an animator's reference fixed the look.
- **Better sight changed behaviour.** Seeing the ground as a height map from above failed indoors. Once that was replaced, robots could enter buildings.

## What to do with it

- Learn the one skill that hand-written control cannot do, and leave decisions to code that designers can edit.
- Put the border where the tree states a wish ("go forward") and the policy finds the way.
- Do not promise players that enemies learn from them unless they do.
- Set a date for giving up. Years of work by a team is a large studio's budget.
- Invest in physics if you want surprises. It gives variety without a model.

## Terms

- **adversarial motion priors** — training in which a second network rewards movement it cannot tell from an animator's sample.

## Caveats

- An interview with the developer, without figures on run time or training.
- A [Japanese report](https://www.4gamer.net/games/609/G060942/20260312064/) of the March 2026 conference talk adds two points. One network trained both to walk and to stop became timid, so each task got its own network and the behaviour tree switches between them. A supporting force that does not exist in nature holds robots up, and using it is penalised in training. The talk itself was not available.
- The date is the page's.
