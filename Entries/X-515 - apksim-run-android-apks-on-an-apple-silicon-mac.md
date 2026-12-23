---
uid: "X-515"
title: "apksim: run Android APKs on an Apple Silicon Mac, 4x faster and 15x lighter than the emulator"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Mobile testing"
author: "Alexey Leontyev"
date: "2026-12-20"
url: "https://x.com/Lexleontiev/status/2134758513314238466"
engagement: "34 replies · 168 reposts · 1,898 likes · 2,216 bookmarks · 201.4K views"
followup: "high"
media: "video"
links: ["github.com/aglose/apksim"]
tags: ["android", "apksim", "simulator", "multi-agent", "apple-silicon", "twitter", "dev-tools-productivity"]
---

# apksim: run Android APKs on an Apple Silicon Mac, 4x faster and 15x lighter than the emulator

**[Open original ↗](https://x.com/Lexleontiev/status/2134758513314238466)** · `Alexey Leontyev` · 2026-12-20 · 34 replies · 168 reposts · 1,898 likes · 2,216 bookmarks · 201.4K … · 🎬 · ⭐ high follow-up

## 💬 Essence

Lexleontiev tested the new Android simulator (apksim) for days and calls it a gem for multi-agent development: 4x faster and 15x lighter than the standard emulator, with several simulators in parallel. Mac steps (Apple Silicon only): brew tap android/tap, brew install android-cli, android update, set ANDROID_CLI_APKSIM=1, then run 'android apksim -- app.apk'. The first launch downloads about 600 MB. Linux (x86_64) uses the install script from dl.google.com/android/cli. He notes that it is not announced yet and asks for its roadmap. csinco replies 'Thanks for giving it an early go. Anything we can improve?' Another reader says the original aglose/apksim project is faster and lighter (Apache-2.0, 1.2K stars): no emulator, no VM and no KVM.

## 💡 Takeaway

Good for parallel agent test runs. It is off by default and not officially announced, so expect change.

## 🔗 Try it

- [github.com/aglose/apksim](github.com/aglose/apksim)

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 android, apksim, simulator, multi-agent, apple-silicon, twitter, dev-tools-productivity
