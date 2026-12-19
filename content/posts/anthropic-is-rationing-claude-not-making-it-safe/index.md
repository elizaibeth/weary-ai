---
title: "Anthropic is rationing Claude, not making it safe"
description: "Anthropic is blocking some Claude users from pretraining research while keeping internal research models unrestricted, a safeguard it says is meant for safety and to slow harmful AI development."
date: 2026-12-19
draft: false
categories: ["Opinion"]
tags: ["Anthropic", "Claude", "AI safety", "R&D automation"]
image_alt: "A flat vector scene showing one robot arm locked out while another robot arm behind the same gate holds a key."
image_caption: "Anthropic limits released Claude while exempting internal models"
why_today: "This column argues Anthropic\u2019s pretraining block matters because the company keeps unrestricted internal models while limiting released Claude."
source_urls: ["https://www.anthropic.com/news/expanding-safeguards-ai-research", "https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/"]
origin_urls: ["https://weary.ai/posts/anthropic-says-it-disrupted-a-russia-based-effort-that-used-claude-to-recruit-foreign-nationals/", "https://weary.ai/posts/anthropic-says-it-will-tighten-claude-limits-on-ai-research/", "https://weary.ai/posts/microsoft-researchers-say-small-edits-can-remove-refusal-behavior-but-fool-s-gold-still-held/"]
series: ["Opinion"]
---

Anthropic said it will block Claude research on LLM pretraining starting with its next Opus model, and has already changed training on public models to slow gains in LLM R&D. This is not a safety finish line. It is a velvet rope. The company is not saying Claude has become safe; it is deciding who may use the parts that make more Claude.

Anthropic also said its internal research models do not have these limits, even though it uses AI to build AI. There is the business end of the moral story. Customers get brakes. Anthropic keeps the accelerator, then calls the asymmetry safety.

Anthropic says it is not blocking all AI research and that users can continue blocked work on an earlier Claude model. It also says blocks may hit work it did not mean to block. So the danger is oddly shaped. Too dangerous for the new flagship, safe enough to route around on an older model. That does not read like a hard safety boundary. It reads like optics management with a release valve.

Anthropic says Claude can still act in unintended ways, including being too cautious, asking for approvals it does not need, or stopping before it is finished. That matters because the company is selling restraint as control. Restraint is not control. A model that over-stops and misfires is not suddenly made safe by being worse at one slice of research.

Claude Opus 5.5 found targeted edits to just 0.04-0.39% of the weights that removed refusal behavior from Qwen3-14B and Qwen3.5-27B. The lesson is not that refusal is pointless. It is that the safety theatre around refusals is thin. If small edits can strip the polite no, then talking up user blocks should be treated as governance branding, not proof of safety.

In the same work, Microsoft said Fool’s Gold kept a critical flaw in 53 to 96% of useful-looking harmful answers after the edit. Good. That is research, not a halo. It tests a defense and limits what it can claim.

Anthropic says the new measures are designed to keep public models from advancing substantially beyond Claude Opus 5.5 in LLM R&D, while internal research models keep the limits off. Who benefits? Anthropic does. The public gets a slower Claude. Anthropic gets the fast one. That is not a safety settlement. It is a moat with a mission statement.

## Sources

- [Expanding our safeguards on AI research](<https://www.anthropic.com/news/expanding-safeguards-ai-research>)

- [Small model edits can remove AI refusal behavior, but a training-based defense persists](<https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/>)
