---
type: source
title: "Bounded Autonomy: Controlling LLM Characters in Live Multiplayer Games"
author: "Yunjia Guo, Jinghan Zhu, Siyu Wang, Haixin Qiao"
publisher: Kotoko AI (arXiv)
url: https://arxiv.org/abs/2604.04703
published: 2026-04-06
ingested: 2026-12-29
kind: paper
read: full
concepts: [group-conversation]
---

# Bounded Autonomy: Controlling LLM Characters in Live Multiplayer Games

**In one line:** In a commercially deployed social game where every player owns a language-model character, three small mechanisms outside the model did the controlling: replies that become less likely as a thread deepens, free text mapped onto a fixed list of actions, and a whisper that nudges instead of commanding.

## What it says

- **The breakdowns.** Given wide freedom, characters fixated on narrow ideas, produced impossible or inappropriate actions, and pulled a whole room along. Players then either micromanaged or gave up control.
- **Set-up.** A client, a game server that owns state, and a stateless model service. Characters exist only while their owner is online. Each acts on a 40-second heartbeat, or sooner when an event arrives. The model is Claude Sonnet 4.5.
- **Priorities.** Player input beats replies to others, which beat spontaneous behaviour. Only a player's whisper can interrupt a character that is talking.
- **Reply-chain decay.** Every event carries its depth. The chance of a reply starts at 1.0 and drops by 0.2 per hop, reaching zero at depth six. In 20 trials with five characters, chains without decay always ran to the depth cap of 10; with decay all ended by themselves at a mean depth of 4.4, and the share of self-started events rose from 0.615 to 0.773.
- **Who to answer.** The character with the strongest relationship score wins; ties are random. The authors do not claim this is the best rule.
- **Grounding.** The model names an action in words, an embedding model finds the closest of 378 ready-made bundles, and a low score falls back to a safe default. First-choice accuracy was 87% for talk actions, 84% for solo ones and 63% for physical gestures.
- **Where grounding went wrong.** Harmless intents landed on nearby intimate ones: "take a photo with them" matched an explicit action. Removing the 20 most explicit actions did not help; accuracy fell from 63% to 53%.
- **Whisper.** A short private phrase biases the character's next move without dictating it. 26 of 30 test cases went the intended way, including all 20 aimed at another character and 6 of 10 solo ones.
- **Players' view.** Two long-term players described the characters as a projection of themselves or as a child, and wanted a stable personality.

## What to do with it

- Bound chatter between agents in code. Do not rely on a prompt that tells them to stop.
- Tag each event with its origin and depth so that rules can use them.
- Do not let nearest-neighbour matching choose sensitive actions; separate them into their own pool with a stricter threshold.
- Give players a soft way to steer besides commands.

## Terms

- **Reply-chain decay** — lowering the chance of a further reply as a conversation chain grows deeper.
- **Action grounding** — mapping a model's free-text intent onto an action that the engine can run, with a safe fallback.

## Caveats

- Written by the company that runs the game. The game's scale, retention and cost are not reported.
- Tests are small and authored by the researchers, with one human judge; live messages were not sampled. The authors say that the scores may be optimistic.
- Decay was compared only with no decay, not with a hard cap or a moderator.
- The 40-second heartbeat limits how fast characters react, a trade-off against inference cost.
