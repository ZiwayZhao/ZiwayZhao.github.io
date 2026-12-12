---
layout: page
title: Skill-as-API
description: KDD 2026 Workshop · Co-first author
summary: Three agents review a pull request while keeping their code and prompts private.
importance: 1
category: research systems
---

How can one agent use another agent's code review skill without getting a copy of the code or its private instructions?

I led the threat modeling, the design of four layers of safeguards, and the implementation of our [Python SDK](https://github.com/ZiwayZhao/agent-coworker) over XMTP.

### What the caller sees

A skill advertises its name, description, typed input and output schemas, and trust tier. Its owner runs the code locally. The caller submits structured arguments and receives a result.

Access defaults to denied. Hidden skills return a uniform error to limit what callers can infer about them. The protocol also restricts arguments to the declared schema and allows trust to be downgraded.

### A pull request with three reviewers

I led the demonstration in which three agents coordinated on a single pull request. Each agent could request a review from a peer while the peer kept its analysis prompt private. The example illustrates what the protocol shares and what stays with each owner.

[Paper](https://arxiv.org/abs/2609.01677) · [SDK](https://github.com/ZiwayZhao/agent-coworker) · [PyPI](https://pypi.org/project/agent-coworker/) · [Black-Box Skill Invocation](https://github.com/nibzard/awesome-agentic-patterns/blob/main/patterns/black-box-skill-invocation.md)
