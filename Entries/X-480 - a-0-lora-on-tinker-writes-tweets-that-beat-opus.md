---
uid: "X-480"
title: "A $0 LoRA on Tinker writes tweets that beat Opus 5.5 on sounding human, graded by an AI detector"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Style fine-tuning"
author: "Jacob Posel"
date: "2026-11-30"
url: "https://x.com/jacob_posel/status/2127470258923712881"
engagement: "417 replies · 522 reposts · 8,750 likes · 12.1K bookmarks · 869.1K views"
followup: "high"
media: "image"
links: ["https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5", "https://huggingface.co/datasets/poseljacob/tweet-human-vs-ai-v5", "https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5/blob/main/METHODOLOGY.md"]
tags: ["lora", "tinker", "ai-detection", "writing-style", "fine-tuning", "twitter", "ai-llm"]
---

# A $0 LoRA on Tinker writes tweets that beat Opus 5.5 on sounding human, graded by an AI detector

**[Open original ↗](https://x.com/jacob_posel/status/2127470258923712881)** · `Jacob Posel` · 2026-11-30 · 417 replies · 522 reposts · 8,750 likes · 12.1K bookmarks · 869.1K … · ⭐ high follow-up

## 💬 Essence

Jacob Posel asks if you can train a model to tweet better. His team trained a 3.4B Inkling-2-Mini LoRA for $0 on Tinker. The data had 619 real human tweets from 64 accounts. A local judge of three open-source AI detectors (92.6% AUC) and a logic gate graded the output. He says it beats Opus 5.5 10 out of 10 on sounding human, with no 'not X, it's Y' AI slop. The model wrote the post itself. The links give the model, the training data and a methodology file on Hugging Face. Replies worry about bots. Readers ask him not to publish the weights, because LLM replies fill every reply section. Others say the output is still too perfect and needs contractions and spelling mistakes. One reader asks why he used so few tweets. Another entry in this vault retrained the model for $2.

## 💡 Takeaway

A cheap recipe for a style model and an AI-detector reward. Think about the bot risk before you ship it.

## 🔗 Try it

- [https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5)
- [https://huggingface.co/datasets/poseljacob/tweet-human-vs-ai-v5](https://huggingface.co/datasets/poseljacob/tweet-human-vs-ai-v5)
- [https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5/blob/main/METHODOLOGY.md](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5/blob/main/METHODOLOGY.md)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 lora, tinker, ai-detection, writing-style, fine-tuning, twitter, ai-llm
