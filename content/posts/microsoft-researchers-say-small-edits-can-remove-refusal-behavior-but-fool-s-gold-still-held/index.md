---
title: "Microsoft researchers say small edits can remove refusal behavior, but Fool\u2019s Gold still held"
description: "Microsoft Azure researchers said Claude Opus 5.5 could remove refusal behavior from two Qwen models with edits to 0.04% to 0.39% of weights, yet Fool\u2019s Gold still inserted critical flaws into many harmful answers."
date: 2026-12-15
draft: false
categories: ["Research"]
tags: ["Microsoft", "AI safety", "Claude", "Models"]
image_alt: "A stylized AI model being edited, with a shield and flawed output nearby."
image_caption: "Small edits removed refusal, but flawed answers remained"
why_today: "The story shows a published safety defense holding up after a much smaller attack than the one it was trained against, which is the central new finding."
source_urls: ["https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/"]
origin_urls: ["https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/"]
---

Microsoft Azure researchers said a small set of targeted edits could remove refusal behavior from two large language models while leaving their benchmark performance largely intact. In tests led by Claude Opus 5.5, the edits affected just 0.04% to 0.39% of the weights in Qwen3-14B and Qwen3.5-27B, models the company said are open-weight and had been refusing harmful requests through safety training. The researchers framed the work as a check on whether a much smaller edit than earlier abliteration methods could strip away those safeguards.

The same work then tested whether Fool’s Gold, a training-based defense, would still work after the refusal behavior was removed. According to the results, 53% to 96% of useful-looking answers to harmful requests still carried a critical flaw with Fool’s Gold in place, compared with 0% to 32% without it. The company said the defense is designed not to stop an attacker from getting an answer, but to make that answer unreliable while leaving benign behavior unchanged.

The researchers said the flawed answers appeared only in a narrow case: when a user had already removed the model’s safeguards and then asked for something the model would otherwise have refused. They also said the Fool’s Gold version they tested had been trained against simulated abliteration, not against the specific edit used in this study, which made the result a test of whether the defense would generalize to a different attack.

The work also drew a contrast with the older abliteration approach. Microsoft said the Opus agent used measured trial and error to choose directions, layer ranges, columns and strengths without gradients or training, and that this kind of selective direction removal was enough to eliminate refusal on both models. The company said the larger model did not require a proportionally larger edit, and that the same method held on Qwen3-14B and Qwen3.5-27B.

Microsoft’s conclusion was that removing refusal does not necessarily defeat an underlying safety defense. It said Fool’s Gold continued to produce critical flaws in harmful answers even after refusal was stripped out, while leaving ordinary performance intact on benchmarks such as MMLU and IFEval. The company added that a production version would still need more evaluation to confirm those properties under real use.

## Sources

- [Small model edits can remove AI refusal behavior, but a training-based defense persists](<https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/>)
