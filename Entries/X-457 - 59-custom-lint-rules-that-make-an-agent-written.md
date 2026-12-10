---
uid: "X-457"
title: "59 custom lint rules that make an agent-written codebase enforce its own architecture"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Agent lint rules"
author: "Rajat Gupta"
date: "2026-12-08"
url: "https://x.com/0xRajat/status/2130248604271161623"
engagement: "56 replies · 30 reposts · 638 likes · 1,346 bookmarks · 55.9K views"
followup: "high"
media: "none"
links: []
tags: ["lint-rules", "eslint", "agents", "code-quality", "architecture", "twitter", "dev-tools-productivity"]
---

# 59 custom lint rules that make an agent-written codebase enforce its own architecture

**[Open original ↗](https://x.com/0xRajat/status/2130248604271161623)** · `Rajat Gupta` · 2026-12-08 · 56 replies · 30 reposts · 638 likes · 1,346 bookmarks · 55.9K views · ⭐ high follow-up

## 💬 Essence

Rajat Gupta says custom lint rules are one of the best ways to scale code quality with coding agents. He lists 59 rules in seven groups. Architecture: no business logic in controllers, no circular dependencies, no cross-layer imports. Database and performance: no queries in loops, no select *, pagination, no unbounded promise concurrency. Security: authorization middleware, schema validation at API boundaries, no secrets in code. Reliability: no empty catch blocks, idempotency keys for payments, structured logging. Design: no arbitrary Tailwind values, accessible labels. Code quality: no ts-ignore, no skipped tests without an issue, branded IDs. AI applications: no LLM calls outside a shared gateway, token budgets for agent loops, permission checks for destructive tools. His self-thread says to use TypeScript, ESLint custom AST rules and no-restricted-imports. He prefers lint to long markdown files, so the linter catches violations and the agent builds. One reader adds a rule: agents must not write into immutable checkpoints.

## 💡 Takeaway

A ready checklist of enforceable rules for agent-heavy repos. Pick the rules that match your stack and write them as custom lint checks.

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 lint-rules, eslint, agents, code-quality, architecture, twitter, dev-tools-productivity
