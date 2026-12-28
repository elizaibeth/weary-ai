---
title: "AWS previews managed agents for OpenAI models in Bedrock"
description: "AWS previewed Amazon Bedrock Managed Agents for OpenAI, a service that keeps inference and session state on Bedrock while letting tools run on customer-controlled compute."
date: 2026-12-28
draft: false
categories: ["Products"]
tags: ["AWS", "OpenAI", "AI agents"]
image_alt: "A simplified diagram of an AI agent workflow, with a central cloud block connected to a separate compute block."
image_caption: "AWS splits agent control between Bedrock and customer compute"
why_today: "AWS set out a new preview that separates agent inference and session state from tool execution, giving a concrete deployment option for OpenAI models in Bedrock."
source_urls: ["https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/"]
origin_urls: ["https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/"]
---

Amazon Web Services said it is previewing Amazon Bedrock Managed Agents for OpenAI, a service that lets customers build and run stateful, long-running agents with OpenAI models. AWS said inference and session state stay on Amazon Bedrock, while tool execution stays on compute the customer controls. The company said existing identity and permissions apply.

AWS said the preview is available in select regions, though it did not list all of them in the announcement text. It also said there is no separate charge to use the service during preview. Customers pay for OpenAI model inference and for the AWS resources their agents use at standard rates.

The company said the managed offering runs OpenAI’s Codex harness on Amazon Bedrock and takes over tasks such as the agent loop, session history and subagent orchestration. AWS said the system records each step as items that can be inspected. It also said the arrangement is meant to spare customers from building and maintaining the agent loop themselves.

AWS said it built the product based on customer feedback about running agents in production, and said it will continue developing it with that feedback. The company directed users to documentation and a sample repository for more details and continued building.

The announcement also included setup requirements for certain environments, including a runtime with the exec server and specific session-role permissions to invoke and stop the runtime session. AWS said self-hosted environments must start codex exec-server on the host with the environment ID returned when the session is created.

## Sources

- [Introducing Amazon Bedrock Managed Agents for OpenAI (preview)](<https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/>)
