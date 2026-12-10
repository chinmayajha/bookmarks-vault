---
uid: "X-482"
title: "Ask an agent to find implicit state machines, map them and model them in TLA+: 10+ bugs found"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Agent bug finding"
author: "Anton Zolotov"
date: "2026-11-24"
url: "https://x.com/azolotov/status/2125273542568853615"
engagement: "22 replies · 28 reposts · 717 likes · 1,657 bookmarks · 230.7K views"
followup: "high"
media: "none"
links: ["https://youtu.be/w0oOxs0WKNk?t=2557"]
tags: ["tla-plus", "state-machines", "skills", "bug-finding", "agents", "twitter", "ai-llm"]
---

# Ask an agent to find implicit state machines, map them and model them in TLA+: 10+ bugs found

**[Open original ↗](https://x.com/azolotov/status/2125273542568853615)** · `Anton Zolotov` · 2026-11-24 · 22 replies · 28 reposts · 717 likes · 1,657 bookmarks · 230.7K views · ⭐ high follow-up

## 💬 Essence

Anton Zolotov heard Tobi Lütke suggest this on a podcast with David Senra. Ask AI to find the implicit state machines in a codebase, map the states and transitions and build a TLA model to find bugs. Anton asked an agent to fetch the episode and turn that part into a skill. The skill found more than 10 bugs. The codebase has over 3,000 commits, AI wrote it from the start, and agentic review checks each change. He says the skill found bugs that the AI review had not found. When readers asked for the skill, he gave the prompt that he sent to the agent while he washed dishes: download the episode, transcribe it, find the section, turn it into a skill and try it on 3 repos. Replies doubt the claim. One says AI finds 10+ bugs for any prompt. Another asks if 'find me bugs' also works.

## 💡 Takeaway

The method is cheap to copy: make the agent build the skill from the source talk. Compare it with a plain bug-hunt prompt to see the real gain.

## 🔗 Try it

- [https://youtu.be/w0oOxs0WKNk?t=2557](https://youtu.be/w0oOxs0WKNk?t=2557)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 tla-plus, state-machines, skills, bug-finding, agents, twitter, ai-llm
