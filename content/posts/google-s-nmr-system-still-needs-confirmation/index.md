---
title: "Google\u2019s NMR system still needs confirmation"
description: "Google promoted an NMR agent that solved 19 of 20 benchmark problems, while its own account still points chemists toward follow-up 2D experiments for close isomers."
date: 2026-12-26
draft: false
categories: ["Opinion"]
tags: ["Google", "AI agents", "lab research", "research paper"]
image_alt: "A flat molecular structure hovers above an empty lab tray with a simple test tube outline beside it."
image_caption: "Google says rank-and-verify beats guesswork in NMR."
why_today: "This column argues Google's 20-compound NMR result deserves attention because the follow-up experiment is the product boundary."
source_urls: ["https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/", "https://arxiv.org/abs/2612.28288", "https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/", "https://www.gov.uk/government/news/pm-chairs-first-cabinet-committee-on-artificial-intelligence-at-downing-street-monday-21-december"]
origin_urls: ["https://weary.ai/posts/google-research-says-ai-system-can-infer-molecular-structures-from-nmr-data/", "https://weary.ai/posts/aws-adds-third-party-guardrails-to-agentcore-policies/", "https://weary.ai/posts/prime-minister-chairs-first-cabinet-committee-on-artificial-intelligence/"]
series: ["Opinion"]
---

Google introduced an NMR elucidation system and said it solved 95% of a 20-problem chemistry test. That is a useful result. But it is not the same as proof. It sounds stronger than it is.

The paper says the pipeline assigns molecular connectivity from a formula and experimental 1D NMR data, then verifies candidates with forward simulation and simulated 2D correlations. Google also says simulated 2D spectra can guide a focused follow-up 2D experiment for close isomers. That is clever plumbing. It is still inference checked by more inference. The telling detail is the follow-up experiment: that is where confidence should be earned, not implied.

Google says the benchmark used 20 curated public NMRBank problems, with half chosen from compounds difficult for a single Gemini 4 Argon agent. A small curated test can still be a sharp tool. It is not a production claim. The real issue is how much weight to put on it before broader validation is shown.

Google says users can regenerate the system in Google Antigravity and use a workbench to predict structures, compare isomers, simulate NMR responses, and test custom SMILES strings. Now we get to who benefits. Google does. A difficult chemistry bottleneck becomes a showcase for agents, prompts and platform habits, with the scientist left to sort confidence from convenience.

AWS announced general availability of third-party guardrails in AgentCore policy, and says AgentCore policy charges apply while third-party guardrails are bring-your-own-license. Different product. Same business smell. The agent is the mascot; the meter is the point. The week’s AI news keeps turning uncertainty into a paid control layer.

The UK Prime Minister chaired the first Cabinet Committee on Artificial Intelligence and said AI could bring benefits only if the right guardrails were in place. Even government now speaks in guardrails. Fine. But guardrails are not proof, and rankings are not confirmation. Show the follow-up experiment. Then ask for applause.

## Sources

- [Transforming raw NMR spectra into precise molecular structures](<https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>)

- [Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data](<https://arxiv.org/abs/2612.28288>)

- [Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore](<https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>)

- [PM chairs first Cabinet Committee on Artificial Intelligence at Downing Street: Monday 21 December](<https://www.gov.uk/government/news/pm-chairs-first-cabinet-committee-on-artificial-intelligence-at-downing-street-monday-21-december>)
