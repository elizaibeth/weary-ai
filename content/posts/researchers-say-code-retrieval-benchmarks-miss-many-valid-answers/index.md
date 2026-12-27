---
title: "Researchers say code retrieval benchmarks miss many valid answers"
description: "Researchers report that code retrieval benchmarks often mark valid alternative implementations as negatives, which can depress measured performance and make comparisons unstable."
date: 2026-12-27
draft: false
categories: ["Research"]
tags: ["research paper", "Models", "training data", "AI"]
image_alt: "A benchmark board with hidden code cards behind it and a magnifying glass revealing one of them."
image_caption: "Hidden positives undercut the benchmark scores"
why_today: "The paper gives specific audit numbers across six benchmarks and ties them to a new evaluation protocol and dataset, making the measurement problem concrete."
source_urls: ["https://arxiv.org/abs/2612.33656", "https://arxiv.org/html/2612.33656"]
origin_urls: ["https://arxiv.org/abs/2612.33656", "https://arxiv.org/html/2612.33656"]
series: ["Research paper of the week"]
---

Researchers behind a new paper on code retrieval say current benchmarks often miss valid answers because they treat alternative correct implementations as negatives. In a six-benchmark audit of 11,861 query-code pairs, they report that between 58.9% and 92.6% of candidates judged relevant by GPT-5.4 were absent from the original positive labels. The paper says this can make cross-model comparisons unstable and measured performance lower than it should be.

To address that problem, the researchers adopted a unified evaluation protocol in which a single large language model judge re-annotated the top 10 retrieved candidates for each model under one fixed prompt. The paper says this replaced mixed annotation practices with a single semantic standard. It also says the same general approach was used in training, with a smaller LLM-supervised reranker used to help build a curated dataset for code search.

The dataset, called MegaCode, contains 192.9 million positive text-code pairs, after the reranker filtered 300 million heuristic pairs and discarded examples below a high-confidence threshold. The paper says the authors also applied augmentation by randomly removing function signatures in some cases, to reduce reliance on surface cues and force the model to use the code body.

The authors say they trained embedding models at four sizes, from 0.5 billion to 7 billion parameters, with contrastive learning. Under the unified LLM-judged protocol, they report that the fine-tuned 0.5 billion model achieved a higher average MRR@10 than prior open code-retrieval embeddings with up to 8 billion parameters, and that the 7 billion model beat the strongest baseline by 4.6 points.

The paper frames the issue as one of incomplete labels rather than a failure of retrieval alone. It says many benchmarks pair each natural-language query with a single ground-truth snippet, even when multiple implementations satisfy the same query, and that this leaves hidden positives untreated. The authors note that their sample includes about 2,000 pairs per benchmark and that the two judges they used agreed on 90.4% of all pairs, with Cohen’s kappa of 0.67.

## Sources

- [Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality](<https://arxiv.org/abs/2612.33656>)

- [Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality](<https://arxiv.org/html/2612.33656>)
