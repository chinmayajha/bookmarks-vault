---
uid: "X-478"
title: "Ora's GGUF cuts Inkling-2-Mini from 18.9 GB to 8.4 GB and keeps 97.9% of accuracy"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Quantization"
author: "Ora Computing"
date: "2026-12-01"
url: "https://x.com/oracomputing/status/2127695420914532806"
engagement: "65 replies · 222 reposts · 2,624 likes · 2,524 bookmarks · 124K views"
followup: "high"
media: "image"
links: ["https://huggingface.co/oracomputing/Inkling-2-Mini-Ora-GGUF"]
tags: ["quantization", "gguf", "llama-cpp", "inkling-2-mini", "moe", "twitter", "ai-llm"]
---

# Ora's GGUF cuts Inkling-2-Mini from 18.9 GB to 8.4 GB and keeps 97.9% of accuracy

**[Open original ↗](https://x.com/oracomputing/status/2127695420914532806)** · `Ora Computing` · 2026-12-01 · 65 replies · 222 reposts · 2,624 likes · 2,524 bookmarks · 124K views · ⭐ high follow-up

## 💬 Essence

Ora Computing compressed Thinking Machines' Inkling-2-Mini (26B MoE) from 18.9 GB to 8.4 GB and keeps 97.9% of its benchmark accuracy. A smaller 7.8 GB version keeps 96.3%. Both run in llama.cpp, with vision. Against Unsloth GGUF files of the same size, Ora scores 97.9% against 95.2% and 96.3% against 93.2%. The largest gain is multi-turn tool calling, at 5.8 points. A KL divergence test shows the Ora output is closer to the original on 76% and 77% of replies. The method gives more bits to the layers that suffer most, inside a fixed file size. It then fine-tunes the quantization scales to match the original. The thread advises reasoning 'none' as a default, and 0.6 for harder tasks. A reply notes that the card defaults reasoning_effort to 0.9, that the vision file adds 642 MB and that vision is not tested. Another reader asks about the ISTA-DASLab IQ3_S file.

## 💡 Takeaway

A strong small build for local use. Test it on your own tasks, because the benchmarks come from the maker.

## 🔗 Try it

- [https://huggingface.co/oracomputing/Inkling-2-Mini-Ora-GGUF](https://huggingface.co/oracomputing/Inkling-2-Mini-Ora-GGUF)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 quantization, gguf, llama-cpp, inkling-2-mini, moe, twitter, ai-llm
