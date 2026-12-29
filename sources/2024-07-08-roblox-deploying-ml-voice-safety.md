---
type: source
title: "Deploying ML for Voice Safety"
author: "Kiran Bhat"
publisher: "Roblox Newsroom"
url: https://about.roblox.com/newsroom/2024/07/deploying-ml-for-voice-safety
published: 2024-07-08
ingested: 2026-12-29
kind: article
read: full
concepts: [public-character-safety]
---

# Deploying ML for Voice Safety

**In one line:** Roblox moderates live voice with a small audio model trained on machine-made labels, and gets its results from telling speakers quickly that they broke a rule.

## What it says

- **What it is (shipped; figures from Roblox).** One model scores voice chat for rule violations, at millions of minutes a day. A second model chooses the consequence: a warning first, stronger measures if the behaviour goes on.
- **No labels at the start.** Labelling thousands of hours per language by hand would have taken years. Instead, audio was cut at silences, transcribed with open-source speech recognition, and labelled by the existing text filter, an extended DistilBERT model plus regular expressions. That took weeks.
- **People label the test set.** Machine labels were trusted for training and not for the final check, so in-house moderators labelled the evaluation data.
- **Why not transcribe everything live.** Too slow and too expensive at this scale. The production model scores raw audio directly.
- **Window.** It looks at 15 seconds; 75% of utterances are shorter. One clip can break several rules at once.
- **Speed.** A fine-tuned WavLM model with 96 million parameters needed 102 ms per second of audio. A distilled one with 48 million needed 50 ms at similar accuracy. Quantising some layers brought a speed-up of over 25%, cheaper audio features over 40%, and skipping silence removed about 10% of the work.
- **Quality.** The area under the precision-recall curve was above 0.95 on English clips with many violations. In ordinary chat violations are rarer and false alarms likelier, so warnings began with conservative thresholds.
- **Effect.** Over 2,000 requests per second at peak, on Roblox's own CPUs. Reports of severe voice abuse fell by 15.3%, and violations per minute of speech by 11.4%.

## What to do with it

- Start from a text filter you trust: transcribe offline, label, train a small audio model, and spend human time on the test set.
- Measure at the real rate of violations before you act on a score. Results on reported clips flatter the model.
- Make the first consequence a private notice. It costs little when the model is wrong.
- Keep detection and consequence separate, so each can be tuned alone.
- For an AI character, filter the text before speech synthesis. Its words exist before the sound; human speech can only be judged afterwards. (Our reading.)

## Terms

- **Machine labelling** — using existing models to label training data and accepting some noise.
- **Distillation** — training a small model to imitate a larger one, here a Whisper encoder.
- **Voice activity detection** — finding out whether anyone is speaking.

## Caveats

- A company's report on itself, with no false-alarm rate for live chat and no control group described. The claim that the model beats human moderators comes without figures.
- Later figures are more sober. In [June 2026](https://about.roblox.com/newsroom/2026/06/upgrading-voice-safety-classifier-22-languages-sharper-detection-capabilities) Roblox reported 61% recall at a 1% false-positive rate for its open v3 model, and a peak load of 10,000 requests a second internally.
- The date comes from the page's metadata and its address.
