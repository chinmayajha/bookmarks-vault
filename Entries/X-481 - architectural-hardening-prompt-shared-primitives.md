---
uid: "X-481"
title: "Architectural hardening prompt: shared primitives, explicit state machines and Lean or TLA+ proofs"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Agent repo hardening"
author: "Hugo Montenegro"
date: "2026-11-28"
url: "https://x.com/uwwgo/status/2126620868000276729"
engagement: "22 replies · 30 reposts · 879 likes · 1,835 bookmarks · 55.6K views"
followup: "high"
media: "image"
links: ["https://vibestack.fun/"]
tags: ["prompts", "formal-verification", "tla-plus", "lean", "refactoring", "twitter", "ai-llm"]
---

# Architectural hardening prompt: shared primitives, explicit state machines and Lean or TLA+ proofs

**[Open original ↗](https://x.com/uwwgo/status/2126620868000276729)** · `Hugo Montenegro` · 2026-11-28 · 22 replies · 30 reposts · 879 likes · 1,835 bookmarks · 55.6K views · ⭐ high follow-up

## 💬 Essence

Hugo Montenegro says many people share the implicit state machines prompt, and he goes further. He adds formal verification with Lean and TLA+. He tells you to give the prompt to Gemini Neon at xhigh effort and let it run over your codebase. The full text is in the thread. The prompt tells the agent to reduce architectural entropy. It must lift duplicated logic into shared primitives, make implicit state machines explicit and typed, and push I/O to the edges (functional core, imperative shell). It must fix concurrency and lifecycle races, add machine-checked invariants (TLA+, Lean 4, property and chaos tests, CI ratchets), delete dead code and speed up tests and CI. It works in an isolated git worktree without a break to behavior. One reply points to vibestack.fun, which turns TLA+ machines into TypeScript interfaces and Dafny logic. Readers joke that xhigh effort costs a lot.

## 💡 Takeaway

A heavy one-shot prompt for a full refactor with proofs. Run it in a worktree and review every change.

## 🔗 Try it

- [https://vibestack.fun/](https://vibestack.fun/)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 prompts, formal-verification, tla-plus, lean, refactoring, twitter, ai-llm
