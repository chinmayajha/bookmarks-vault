---
uid: "X-508"
title: "Google Cloud: seven ways to review a massive agent-written PR (11,000-line example)"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Code review"
author: "Google Cloud Tech"
date: "2026-12-17"
url: "https://x.com/GoogleCloudTech/status/2133604470655180843"
engagement: "38 replies · 189 reposts · 2,004 likes · 3,966 bookmarks · 245.4K views"
followup: "high"
media: "video"
links: ["github.com/GoogleCloudPlatform/devrel-demos/tree/main/agents/repo-walkthrough", "github.com/GoogleCloudPlatform/devrel-demos/pull/1567"]
tags: ["code-review", "agent-generated-code", "large-prs", "gemini", "repo-walkthrough", "twitter", "dev-tools-productivity"]
---

# Google Cloud: seven ways to review a massive agent-written PR (11,000-line example)

**[Open original ↗](https://x.com/GoogleCloudTech/status/2133604470655180843)** · `Google Cloud Tech` · 2026-12-17 · 38 replies · 189 reposts · 2,004 likes · 3,966 bookmarks · 245.4K … · 🎬 · ⭐ high follow-up

## 💬 Essence

A Google Cloud Tech article by ykdojo. Small PRs are still best. Ask first if a PR can be split. If not, slice the review in layers with Gemini. (1) Run several AI reviewers in parallel that vote on severity, and flag only what many agree on. (2) Question the diff in an agent. A sample prompt is 'Why is this state change guaranteed here?' (3) Have the AI write a TESTING.md that lists every test suite and what it proves, then read it first. (4) Use the open-source repo-walkthrough tool to turn the repo or diff into a graph and video. (5) Run visual QA across phone, tablet and laptop viewports with sub-agents. (6) Convert long notes to audio review with a checkbox for each paragraph. (7) Do a final reliability, simplicity and security pass: simplify over-engineered code, remove dead code and unused imports and generate varied test data. The example PR has 11,000 lines in 24 files. Replies argue that nobody can review it alone. They want the PR to show evidence: tests, CI and a clear description.

## 💡 Takeaway

Layer 3 (TESTING.md first) and layer 1 (severity voting) are the cheapest to copy.

## 🔗 Try it

- [github.com/GoogleCloudPlatform/devrel-demos/tree/main/agents/repo-walkthrough](github.com/GoogleCloudPlatform/devrel-demos/tree/main/agents/repo-walkthrough)
- [github.com/GoogleCloudPlatform/devrel-demos/pull/1567](github.com/GoogleCloudPlatform/devrel-demos/pull/1567)

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 code-review, agent-generated-code, large-prs, gemini, repo-walkthrough, twitter, dev-tools-productivity
