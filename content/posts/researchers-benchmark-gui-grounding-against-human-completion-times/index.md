---
title: "Researchers benchmark GUI grounding against human completion times"
description: "Researchers introduced ScreenSpot-Efficiency and a human-referenced metric to compare GUI grounding models with expert completion times, finding that extra reasoning and zooming often slow systems down."
date: 2026-12-06
draft: false
categories: ["Research"]
tags: ["research paper", "AI agents", "Models", "R&D automation"]
image_alt: "A computer screen, target markers, and a stopwatch visualizing the tradeoff between GUI grounding accuracy and speed."
image_caption: "Human timing enters the benchmark for GUI grounding"
why_today: "The paper stands out for pairing 9,160 real-screen tasks with human completion times, giving researchers a direct way to compare GUI agents with people."
source_urls: ["https://arxiv.org/abs/2611.41659", "https://arxiv.org/html/2611.41659"]
origin_urls: ["https://arxiv.org/abs/2611.41659", "https://arxiv.org/html/2611.41659"]
series: ["Research paper of the week"]
---

Researchers have introduced ScreenSpot-Efficiency, a benchmark they say is designed to measure whether GUI grounding systems can match human efficiency, not just accuracy. In the paper, the authors say repeated visual grounding is central to GUI tasks and that existing evaluation has not systematically compared models with human timing across a broad set of tasks and hardware. They frame the work as a response to that gap.

The benchmark contains 9,160 tasks drawn from real screen recordings across 36 scenario types and a range of devices, according to the paper. The tasks are split between routine grounding work, such as fast localization, and time-sensitive cases where targets can move, disappear or change while a system is responding. The researchers say this coverage is meant to reflect common work and life scenarios.

To evaluate systems, the authors annotated every task in ScreenSpot-Efficiency and four other grounding benchmarks with mean completion times from 11 human experts, then introduced a metric called Human-referenced Grounding Accuracy-Time Efficiency, or H-GATE. They say the metric scores both correctness and latency against per-task human references and averages results over the full task set, including failures.

The evaluation covered five benchmarks, seven GPU types, 14 model families, 38 models and 87 inference configurations. The researchers report that state-of-the-art agents can approach human efficiency on simple tasks, but lag on small targets, complex interfaces and tasks with strict response-time demands. They also say extended reasoning and local zooming generally reduce efficiency.

The paper says moderate cuts to visual-token budgets improved efficiency for some models, but some reduced budgets raised latency and aggressive cuts sharply lowered grounding accuracy. It also reports that the most efficient model changed with the hardware, and that mixture-of-experts models showed strong efficiency potential. The authors say these results suggest efficiency depends on the task’s timing constraints rather than a single universal setting.

## Sources

- [Time to Ground: Can GUI Grounding Match Human Efficiency?](<https://arxiv.org/abs/2611.41659>)

- [Time to Ground: Can GUI Grounding Match Human Efficiency?](<https://arxiv.org/html/2611.41659>)
