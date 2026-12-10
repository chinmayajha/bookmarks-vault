---
uid: "X-461"
title: "Golden-paths prompt: prove that no change can break your core user flows (TLA+, tests, lint, CI)"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Agent repo hardening"
author: "BOOTOSHI 👑"
date: "2026-12-06"
url: "https://x.com/KingBootoshi/status/2129532783521616088"
engagement: "44 replies · 47 reposts · 1,115 likes · 2,346 bookmarks · 79.1K views"
followup: "high"
media: "none"
links: ["https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md"]
tags: ["golden-paths", "formal-verification", "tla-plus", "agents-md", "ci", "twitter", "ai-llm"]
---

# Golden-paths prompt: prove that no change can break your core user flows (TLA+, tests, lint, CI)

**[Open original ↗](https://x.com/KingBootoshi/status/2129532783521616088)** · `BOOTOSHI 👑` · 2026-12-06 · 44 replies · 47 reposts · 1,115 likes · 2,346 bookmarks · 79.1K views · ⭐ high follow-up

## 💬 Essence

KingBootoshi shares a one-time setup prompt that locks the golden user paths of a codebase, so no later change can break them. He credits poteto and Alex Lavaee. The prompt has seven steps. One: audit and list the golden paths, with one agent for each path. Two: keep one source of truth. Three: write a TLA+ and TLC spec for each path, with a broken config that must fail, and a drift lock from spec to code. Four: write one end-to-end test for each path, run only the tests for changed paths, and add fuzz tests at input boundaries. Five: write ADRs with the base laws. Six: turn each ADR into a lint rule and a CI check that nobody can skip. Seven: rewrite AGENTS.md as one lean file. A bonus tip uses the create-verification-skill from pstack. The prompt goes to a project lead that runs subagents in parallel. One reply says it belongs in AGENTS.md. He answers that it is a one-time prompt, which also updates AGENTS.md.

## 💡 Takeaway

A full recipe to protect core flows in a vibe-coded product. Run it once per repo, then let CI enforce the rules.

## 🔗 Try it

- [https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 golden-paths, formal-verification, tla-plus, agents-md, ci, twitter, ai-llm
