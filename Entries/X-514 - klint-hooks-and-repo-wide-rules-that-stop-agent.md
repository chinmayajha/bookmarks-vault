---
uid: "X-514"
title: "klint: hooks and repo-wide rules that stop agent code from becoming 40-argument functions"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Agent guardrails"
author: "Richard Kovacs"
date: "2026-12-20"
url: "https://x.com/rchardkovacs/status/2134614012801307133"
engagement: "4 reposts · 25 likes · 100 bookmarks · 7,103 views"
followup: "medium"
media: "none"
links: ["github.com/konvert7/klint"]
tags: ["klint", "hooks", "lint-rules", "vibe-coding", "code-quality", "twitter", "dev-tools-productivity"]
---

# klint: hooks and repo-wide rules that stop agent code from becoming 40-argument functions

**[Open original ↗](https://x.com/rchardkovacs/status/2134614012801307133)** · `Richard Kovacs` · 2026-12-20 · 4 reposts · 25 likes · 100 bookmarks · 7,103 views

## 💬 Essence

markessien says that after weeks of coding with the Claude Code UI, he opened VS Code and found functions with over 40 arguments and tangled loops. rchardkovacs replies that this happens because you have no hooks and no repo-wide deterministic policy rules. He solved it months ago, and the fix costs nothing. He suggests klint, 'the bridge between vibe coding and agentic engineering' (konvert7/klint, MIT). He admits that business logic is not always correct, but you can prevent unreadable and complex code. klint is a small project (11 stars, last push 15 Dec).

## 💡 Takeaway

The point is right: enforce code shape with hooks and lint rules, not with prompts. Try klint or write your own rules.

## 🔗 Try it

- [github.com/konvert7/klint](github.com/konvert7/klint)

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 klint, hooks, lint-rules, vibe-coding, code-quality, twitter, dev-tools-productivity
