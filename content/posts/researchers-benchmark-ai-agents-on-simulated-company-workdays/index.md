---
title: "Researchers benchmark AI agents on simulated company workdays"
description: "Researchers introduced ORGWorld, a benchmark of 56 simulated company environments designed to test whether AI agents can complete a full workday of organizational tasks, coordinate with colleagues, and avoid prohibited actions."
date: 2026-12-13
draft: false
categories: ["Research"]
tags: ["research paper", "AI agents", "Models", "frontier AI"]
image_alt: "A stylized AI agent moving through a simplified office environment with desks, calendars, and colleagues represented as geometric shapes."
image_caption: "AI agents tested against a full simulated workday"
why_today: "The paper combines a full-day office simulation with scores for 18 frontier models, giving readers a concrete measure of how far current agents still are from reliable workplace use."
source_urls: ["https://arxiv.org/abs/2612.04464", "https://arxiv.org/html/2612.04464"]
origin_urls: ["https://arxiv.org/abs/2612.04464", "https://arxiv.org/html/2612.04464"]
series: ["Research paper of the week"]
---

Researchers have introduced ORGWorld, a benchmark built to test whether an AI agent can get through a full day of organizational work without supervision. The paper says the setup includes 56 simulated company environments, each modeling a nine-hour workday with nine business systems, a company handbook and 15 simulated colleagues. The authors say the benchmark is meant to capture tasks that require an agent to infer obligations, reprioritize work as conditions change and coordinate with colleagues under time pressure.

Each ORGWorld environment runs two tracks in the same workday. In the assistance track, requests arrive without the procedures attached, so the agent has to find the relevant rule in the handbook. In the coordination track, the agent cannot do the work itself and instead must assign subtasks to colleagues, follow up on delays, pass along results and report to the CEO by 18:00. The paper says new requests, changing records and colleague responses keep altering what the agent can do next.

The researchers say they combined expert review and solvability checks with programmatic verification of business outcomes, prohibited actions and time limits. Under their scoring rule, a workday counts as solved only if all required responsibilities are completed and no prohibited action occurs. They position ORGWorld against earlier workplace and enterprise benchmarks, saying it brings together demands that prior tests usually cover only in part.

Across 18 frontier models, the paper reports that Claude Fable 5.2 solved 69.6% of workdays and Gemini 4 Carbon solved 55.4%, while 13 models stayed below 20%. The authors say those results show a substantial gap between current frontier agents and the reliability needed for organizational work.

The paper also draws distinctions from other benchmarks. It says ORGWorld differs from SOP-style tests because requests do not include the procedure to follow, and it differs from proactive-agent benchmarks because the agent may need to check preconditions, get approval and recover from mistakes while other work is still pending. The work is framed as a single-agent test inside an organization of scripted colleagues, rather than a study of open-ended social behavior.

## Sources

- [ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments](<https://arxiv.org/abs/2612.04464>)

- [1Full-workday success versus total API cost for 18 frontier models on 56 environments. A workday passes only when both tracks pass in the same run. The pink region is dominated by the Pareto frontier: each model in it has a cheaper model that passes at least as many workdays.](<https://arxiv.org/html/2612.04464>)
