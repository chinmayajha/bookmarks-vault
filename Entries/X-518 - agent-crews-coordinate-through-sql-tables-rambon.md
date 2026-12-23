---
uid: "X-518"
title: "Agent crews coordinate through SQL tables: Rambone's summary of an Anthropic post"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Agent swarms"
author: "Rambone"
date: "2026-12-21"
url: "https://x.com/vinrambone/status/2135054329060966471"
engagement: "42 replies · 83 reposts · 2,330 likes · 2,939 bookmarks · 166.4K views"
followup: "high"
media: "none"
links: ["claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2"]
tags: ["multi-agent", "sql", "agent-coordination", "orchestrator", "anthropic", "twitter", "ai-llm"]
---

# Agent crews coordinate through SQL tables: Rambone's summary of an Anthropic post

**[Open original ↗](https://x.com/vinrambone/status/2135054329060966471)** · `Rambone` · 2026-12-21 · 42 replies · 83 reposts · 2,330 likes · 2,939 bookmarks · 166.4K views · ⭐ high follow-up

## 💬 Essence

Rambone summarizes an Anthropic post, 'Safely scaling multi-agent teams with Claude Fable 5.2', in answer to a question from Pontus Karlsson about agent-to-agent communication. Rambone says thousands of agents in an environment with only git and Postgres found the best way to coordinate: SQL tables named announce, assign, notes, subtasks and landed (his words). The orchestrator used them to delegate without overlap and without spending tokens on agent-to-agent chat, because all agents read and write one database. The blog confirms the main design: a database with an announce table for instructions, a notes table, and a subtasks table, where a captain in each crew posts a plan and splits work into tasks. It does not repeat all of Rambone's details (git, Postgres, 'thousands'). Tip: this works in any harness. Start a temporary SQL database and point every sub-agent at it through the orchestrator. A reply says he did the same for six months with a SQLite message bus across several chatbots.

## 💡 Takeaway

A cheap pattern: one shared database replaces agent chat. Start with a temporary SQLite file.

## 🔗 Try it

- [claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2](claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 multi-agent, sql, agent-coordination, orchestrator, anthropic, twitter, ai-llm
