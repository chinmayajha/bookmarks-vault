---
uid: "X-506"
title: "keytremor: a MacBook's motion sensor can leak keystrokes (tqbf calls it old news)"
platform: "Twitter"
category: "Tech Industry & News"
subcategory: "Security research"
author: "Thomas H. Ptacek"
date: "2026-12-14"
url: "https://x.com/tqbf/status/2132625860100591905"
engagement: "17 replies · 115 reposts · 617 likes · 325 bookmarks · 62.2K views"
followup: "medium"
media: "none"
links: ["github.com/ds-kimi/keytremor", "github.com/ambilux/SensorLock", "spectrum.ieee.org/side-channel-attack"]
tags: ["side-channel", "macos", "keylogging", "motion-sensor", "security", "twitter", "tech-industry-news"]
---

# keytremor: a MacBook's motion sensor can leak keystrokes (tqbf calls it old news)

**[Open original ↗](https://x.com/tqbf/status/2132625860100591905)** · `Thomas H. Ptacek` · 2026-12-14 · 17 replies · 115 reposts · 617 likes · 325 bookmarks · 62.2K views

## 💬 Essence

Thomas Ptacek (tqbf) calls this '2005 Usenix' work: a motion sensor in a MacBook can be read by every app, and keystrokes can be read from it. He links ds-kimi/keytremor (805 stars, MIT), which says your MacBook can feel what you type through the built-in motion sensor. In the thread, he adds a limit: random apps cannot generally act as keyloggers for every other app, because separating apps is a main job of the operating system. Other links in the thread are an IEEE Spectrum story on an AI that tells what you type from side-channel signals, and ambilux/SensorLock, a macOS menu-bar app for Apple silicon that covers the accelerometer and gyroscope (privacy and security). The post has 62K views.

## 💡 Takeaway

A known class of side channel, now with working code. Treat sensor access like a permission.

## 🔗 Try it

- [github.com/ds-kimi/keytremor](github.com/ds-kimi/keytremor)
- [github.com/ambilux/SensorLock](github.com/ambilux/SensorLock)
- [spectrum.ieee.org/side-channel-attack](spectrum.ieee.org/side-channel-attack)

**Filed in:** [[Tech Industry & News]] · [[Home]]

🏷 side-channel, macos, keylogging, motion-sensor, security, twitter, tech-industry-news
