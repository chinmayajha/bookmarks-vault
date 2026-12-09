---
uid: "X-476"
title: "setup-eatmydata: one GitHub Actions line that makes fsync a no-op for faster database tests"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "CI speed"
author: "Daniel Lockyer"
date: "2026-12-02"
url: "https://x.com/DanielLockyer/status/2128085519448117722"
engagement: "13 replies · 7 reposts · 135 likes · 204 bookmarks · 20.2K views"
followup: "medium"
media: "image"
links: ["https://github.com/lockyer-labs/setup-eatmydata"]
tags: ["github-actions", "ci", "fsync", "sqlite", "postgres", "twitter", "dev-tools-productivity"]
---

# setup-eatmydata: one GitHub Actions line that makes fsync a no-op for faster database tests

**[Open original ↗](https://x.com/DanielLockyer/status/2128085519448117722)** · `Daniel Lockyer` · 2026-12-02 · 13 replies · 7 reposts · 135 likes · 204 bookmarks · 20.2K views

## 💬 Essence

Daniel Lockyer releases setup-eatmydata, a one-line speedup for write-heavy GitHub Actions jobs. The action installs eatmydata and makes fsync() and related calls no-ops for the rest of the job. You lose durability, but CI runners are thrown away. He claims SQLite inserts are 7x faster, MySQL 3x and Postgres migrations 2x. The README has three scopes: env sets LD_PRELOAD for later steps, system writes /etc/ld.so.preload and outlives the job on self-hosted runners, and none only installs it. Replies warn about limits. One says it hides durability bugs and fsync error handling. Another asks about tests that kill the database in the middle of a write. The author says not to use it for that case.

## 💡 Takeaway

Use it on throwaway CI jobs with slow database tests. Do not use it on jobs that test crash recovery or durability.

## 🔗 Try it

- [https://github.com/lockyer-labs/setup-eatmydata](https://github.com/lockyer-labs/setup-eatmydata)

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 github-actions, ci, fsync, sqlite, postgres, twitter, dev-tools-productivity
