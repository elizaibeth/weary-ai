---
title: "Researchers release OS-Omni benchmark for long-horizon computer-using agents across platforms"
description: "Researchers released OS-Omni, a cross-platform benchmark that tests computer-using agents on long workflows across desktop, mobile and web systems, and found current models still fall short on several platforms."
date: 2026-11-29
draft: false
categories: ["Research"]
tags: ["AI agents", "research paper", "frontier AI", "Claude"]
image_alt: "A stylized robotic hand linking a desktop screen, smartphone, and laptop in one workflow."
image_caption: "OS-Omni evaluates long-horizon workflows across platforms."
why_today: "It tests whether one agent can carry a task across desktop, mobile and web systems, and reports a sizable gap between the strongest model and human performance."
source_urls: ["https://arxiv.org/abs/2611.34232", "https://arxiv.org/html/2611.34232"]
origin_urls: ["https://arxiv.org/abs/2611.34232", "https://arxiv.org/html/2611.34232"]
series: ["Research paper of the week"]
---

Researchers have introduced OS-Omni, a benchmark and execution environment for computer-using agents that spans Windows, Ubuntu, macOS, iOS, Android and the web. The paper focuses on the first release, v1, which includes 48 tasks per platform and 12 cross-platform workflows that pair a desktop with an Android phone. The authors say the setup includes reproducible initialization, platform-specific adapters, trajectory logging and final-state evaluators, and that some tasks use controlled service-backed applications for account, cart, budget, calendar and message workflows.

The researchers frame the benchmark around a specific problem: existing tests often isolate one environment at a time, making it hard to judge whether a single generalist agent can finish long workflows that move across operating systems and persistent application states. In their own setup, human studies found the tasks took 67.54 interaction steps on average, far more than the 15.0 steps reported for OSWorld references.

On v1, the strongest evaluated agent, Claude Opus 5.5, reached 68.5% average success, below the 77.3% human reference by 8.8 points. The gap varied by platform: the authors report frontier models exceeded humans on Linux but trailed by more than 25 points on iOS and macOS. They conclude that current agents are still not robust across platforms, especially when tasks require sustained state tracking and durable final-state changes.

## Sources

- [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](<https://arxiv.org/abs/2611.34232>)

- [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](<https://arxiv.org/html/2611.34232>)
