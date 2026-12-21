---
title: "AWS adds Claude Opus 5.6 and Sonnet 5.6 to Bedrock and Claude Platform"
description: "AWS said it is making Claude Opus 5.6 and Claude Sonnet 5.6 available on Amazon Bedrock and Claude Platform on AWS, with Opus 5.6 also subject by default to 30 days of retention and human safety review."
date: 2026-12-21
draft: false
categories: ["Products"]
tags: ["AWS", "Anthropic", "Claude", "AI safety", "Models"]
image_alt: "Two model blocks on a cloud platform grid beside a safety checklist and retention timer."
image_caption: "AWS adds two Claude models with new access and review terms"
why_today: "The release combines a new model update with specific access and retention rules, including a default 30-day review process for Opus 5.6."
source_urls: ["https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/"]
origin_urls: ["https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/"]
---

AWS said it is making Claude Opus 5.6 and Claude Sonnet 5.6 available on Amazon Bedrock and on Claude Platform on AWS. The company described Opus 5.6 as its most capable Opus model for complex coding and professional work, and Sonnet 5.6 as an upgrade for coding, agent and knowledge work.

The models are available today on Amazon Bedrock through cross-Region inference profiles. AWS said Opus 5.6 is available through the Global, US and AWS GovCloud (US) profiles, while Sonnet 5.6 is available through Global, US, India and AWS GovCloud (US) profiles. Both models are also available through Claude Platform on AWS in North America.

AWS said it provides controls for use of the models on Bedrock, including IAM for access control, CloudTrail for activity records, CloudWatch for metrics and Bedrock Guardrails for content safeguards. The company also said Opus 5.6 can be used with AWS controls on data retention and review.

Anthropic designates Claude Opus 5.6 as a Covered Model, which by default requires retention of prompts and completions for up to 30 days and human safety review. On Amazon Bedrock, AWS personnel conduct that review within the AWS boundary, and users must set the aws\_review retention mode before invoking the model.

AWS said Opus 5.6 also adds support for short videos and animated explainers generated through code, and it said the model improves on vision, spatial awareness, 3D development and physical simulations. The company said scientists can use it to build simulations or fit models to data and then inspect the figures and animations it produces.

## Sources

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS](<https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/>)
