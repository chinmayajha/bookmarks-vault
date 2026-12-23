---
uid: "X-498"
title: "Stop Spotlight from indexing repos and agent folders with one Claude prompt"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "macOS performance"
author: "Nicolas Zullo"
date: "2026-12-11"
url: "https://x.com/NicolasZu/status/2131267717785153752"
engagement: "35 replies · 38 reposts · 1,176 likes · 2,734 bookmarks · 109.8K views"
followup: "medium"
media: "none"
links: []
tags: ["spotlight", "macos", "mdfind", "performance", "coding-agents", "twitter", "dev-tools-productivity"]
---

# Stop Spotlight from indexing repos and agent folders with one Claude prompt

**[Open original ↗](https://x.com/NicolasZu/status/2131267717785153752)** · `Nicolas Zullo` · 2026-12-11 · 35 replies · 38 reposts · 1,176 likes · 2,734 bookmarks · 109.8K views

## 💬 Essence

NicolasZu says agentic coding on a Mac makes Spotlight index repos and node_modules again and again. This burns CPU, battery and SSD writes. His prompt asks the agent to: use mdfind to find which code, worktree and AI-app folders (Claude, Codex, T3 Code, Cursor, Antigravity, including ~/Library/Application Support) are indexed, skip hidden dotfiles that already show 0, and show file counts. Then exclude the noisy folders in System Settings, Spotlight, Search Privacy (with Computer Use if available). It must not rename folders to .noindex or use .metadata_never_index. Last, verify with mdfind that the excluded folders show 0 while /Applications stays searchable. He says Spotlight caused sudden CPU spikes on his Mac. Replies say you can do it by hand: exclude the repo root in Spotlight settings. One reader adds a second cause of a full SSD: 158 render bundles of about 1GB each in temp.

## 💡 Takeaway

The audit step is the value. The fix itself takes two minutes by hand: add your repo root to Search Privacy.

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 spotlight, macos, mdfind, performance, coding-agents, twitter, dev-tools-productivity
