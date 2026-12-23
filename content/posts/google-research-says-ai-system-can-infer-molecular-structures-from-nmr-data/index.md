---
title: "Google Research says AI system can infer molecular structures from NMR data"
description: "Google Research described an AI system that uses rule-based chemistry, 3D machine learning and multiple agents to infer molecular structures from raw NMR spectra, and said it solved 19 of 20 benchmark problems."
date: 2026-12-23
draft: false
categories: ["Research"]
tags: ["Google", "AI agents", "research paper", "lab research"]
image_alt: "A stylized molecular model assembled from abstract NMR spectrum lines and blocks."
image_caption: "Google\u2019s NMR solver turns spectra into structures"
why_today: "Google released a detailed technical description of an NMR-solving system, with benchmark numbers and architecture, rather than a routine product update."
source_urls: ["https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/", "https://arxiv.org/abs/2612.28288"]
origin_urls: ["https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/"]
---

Google Research said on Dec. 23, 2026, that it had built an AI system that can decode raw nuclear magnetic resonance spectra into molecular structures. The company described the system as combining rule-based chemistry, 3D machine learning and multiple collaborating agents to solve a problem that usually requires chemists to infer exact structures from experimental data.

In the blog post, the company said the task is difficult because the same molecular formula can correspond to millions of possible structures, while crowded peaks in a spectrum can obscure the answer. It said chemists often need extra 2D NMR experiments for complex molecules, and that its system is intended to reduce that manual work by using simulated spectra and targeted follow-up comparisons.

Google said the system, described in a paper titled “Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data,” was tested on a 20-problem chemistry benchmark. The company said it correctly solved 95% of the structures, nearly doubling a single-agent baseline and outperforming frontier AI models on that test.

The paper’s abstract gives a similar result, saying the agentic pipeline reached 95.0% top-1 exact match and 100.0% top-3 exact match on a 20-compound benchmark without web or database access. It also says the lift depended on both multi-agent reasoning and the NMR verifier, since a single agent with the verifier scored 65.0% and an agents team without it scored 35.0%.

Google also said it built an interactive workbench with Gemini 4 Argon so chemists can explore spectra, test their own structures and compare close candidates side by side. The company said the tool focuses on the specific peaks and structural features that separate look-alike isomers.

## Sources

- [Transforming raw NMR spectra into precise molecular structures](<https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>)

- [Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data](<https://arxiv.org/abs/2612.28288>)
