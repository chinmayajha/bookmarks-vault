---
uid: "X-477"
title: "ane-native: run models on the Apple Neural Engine from C and C++, 43% faster than CoreML"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Apple Neural Engine"
author: "Paolo"
date: "2026-12-01"
url: "https://x.com/paoloanzn/status/2127807913230209418"
engagement: "50 replies · 153 reposts · 1,583 likes · 1,152 bookmarks · 63.8K views"
followup: "high"
media: "video"
links: ["https://github.com/paoloanzn/ane-native", "https://github.com/aurora-silicon/vane"]
tags: ["apple-neural-engine", "reverse-engineering", "coreml", "c", "on-device-ai", "twitter", "dev-tools-productivity"]
---

# ane-native: run models on the Apple Neural Engine from C and C++, 43% faster than CoreML

**[Open original ↗](https://x.com/paoloanzn/status/2127807913230209418)** · `Paolo` · 2026-12-01 · 50 replies · 153 reposts · 1,583 likes · 1,152 bookmarks · 63.8K views · 🎬 · ⭐ high follow-up

## 💬 Essence

Paolo open sources ane-native. He says the work of gpt-6.2 astra fully unlocked the Apple Neural Engine. You can run model inference on it from C and C++ code without Apple's CoreML framework. He claims it is 43% faster than the same implementation on CoreML. He says the team reverse-engineered the full undocumented ANE system API into a library. In the thread, he says you do not run LLMs on it, because the ANE is made for efficient inference of small models. He also built a scratch research compiler for it. Replies add work. One reader builds a verified optimizing compiler for the ANE (aurora-silicon/vane). Another added speech transcription in a pull request. Two readers ask if it is within Apple's terms and if he used Ghidra. The post does not answer the terms question.

## 💡 Takeaway

A direct path to the ANE for small models. It uses undocumented APIs, so expect breaks on OS updates and check the terms.

## 🔗 Try it

- [https://github.com/paoloanzn/ane-native](https://github.com/paoloanzn/ane-native)
- [https://github.com/aurora-silicon/vane](https://github.com/aurora-silicon/vane)

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 apple-neural-engine, reverse-engineering, coreml, c, on-device-ai, twitter, dev-tools-productivity
