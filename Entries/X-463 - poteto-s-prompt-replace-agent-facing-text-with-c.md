---
uid: "X-463"
title: "poteto's prompt: replace agent-facing text with code, lints and tests, then prove the rest with blind evals"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Agent context hygiene"
author: "lauren"
date: "2026-12-03"
url: "https://x.com/poteto/status/2128595523787431957"
engagement: "588 replies · 2,503 reposts · 23.5K likes · 59.1K bookmarks · 3.0M views"
followup: "high"
media: "none"
links: []
tags: ["agents-md", "evals", "ablation", "context-engineering", "lint", "twitter", "ai-llm"]
---

# poteto's prompt: replace agent-facing text with code, lints and tests, then prove the rest with blind evals

**[Open original ↗](https://x.com/poteto/status/2128595523787431957)** · `lauren` · 2026-12-03 · 588 replies · 2,503 reposts · 23.5K likes · 59.1K bookmarks · 3.0M … · ⭐ high follow-up

## 💬 Essence

Lauren (poteto) says most of the unstructured text in a codebase is a liability. She says that, if you run evals, you can see that this text can hurt model performance. Her prompt audits all agent-facing text, such as AGENTS.md, skills, Cursor rules and architecture docs. Step one lists every file with its size. It marks each claim as restates code (delete), mechanically enforceable (convert to a lint, check or test, then delete the prose), or irreducible judgment (keep it only if it is short). Step two moves rules into CI and shrinks the root instructions. Step three runs a blind ablation eval. It uses one or two real tasks, a prune rule set before the run, and three isolated runs for each of three setups: full text, domain-only text and minimal root text. A separate judge model grades the blinded diffs. Step four reports a scorecard and deletes text that fails. Replies say that the prompt costs many tokens. Many readers tag bots to run it.

## 💡 Takeaway

Treat agent docs as a cost, not a gift. Test each file in a blind eval and keep only the text that earns its place.

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 agents-md, evals, ablation, context-engineering, lint, twitter, ai-llm
