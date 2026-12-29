---
type: source
title: "Llamas on the Web: Memory-Efficient, Performance-Portable, and Multi-Precision LLM Inference with WebGPU"
author: "Reese Levine, Rithik Sharma, Nikhil Jain, Abhijit Ramesh, Zheyuan Chen, Neha Abbas, James Contini, Tyler Sorensen"
publisher: "UC Santa Cruz and Microsoft Research, arXiv"
url: https://arxiv.org/abs/2605.20706
published: 2026-05-20
ingested: 2026-12-29
kind: paper
read: full
concepts: [real-time-agents]
---

# Llamas on the Web: Memory-Efficient, Performance-Portable, and Multi-Precision LLM Inference with WebGPU

**In one line:** A language model in the player's browser is fast enough on a gaming card, but on laptops and phones it takes seconds to read 512 tokens and writes slowly too, so a client-side character needs a very short prompt and a fallback for most devices.

## What it says

- **What was tested.** LlamaWeb adds a WebGPU backend to llama.cpp. The authors ran 10 small models on 16 GPUs from 8 vendors, in Chrome except on iPhones, with a 512-token prompt and 128 tokens of output.
- **Strong desktop cards** (RTX 5080 class): small models read above 3k tokens a second and write above 100. The largest model, Gemma 4 E2B, drops to 65 and 30.
- **Laptops and top phones** (Apple M2, Galaxy S24 class): Llama 3.2 1B reads a median of 79 tokens a second in its 4-bit version and 152 in 16-bit. By this brain's arithmetic, 512 tokens take 6.5 or 3.4 seconds before the first word.
- **Ordinary phones:** 4 to 17 tokens a second of output, and only the four smallest models fit. An iPhone browser tab gets under 500 MB.
- **Browser choice matters.** On the same Apple M3 a model wrote about 1 token a second in Firefox and about 52 in Chrome.
- **First-run cost.** Compiling the GPU programs takes about 1 to 5 seconds, once, during the first pass.
- **The price of the browser.** Native CUDA or Vulkan is up to 10 times faster at reading and 2.5 times at writing on the NVIDIA card. The browser's safety checks alone slow reading by 14% to 23% on average.
- **Against other browser engines** it writes 54% faster than WebLLM and 69% faster than Transformers.js, but reads at only 49% and 79% of their speed. Both others climbed to about 10 GB of memory in one setup each.
- **Compression saves memory, not always time.** Smaller weights often did not run faster.

## What to do with it

- Measure reading and writing speed separately on the player's machine at load, and choose local or server inference from the result.
- Keep a local character's prompt to a few hundred tokens and reuse the processed prefix.
- Trigger the first pass during loading, so shader compilation is not the first thing a player waits for.
- Give the local model short tasks: a choice, a bark, a label. Leave long context to a server.
- Watch the memory of the tab over a long session, next to the game's own graphics load.

## Terms

- **Prefill** — processing the prompt before the first token; the authors measure it apart from decoding.
- **Decode** — producing output one token at a time.
- **WebGPU** — the browser interface for general computing on the graphics card.

## Caveats

- The authors measure their own engine against others, which they could not control as finely.
- Figures disagree inside the paper: output speed gains of 45% to 69% in the abstract against 54% to 69% in the text, and memory savings of 29% to 33% against 41% to 49%.
- No measurement was made while a game was drawing on the same card, and no time to first token is reported.
- Appendices, with the results for each device, were not read.
