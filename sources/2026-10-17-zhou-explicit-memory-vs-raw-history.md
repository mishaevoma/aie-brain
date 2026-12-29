---
type: source
title: "Do Conversational Agents Need Explicit Memory? A Controlled Comparison with Raw-History Retrieval"
author: "Yongjie Zhou, Shuai Wang, Bevan Koopman, Guido Zuccon"
publisher: "The University of Queensland, CSIRO, Google; arXiv"
url: https://arxiv.org/abs/2610.24671
published: 2026-10-17
ingested: 2026-12-29
kind: paper
read: partial
concepts: [memory, persistent-characters]
---

# Do Conversational Agents Need Explicit Memory? A Controlled Comparison with Raw-History Retrieval

**In one line:** Searching the original messages with a good embedding model answered questions about the past better than six systems that rewrite the conversation into memories, and it needed no model calls to prepare.

## What it says

- **Test.** MemoryBank, A-Mem, Mem0, LightMem, SimpleMem and HyperMem against plain search over the raw turns, on LongMemEval-S (500 questions) and BEAM-100K (400). Qwen3-30B-A3B writes the memories and answers; GPT-4o mini grades.
- **Accuracy on LongMemEval-S.** Raw turns 78.0%, LightMem 64.0% (the best memory system), Mem0 57.0%, the last 100,000 tokens of the history in the prompt 22.2%. On BEAM: 56.2% for raw turns, 53.9% for the best memory system, 24.4% for the long prompt. With one embedding model and the same budget for all, the lead was 73.2% to 69.0%, and 57.7% to 54.4% on BEAM.
- **The embedding model counts as much as the design.** Replacing MiniLM with Qwen3-Embedding-0.6B added 14.8 points to the same search on LongMemEval-S and turned a narrow loss against LightMem into a clear win. On BEAM it changed nothing.
- **On the whole the result held** over 64 combinations of search method and context budget. Searching only the user's own messages did best on average.
- **Where written memory helps.** Noticing that something was never said (+6.7 and +15.0 points), contradictions, and the order of events. Each time a different one of the six systems led, on 30 to 40 questions. On LongMemEval-S written memory also won with a very small answering model (Qwen3-1.7B) and with a budget of 200 tokens.
- **Where it loses.** Updated facts (−9.7 and −2.4) and facts spread over sessions (−5.0 and −10.1), the jobs it is built for.
- **Two different faults.** Given perfect search, four of the six systems still trail the raw turns, so facts were lost while writing. MemoryBank and A-Mem kept the facts, but their search left 21 to 22 points unused. Search over the raw turns left about as many (all measured on BEAM).
- **Cost of preparing one history.** LightMem 6.2 minutes, Mem0 41.7 minutes and 417.6 model calls, A-Mem 215.1 minutes, raw turns no calls. A question then takes 1.8k tokens and 1.1 s, against 95.7k and 8.7 s for the long prompt.

## What to do with it

- Keep the raw log with times and speakers, and search it first. Add summaries or facts only when a test on your own logs shows a gain.
- Choose the embedding model with the same care as the memory design.
- Test whether a small written memory helps when the character runs on a tiny model or can spend only a few hundred tokens on the past.
- Test "you never told me that" separately. Players notice a character that invents a shared past.
- Ask memory vendors to compare with raw search on the same embedding model and token budget, cost of writing included.

## Terms

- **Explicit memory** — summaries, facts or linked notes that a model writes from the conversation.

## Caveats

- Preprint under review. Assistant chat in English: no game, no group.
- Full context depends on the model. [MemDelta](https://arxiv.org/abs/2606.29914) (June 2026) measured 49.8% with GPT-4o-mini, 70.0% with Gemini 2.5 Flash and 14.0% with Claude Sonnet on the same benchmark.
- Most items are direct questions. BEAM's 80 on standing instructions and preferences are not, and raw search led there too. [RAG in a Trenchcoat](2026-11-17-liu-rag-in-a-trenchcoat.md) (November 2026) found that a standing rule was often retrieved and then not applied.
- Main text read, appendices not.
