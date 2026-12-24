---
title: "AWS adds third-party guardrails to AgentCore policies"
description: "AWS says AgentCore policy can now invoke third-party guardrail providers at the gateway, making the final allow-or-deny decision outside an agent\u2019s code."
date: 2026-12-24
draft: false
categories: ["Security"]
tags: ["AWS", "AI agents", "AI safety", "Cybersecurity"]
image_alt: "A gateway blocks and filters a request before it reaches an AI agent, using guardrail checks."
image_caption: "AWS extends AgentCore with third-party guardrails"
why_today: "AWS is putting outside security checks directly into AgentCore policy, giving the story immediate relevance for teams already using those providers to screen agent actions."
source_urls: ["https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/"]
origin_urls: ["https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/"]
---

Amazon Web Services said third-party guardrails are now available in Amazon Bedrock AgentCore policy, letting security providers screen agent requests before the platform makes the final allow-or-deny decision. The company said the checks sit at the gateway layer rather than in the agent’s code, and that the decision can also suppress or redact output.

AWS said the feature works with providers that catch prompt injection, sensitive data and harmful content. At launch, it listed five providers: Check Point AI Guardrails, Netskope AI Guardrails, Rubrik Agent Cloud, SentinelOne Prompt Security and Zscaler AI Guard, and said CrowdStrike support is planned.

The company said each provider can have different checks, categories, result formats and configuration options, and told users to review provider documentation before designing policies. It also said policies can combine Amazon Bedrock Guardrails with third-party checks in the same policy.

AWS said that if a provider cannot be reached, times out, rejects credentials or returns an error, the request is denied. It said provider API keys are stored in AgentCore Identity, while policy decisions are recorded in AgentCore Observability and Amazon CloudWatch.

The feature is available now in every AWS Region where AgentCore policy is supported except AWS GovCloud (US), according to AWS. The company said AgentCore policy charges apply to authorization requests, while Amazon Bedrock Guardrails charges apply when checks are invoked; third-party guardrails are also subject to the provider’s own licensing terms.

## Sources

- [Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore](<https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>)
