---
uid: "X-474"
title: "Retrain a tweet-writer LoRA for $2 on Tinker, then run it locally with Ollama at 27 tok/s"
platform: "Twitter"
category: "AI & LLM"
subcategory: "Local fine-tuning"
author: "Nikhil R"
date: "2026-12-02"
url: "https://x.com/rnikhilcom/status/2128147443107946673"
engagement: "9 replies · 6 reposts · 166 likes · 239 bookmarks · 8,996 views"
followup: "medium"
media: "image"
links: ["https://huggingface.co/rnikhilcom/Inkling-2-Mini-tweet-writer-GGUF", "https://rnikhil.com/2026/12/02/playing-with-inkling-mini"]
tags: ["lora", "gguf", "ollama", "tinker", "fine-tuning", "twitter", "ai-llm"]
---

# Retrain a tweet-writer LoRA for $2 on Tinker, then run it locally with Ollama at 27 tok/s

**[Open original ↗](https://x.com/rnikhilcom/status/2128147443107946673)** · `Nikhil R` · 2026-12-02 · 9 replies · 6 reposts · 166 likes · 239 bookmarks · 8,996 views

## 💬 Essence

Jacob Posel's team trained a 3.4B Inkling-2-Mini LoRA on Tinker to write tweets, but the weights were not open. Nikhil R retrained it on Tinker for $2 and merged the LoRA. He made a GGUF and ran it on his Mac with Ollama at about 27 tok/s. A blog post explains how he retrained and merged it, and how to talk to the model, which is not a chatbot. He uploaded only the Q8_0 file (27.8 GB, needs 32 GB or more RAM). He did not want low-bit quants to lose the voice. On 71 unseen test prompts, his model gave 58 clean outputs and the original gave 62. His tweets are slightly longer and sometimes wrong on a fact. One reply tested other builds on a 16 GB M4. A 9.14 GB Q2_K_XL file ran at 18.5 tok/s. An 11.66 GB file ran out of Metal memory.

## 💡 Takeaway

A cheap recipe to clone a closed fine-tune: retrain on your own data, merge the LoRA and convert to GGUF.

## 🔗 Try it

- [https://huggingface.co/rnikhilcom/Inkling-2-Mini-tweet-writer-GGUF](https://huggingface.co/rnikhilcom/Inkling-2-Mini-tweet-writer-GGUF)
- [https://rnikhil.com/2026/12/02/playing-with-inkling-mini](https://rnikhil.com/2026/12/02/playing-with-inkling-mini)

**Filed in:** [[AI & LLM]] · [[Home]]

🏷 lora, gguf, ollama, tinker, fine-tuning, twitter, ai-llm
