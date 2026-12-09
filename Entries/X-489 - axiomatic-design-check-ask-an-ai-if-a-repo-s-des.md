---
uid: "X-489"
title: "Axiomatic design check: ask an AI if a repo's design matrix is lower triangular"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Code design audit"
author: "goldengrape"
date: "2026-11-26"
url: "https://x.com/goldengrape/status/2125757143051809049"
engagement: "57 replies · 90 reposts · 1,328 likes · 2,169 bookmarks · 84.1K views"
followup: "medium"
media: "none"
links: []
tags: ["axiomatic-design", "coupling", "architecture", "refactoring", "code-review", "twitter", "dev-tools-productivity"]
---

# Axiomatic design check: ask an AI if a repo's design matrix is lower triangular

**[Open original ↗](https://x.com/goldengrape/status/2125757143051809049)** · `goldengrape` · 2026-11-26 · 57 replies · 90 reposts · 1,328 likes · 2,169 bookmarks · 84.1K views

## 💬 Essence

The goldengrape post (X translated it from Chinese) gives a quick coupling test. Give any open-source project link to ChatGPT or Gemini. Ask it to list the functional requirements and do an MIT Axiomatic Design analysis. Then ask whether the design matrix is lower triangular. Only a lower triangular or diagonal matrix is uncoupled. A strongly coupled project is like an old pirate ship that must turn the whole ship to fire a cannon. He says t3 code is a total mess. In the thread, a design matrix full of X marks killed his wish to refactor, so he will let an agent do it. A lower triangular result makes maintenance easy. A diagonal result lets you swap parts on the fly. Two readers ran the test on their own projects, and one says his is still not strictly lower triangular. Another reader says he made a generator for clean, modular and tested code.

## 💡 Takeaway

A cheap architecture review you can run on any repo. The result is only as good as the model's analysis, so check the matrix yourself.

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 axiomatic-design, coupling, architecture, refactoring, code-review, twitter, dev-tools-productivity
