---
uid: "X-456"
title: "Unhobbling agent harnesses: Anthropic's anti-patterns and the harness-audit command"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Agent harness design"
author: "ClaudeDevs"
date: "2026-12-08"
url: "https://x.com/ClaudeDevs/status/2130377920824877172"
engagement: "379 replies · 1,351 reposts · 13.8K likes · 27.1K bookmarks · 2.8M views"
followup: "high"
media: "image"
links: ["https://claude.dev/blog/unhobbling-agent-harnesses/"]
tags: ["claude", "agents", "harness", "prompt-engineering", "skills", "twitter", "ai-llm"]
---

# Unhobbling agent harnesses: Anthropic's anti-patterns and the harness-audit command

**[Open original ↗](https://x.com/ClaudeDevs/status/2130377920824877172)** · `ClaudeDevs` · 2026-12-08 · 379 replies · 1,351 reposts · 13.8K likes · 27.1K bookmarks · 2.8M … · ⭐ high follow-up

## 💬 Essence

ClaudeDevs posts a blog by Lance Martin (8 Dec 2026, 8-minute read) about harness anti-patterns that limit Claude. The blog also gives two commands, harness-audit and prompt-audit, in the claude-api skill. They find and fix the problems. The four themes are: patch a gap Claude no longer has, tell Claude how to solve problems, hide or distort resource signals, and add or remove structure. The first example is the 'verification ritual', such as 'double-check your work'. Opus 5 and later models check their own work without a request, so Anthropic now recommends removal. On a support-desk benchmark, a ritual told Opus 5.5 to look up an order again. It raised cost by about 23% per ticket and gave no gain. Replies are angry more than technical. Users report that Claude ignored an undo request. Others blame the system prompt or ask how many tokens the guardrails use.

## 💡 Takeaway

Remove old verification and review steps from your prompts, and test the cost change. Run harness-audit on your own agent.

## 🔗 Try it

- [https://claude.dev/blog/unhobbling-agent-harnesses/](https://claude.dev/blog/unhobbling-agent-harnesses/)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 claude, agents, harness, prompt-engineering, skills, twitter, ai-llm
