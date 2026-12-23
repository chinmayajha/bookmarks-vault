---
uid: "X-510"
title: "Use Cloudflare WARP on an iPhone in India with wgcf and the WireGuard app"
platform: "Twitter"
category: "Dev Tools & Productivity"
subcategory: "Networking"
author: "Amrit Nigam"
date: "2026-12-19"
url: "https://x.com/AmritNigam2/status/2134212118337773798"
engagement: "16 replies · 5 reposts · 75 likes · 98 bookmarks · 11.8K views"
followup: "medium"
media: "none"
links: ["github.com/ViRb3/wgcf", "one.one.one.one", "apps.apple.com/in/app/wireguard/id1441195209"]
tags: ["cloudflare-warp", "wireguard", "wgcf", "ios", "india", "twitter", "dev-tools-productivity"]
---

# Use Cloudflare WARP on an iPhone in India with wgcf and the WireGuard app

**[Open original ↗](https://x.com/AmritNigam2/status/2134212118337773798)** · `Amrit Nigam` · 2026-12-19 · 16 replies · 5 reposts · 75 likes · 98 bookmarks · 11.8K views

## 💬 Essence

AmritNigam2 says Cloudflare's 1.1.1.1 WARP app is not available in India. He found a free way to use WARP on an iPhone with open-source tools: no jailbreak and no App Store region change. It also works with Mac, Windows and Linux. The steps: install wgcf (the unofficial WARP CLI, ViRb3/wgcf) and qrencode. Run 'wgcf register' and 'wgcf generate --keepalive'. Make a QR code with 'qrencode -o warp.png -s 10 -r wgcf-profile.conf'. Scan it in the WireGuard iOS app. On Windows, install both tools with winget. On Linux, download the wgcf binary and run the same commands. The post has 98 bookmarks and 11.7K views. Replies give other ways: change the App Store region for the download, or get the desktop app from one.one.one.one.

## 💡 Takeaway

wgcf is unofficial, so Cloudflare can change or block it. Check the terms of use first.

## 🔗 Try it

- [github.com/ViRb3/wgcf](github.com/ViRb3/wgcf)
- [one.one.one.one](one.one.one.one)
- [apps.apple.com/in/app/wireguard/id1441195209](apps.apple.com/in/app/wireguard/id1441195209)

**Filed in:** [[Dev Tools & Productivity]] · [[Home]]

🏷 cloudflare-warp, wireguard, wgcf, ios, india, twitter, dev-tools-productivity
