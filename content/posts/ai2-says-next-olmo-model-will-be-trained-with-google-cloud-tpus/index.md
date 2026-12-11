---
title: "Ai2 says next Olmo model will be trained with Google Cloud TPUs"
description: "Ai2 said it is training the next Olmo model on Google Cloud TPUs after earlier tests showed the recipe could be reproduced across its own and Google Cloud\u2019s frameworks."
date: 2026-12-11
draft: false
categories: ["Research"]
tags: ["AI", "Google", "Models", "training data"]
image_alt: "Abstract illustration of TPU chips connected to a model block by lines."
image_caption: "Ai2 moves the next Olmo run onto Google Cloud TPUs"
why_today: "Ai2 set out how it is training the next Olmo model and said it will present the methods at NeurIPS in Atlanta on Thursday."
source_urls: ["https://allenai.org/blog/google-cloud-neurips"]
origin_urls: ["https://allenai.org/blog/google-cloud-neurips"]
---

Ai2 said it is training the next version of its Olmo model with Google Cloud as a hardware provider, and said researchers will present methods and findings at NeurIPS in Atlanta on Thursday. The company said the work is tied to a new pretraining run and that it is targeting an early 2027 release for the model.

The collaboration follows earlier work in which Google Cloud’s team reproduced the pretraining and mid-training of Olmo 3 7B using MaxText and Cloud TPUs, according to Ai2. Ai2 said those results matched the evaluation scores from its original PyTorch-based training runs.

Ai2 said the earlier work showed that its training recipe could be carried across frameworks. Before scaling to the full TPU slice, the team converted checkpoints between Ai2’s PyTorch-based Olmo-core and Google Cloud’s MaxText, then ran both trainers with the same data loader and aligned their loss tracking.

In those tests, Ai2 said the two trainers produced matching loss curves and evaluation results, which gave it confidence to continue scaling with MaxText without changing the training data. The company also said it plans to share a fuller picture of the model’s capabilities and training after post-training is finished.

Ai2 said every Olmo release since the first one in February 2024 has included weights, training data and code. It also said the next model’s checkpoints may be made available for noncommercial research through early access requests.

## Sources

- [Training the next Olmo with Google Cloud TPUs](<https://allenai.org/blog/google-cloud-neurips>)
