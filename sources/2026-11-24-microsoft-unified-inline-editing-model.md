---
type: source
title: "Building a Unified Inline Code Editing Model for GitHub Copilot"
author: "Microsoft CodeAI Team, Microsoft VS Code Team"
publisher: "Microsoft, arXiv"
url: https://arxiv.org/abs/2611.33314
published: 2026-11-24
ingested: 2026-12-29
kind: paper
read: partial
concepts: [real-time-agents]
---

# Building a Unified Inline Code Editing Model for GitHub Copilot

**In one line:** In live experiments on VS Code users, the lasting speed gains came from fewer model calls, a shorter output format and a client that shows the first usable part at once; two changes made the product faster without making it better.

## What it says

- **Starting point.** Three separate models (completion, nearby edit, distant edit) were tried in a fixed order, so one suggestion could need several calls in a row.
- **One call, several actions.** The new model answers with a short list of anchored patches. The client shows the first and keeps the rest in a local cache, so the next suggestion needs no call.
- **First phase, two models merged.** Time to display fell 6.77%, output tokens 58.93%, and suggestions served from cache rose 8.86%. Quality measures did not change significantly.
- **Skipping training failed.** Dropping the completion model without retraining the other cut accepted suggestions by 22.45%.
- **Guessing the start of the answer.** The client sends the likely first lines of the reply as a speculative draft for the server to verify. Going back to a less specific draft raised time to display by 11.44% and cut acceptances by 7.87%. In a load test at 16 clients, mean time to the full reply was 576.8 ms with the better draft and 723.7 ms with none.
- **Partial display.** Turning off progressive reveal cut acceptances by 10.22%, although neither latency metric moved.
- **Faster was not always better.** Removing a deliberate 200 ms pause before cached suggestions cut time to display by 8.90% with no significant gain in quality or engagement, so the pause stayed. The final model alone was 10.82% faster to display, yet users dismissed 12.24% more. Four client changes were needed to repair that.
- **Restraint costs a little time.** Not showing an ignored suggestion again cut dismissals by 22.40% and raised time to display by 4.27%.
- **Prompt order.** The block around the cursor changes with nearly every keystroke, so it moved to the end, leaving file text and edit history as a reusable prefix.

## What to do with it

- Let one reply carry the next few actions. Play the first, keep the rest locally, and drop them when the world changes.
- Design a compact action format before buying faster hardware.
- If the start of a reply is predictable, supply it as a speculative draft, and check that it usually matches.
- Send the first complete action to the client as it streams.
- Put position, cursor and time at the end of the prompt.
- Judge a speed-up by acceptance and dismissal in a randomised test, not by milliseconds alone.

## Terms

- **Time to display** — from trigger to the suggestion appearing.
- **Speculative draft** — guessed output tokens that the model checks in parallel instead of writing one by one.
- **Progressive reveal** — showing the relevant part first and the remainder as it arrives.

## Caveats

- Read: introduction, task and prompt design, client changes, live results, limitations and the load test. Skipped: most of the offline benchmarks, the training chapters and three appendices.
- Live results are relative changes. No absolute latency is given for users.
- The shipped figures come from the experiments used to choose the models, and p-values are not adjusted for the number of tests. The headline 10.06% drop in dismissals does not survive correction.
- Code suggestions, not characters. The transfer to games is this brain's reading.
