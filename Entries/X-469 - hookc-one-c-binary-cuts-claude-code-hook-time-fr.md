---
uid: "X-469"
title: "hookc: one C binary cuts Claude Code hook time from 251 ms to 4 ms"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Claude Code hooks"
author: "A"
date: "2026-12-03"
url: "https://x.com/dreamyskyline/status/2128539761963098374"
engagement: "35 replies · 67 reposts · 1,684 likes · 2,700 bookmarks · 148.5K views"
followup: "high"
media: "image"
links: ["https://github.com/abhaymettu/hookc", "https://code.claude.com/docs/en/hooks"]
tags: ["claude-code", "hooks", "performance", "c", "sqlite", "twitter", "dev-tools-productivity"]
---

# hookc: one C binary cuts Claude Code hook time from 251 ms to 4 ms

**[Open original ↗](https://x.com/dreamyskyline/status/2128539761963098374)** · `A` · 2026-12-03 · 35 replies · 67 reposts · 1,684 likes · 2,700 bookmarks · 148.5K views · ⭐ high follow-up

## 💬 Essence

The post says you can save about 250 ms on each Claude Code bash call. Replace the Python PreToolUse and PostToolUse hooks with one compiled C binary: 251 ms falls to 4 ms on Linux and 2.3 ms on Mac, with the same safety checks. Three more fixes did the rest. Split the session-start checks onto a small cache (5.3 s to 220 ms). Use VACUUM INTO and zstd for SQLite backups, and gate parallel builds on Linux CPU pressure (PSI above 40%). Strip boilerplate from subagent worktree CLAUDE.md files (15.7 KB to 195 B). The self-thread publishes the repo, hookc. It works with your current hooks and gives a bench for settings.json. The GitHub page calls it a native gate that skips the real hook when a call cannot match. It supports Claude Code, Codex CLI, Gemini CLI, Cursor and Antigravity. One reader measured Node hooks at about 66 ms, and 62 ms of that was Node startup.

## 💡 Takeaway

Hook start-up time adds up over thousands of tool calls. Measure your own hooks first, then try the gate.

## 🔗 Try it

- [https://github.com/abhaymettu/hookc](https://github.com/abhaymettu/hookc)
- [https://code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks)

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 claude-code, hooks, performance, c, sqlite, twitter, dev-tools-productivity
