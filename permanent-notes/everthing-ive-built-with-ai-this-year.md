---
title: Everything I've built with AI this year
publish_date: 2026-07-18
last_updated: 2026-12-12
description: Everything I've built with AI this year
status: live
tags:
  - ai
  - journal
---
I already talked about my AI anxiety in [leaning-into-the-vibes](permanent-notes/leaning-into-the-vibes.md), but despite all these mixed feelings I've doubled down on using AI at work and on side projects. It's been game-changing, addictive and mind-blowing.

*This started as a half-year recap in July. I've kept adding to it as the year went on, so it now covers the whole of 2026.*

My current AI setup is Ghostty, herdr and OpenCode, powered by whatever latest model is out. I've added Claude Code to the rotation too, mostly so I can make it talk (more on that below).

Watching everything play out on X, it's easy to feel like you're falling behind and be overwhelmed with every new development. I've found some solace in just moving at my own pace and incrementally adopting new skills and MCPs as and when I need them. I've not built anything mind-blowing like the demos you see online, but I've been incredibly productive with building personal software _I_ need, and scratching that side project itch in between the chaos of parenting.

We're at the end of the year now, so I want to take a look back at all the weird and wonderful things I've been able to build with AI.

## Chonk Poker

For jokes at work we started planning our tickets with using the [chonk scale](https://duckduckgo.com/?q=chonk+scale&ia=images&iax=images) . We were doing it via google meet and counting to three. It wasn't sophisticated and we kept forgetting which chonk size was referred to what. So made a proper app for us to use during our refinement sessions that mapped the chonks to the fibonacci sequence.

Built with xstate, tanstack start, cloudflare d1 /do / workers. This was my Opus 4.6 moment.

![](attachments/rec_1.gif)

[demo](https://chonk-poker.chiubaca.com/) | [github](https://github.com/chiubaca/chonk-poker)

## Mecha Portfolio

![](attachments/mecha-screenshot.png)

Pretty silly project trying to get an LLM to create gundam wing with just three.js shapes and not actually using a 3d model. Opus did the best job, but it still looks pretty goofy.

[demo](https://mecha.chiubaca.com/) | [github](https://github.com/chiubaca/mecha-portofolio)


## Quick Peer Cam

I needed a baby cam and I didn't want to download a dodgy app. I vibe coded one in a pinch. It uses WebRTC so it's a peer-to-peer connection between the broadcaster and viewers. One of the weirdest parts of this was the LLM calling an undocumented TURN server by Google that is completely open to use (`stun:stun.l.google.com:19302`).

[demo](https://quick-peer-cam.chiubaca.workers.dev/) | [github](https://github.com/chiubaca/quick-peer-cam)


## Lets Play Big Two 

For no real good reason, I decided to port my Astro [big-two-app](https://github.com/chiubaca/big-two-app) and [big-two-utils](https://github.com/chiubaca/big-two-utils) into a mono repo and rebuild it all again with tanstack-start and Cloudflare durable objects. It works exactly the same. I don't really know what I was trying to achieve with this. However one great thing about it all being in a mono repo now is that it's going to be much simpler to steer AI to make some big sweeping refactors. I want to incorporate a rules configuration system and a new AI single player.

[demo](https://big-two.chiubaca.com/) | [github](https://github.com/chiubaca/lets-play-big-two)

That plan worked, and I'll come back to it later.

## Obsidian Plugins

My Obsidian vault is tightly coupled to my personal blog [chiubaca.com](https://chiubaca.com). I had this idea for a [/memories](https://chiubaca.com/memories/) path where I would curate my absolute favourite pictures from terabytes of photos in OneDrive. Leaning into exif data seemed like an elegant way to introduce a sidecar object for metadata. I vibed a new Obsidian plugin that let me tweak exif data inside my vault. I got a bit carried away and also added a map view for when photos have geolocation too.

[obsidian plugin](https://community.obsidian.md/plugins/exif-editor) | [github](https://github.com/chiubaca/obsidian-exif-editor)

## Clawed Club & Tangent Newsletter

I got very carried away with OpenClaw and Hermes. As an experiment I thought it would be interesting to see if I could grow an audience in two months using OpenClaw as a marketing assistant and newsletter curator. Spoiler alert, I failed miserably.

I vibed both of these newsletter websites. clawed.club was built with OpenClaw, which was an OpenClaw centric website, with latest AI headlines written by OpenClaw but curated by myself. I simply gave it a link and it would add it to the newsletter with some copy. I eventually jumped ships from OpenClaw to Hermes and decided an OpenClaw centric website was not what I wanted to do. So I built Tangent, which was going to be a tech newsletter around stuff _I_ liked.

The big problem is, nobody likes AI written content. So I've now binned both of these projects. The foundations of Tangent are still there for me to pick up, but I will never write the content with AI.
 
[clawed.club](https://clawed.club/) | [tangent](https://newsletter.chiubaca.com/)


## shibes.lol data migration 

[shibes.lol](https://shibes.lol/) was built pre-AI. The homepage has a gallery that showed the 50 latest community shibas, but the database holds over 10,000 shiba images. For ages I wanted to build an infinite scroll to see "endless" shibas. I used AI to build this for me with Tanstack infinite scroll, it worked perfectly, except I wasn't happy. I wanted Pinterest style masonry infinite scrolling but this had a tough technical challenge to solve. An infinite scroll loads images faster than they can load so you either need a skeleton or a blurred image, but this placeholder needs to know the dimensions of the image upfront. I used Claude to write a script to scan every image in cloudflare R2 and write this dimension back to its image ref stored in D1. This meant when I was calling the image ref I had the dimensions in the same request which let me map the placeholder image perfectly to the real image.


[website](https://shibes.lol/) | [github](https://github.com/chiubaca/shibes.lol)


## Chiubaca Aura (vs code theme)

Using Hermes. I got it to read every retrospective and note in my Obsidian vault. This is over 8 years of content. I asked it to explain what kind of person I am to me, then synthesise what colours these map to. It was quite profound.

```
- **Amber** — the warmth of a new dad writing poetry at 4am
- **Midnight blue** — the late nights, the depth, the "tinker until 2am" energy
- **Electric thread** — that curiosity that runs through everything you build
```


I asked it to build a VS Code theme from this, and naturally, I love it. It's been my daily driver for most of this year.

 [vscode marketplace](https://marketplace.visualstudio.com/items?itemName=chiubaca.chiubaca-aura ) | [github](https://github.com/chiubaca/chiubaca-aura)

---

## The second half of this year

Things things didnt slow down after summer, the tools just kept getting better and built even more stuff...

## Roshi

I wanted to see if I could build my own general-purpose assistant. Not a wrapper around someone else's chat app, but my own thing, with my own conversations and my own tools.

Roshi is a voice-and-text personal assistant running entirely on Cloudflare. Every conversation is a Durable Object with its own SQLite storage, the conversation list lives in D1, and the model is Workers AI with tool calling. It can search the web, use a browser, and keep multiple threads going. It listens and talks back too, which is still the part that feels like magic.

It isn't trying to be a product. It's my assistant. But building it taught me more about agent state, tool boundaries and testing than anything else I've made this year.

![Roshi waiting for a new question](attachments/roshi.png)

[github](https://github.com/chiubaca/roshi)

## CoasTTY

CoasTTY is the [poolsuite.net](https://poolsuite.net/) clone I've wanted to make for years, except it runs in the terminal.

It's a fake desktop environment called WAVE OS. There's a radio app (COAST.FM), a text editor, an image viewer, a webcam app that turns you into ASCII, and a small 3D demo. The radio plays curated lofi and chill stations from Audius, and it has three visualisers: a 2D spectrum, some sculpted 3D prisms, and a blob I called the Nacre orb that deforms to the music.

It's built with OpenTUI and Effect.ts, which was half the point of the exercise. I wanted to learn Effect properly, and building a fake operating system with typed effects, layers and atoms was a much better teacher than another todo app. It ships as a single binary for macOS and Linux with an install script, so you can boot it up and pretend you're working.

![CoasTTY running in the terminal with the COAST.FM player and Nacre visualiser](attachments/coastty.png)

[github](https://github.com/chiubaca/coastty)

## Gunfishing → Gun Fishing 64

*It's since become **Gun Fishing 64** (repo: `GunFishing64`) — a late-90s-style low-poly angler on Hookfin Isle, with a detachable rod and a fish gun called Pewppy.*

I've now reinvented this game at least three times this year. Four if you count the April evening experiment — a cute 3D fishing game with fish-gun turrets that never went anywhere but planted the idea.

The first proper version was **Gunfishers** in September: a browser survival game about fishing for gunfish. You get 15 minutes, a rod, and a growing arsenal of fish that are also firearms. Catch fish to reload, fight monsters, decide what gear is worth risking, and go again. Built with Three.js, procedural art, a full day/night cycle and no external assets. It was a first playable that proved the loop.

The second was **Verdant Hollow** in October. Same loop, rebuilt around a proper world: a top-down exploration and fishing mode, a third-person combat mode, landmarks, supply caches, waves of monsters and autonomous gunfish defenders. A bigger sandbox, with mobile controls and waves that didn't stop just because you switched cameras.

The third is **Gun Fishing 64**, which is what it is now. I went back to the character: a late-90s-style low-poly angler exploring Hookfin Isle with a detachable rod and a fish gun called Pewppy. Still Three.js, but now built around a Blender character pipeline — a 2,078-triangle cartridge-edition model, 18 joints, 24fps Idle/Walk/Run loops and a shared 256×128 texture atlas — with an animation viewer, an island to wander and eight golden fish to find.

The whole thing exists because I wanted to see if I could make a game that felt like a game, not a tech demo. Three reinventions later I'm still not sure it's a game, but I'm having fun finding out.

![Hookfin Isle, the Gun Fishing 64 overworld](attachments/gunfishing64-hookfin-isle.jpg)

![The Gun Fishing 64 angler with his rod](attachments/gunfishing64-hero.png)

![Running through Hookfin Isle with Pewppy](attachments/gunfishing64-runshoot.gif)

The latest build also has a CRT mode with a live fine-tune panel — character and island CRT, ink, contrast and colour, plus toggles for landmarks, trees, fish and the painted sea:

![Hookfin Isle with the CRT fine-tune panel](attachments/gunfishing64-crt-world.png)

![The angler model with the CRT treatment, side by side with the clean render](attachments/gunfishing64-crt-models.png)

[github](https://github.com/chiubaca/gunfishing)

## Teaching an agent to model: The Angler

This might be the most fun I've had building anything this year.

The Angler is the protagonist of Gunfishers: a chibi action-fishing boy with a cap, a vest and an unreasonable amount of equipment. I didn't model him by hand in the traditional sense. I built a pipeline of Blender Python scripts and review loops, then worked with an agent to iterate through four versions until the silhouette, palette and rig were right. The scripts build the mesh, paint the texture atlas, generate turnarounds, register the paint and check the export. I'd look at the renders, give notes, and go again.

Blender Eevee, cel-shaded, about 3.2 heads tall, game-ready GLB. The part I'm happiest with is that it's consistent: the turnaround, the in-game viewer and the field guide all show the same character.

![The Angler orthographic turnaround](attachments/angler-turnaround.png)

![The Angler technique isolator](attachments/angler-game.png)

The latest Gun Fishing 64 character sheets:

![Gun Fishing 64 character turnaround](attachments/gunfishing64-turnaround.png)

![Gun Fishing 64 character lineup, belt and palette](attachments/gunfishing64-lineup.png)

I wrote up the whole process in the repo if you want to see how the sausage is made.

[github](https://github.com/chiubaca/gunfishing/tree/master/assets/characters/angler-v4)

## Let's Play Big Two, again

I said I'd come back to Big Two, and I did.

The web version is now a monorepo with a shared game engine, a TanStack Start frontend and Durable Objects for rooms. There's a Jev-powered single-player opponent running on Workers AI, spectator mode, room chat, and turn notifications. The deterministic fallback still plays a legal move when the model misbehaves, which is more often than I'd like.

I also ported the whole thing to React Native with a 1:1 parity goal with the web. It's on the Play Store internal track, and I'm slowly convincing myself it's better on a phone. The native client is the future; the Android TWA is still there for now.

![The Big Two Crew lobby](attachments/big-two.png)

[demo](https://big-two.chiubaca.com/) | [github](https://github.com/chiubaca/lets-play-big-two)

## The holographic business card

[im.chiubaca.com](https://im.chiubaca.com) got a proper rebuild this winter. The old card was CSS trickery. The new one has a WebGPU foil renderer, spring physics tilt that follows your cursor or your phone's gyroscope, 2.5D parallax, thin-film iridescent phase effects, and a lot of work to keep it locked at 60fps on a phone.

There's a hidden Card Studio behind `?studio` for tuning every layer, which is the kind of thing I build so I can avoid making decisions. It's the most over-engineered business card I own, and I love it.

![The holographic card tilting and catching the light as the cursor moves](attachments/im-card-demo.gif)

[im.chiubaca.com](https://im.chiubaca.com)

## Mecha V2

The mecha portfolio got a second life as VK-07, a pose viewer for a mobile suit. Hover over the model or the system map to scan a part, click or tap to lock it, drag to orbit, and press 1, 2 or 3 for different poses. Some systems have an exploded view. The whole thing is driven by a Blender export and a shared parts catalogue.

It's the most "I made this for me" thing on the list, and the only project where I've cared about the lore of a parts manifest.

![VK-07 orbiting in the pose viewer with the parts manifest open](attachments/mecha-v2-demo.gif)

[mecha-v2.chiubaca.com](https://mecha-v2.chiubaca.com)

## SUPER CHIUBACA 64

I modelled an N64 in Blender and built a Mario 64-style face-stretch toy with it. You grab my face, pull it around, and it springs back. That's it. That's the project.

It made me laugh, which is enough.

![SUPER CHIUBACA 64 with my face stretched around the screen](attachments/n64-demo.gif)

[n64.chiubaca.com](https://n64.chiubaca.com)

## Hacking the HK360: from speaker to Home Assistant

- HKE360 IV smart speaker — Allwinner H6, 1GB RAM, a tiny Linux-capable box hiding inside a speaker
- Goal: jailbreak it and turn it into an always-on Home Assistant server instead of e-waste
- Took about 24 focused hours over six days (14–20 Oct) — 6 sessions, 121 prompts, 1,343 assistant replies
- Timeline:
  - 14–15 Oct: rooting/exploit research, closed-case boot diagnostics
  - 15–16 Oct: built a custom Armbian image on the Mac, flashed microSD, first boot from SD
  - 17 Oct: Debian 13 + Docker + Compose + official Home Assistant Container (2026.10.2, pinned by digest); Tailscale; HA onboarding
  - 18 Oct: wrote the rootfs to internal eMMC, boot payload replacement, recovered from a failed boot
  - 19 Oct: moved Linux + HA fully to internal eMMC, SD out; renamed host + Tailscale node to `home-assistant`; Octopus Energy installed
  - 20 Oct: HA MCP/OAuth over HTTPS and doorbell alerts — the bits still on the workbench
- What works: boots from internal eMMC with no SD; HA reachable on LAN and over Tailscale
- Known limitation: warm reboot recovery is still unreliable — no auto-reboot, SD stays out
- OpenCode runs on the box itself as a systemd service, reachable over Tailscale — an agent living inside the HA server
- Tailscale installed natively, tailnet only; no Funnel, no port forwarding
- Current HA: 24 integration domains (42 entries), 27 devices, 646 entities
- Integrations:
  - Octopus Energy (custom component) — electricity + gas usage, rates, costs
  - Hive — heating
  - Reolink ×4 — front door, hub, backyard, driveway
  - Roborock — vacuum
  - Electricity Maps — grid carbon intensity
  - Energy dashboard — Octopus + Electricity Maps + 8 template sensors + 8 statistics helpers (daily targets, vs target, gas cost/rate, overnight gas estimate, 24h upstairs/downstairs averages, 7-day averages)
  - Sonos, Samsung Smart TV, Google Cast, DLNA renderer + DLNA server from the Ubuntu box, go2rtc
  - Wyoming faster-whisper + Piper TTS, Google Translate TTS, Assist pipeline
  - Mobile App (phone), Sky router via UPnP/IGD
  - MCP Server — HA exposed to LLMs
  - Met.no weather, Sun, Radio Browser, Shopping list, Backup, Analytics
- Dashboards: Electricity, Gas/Heating, Energy comfort, Map
- Doorbell chime runs on the Ubuntu box; HA backup pull and the EV split poller live there too
- Still on the workbench: HA MCP over proper HTTPS, doorbell low-battery/offline alerts

## The old Ubuntu laptop: media server + vibe-coding station

- The machine: old AMD Ryzen 5 2500U laptop, 8 threads, 6GB RAM, 233GB disk (91% full), Ubuntu 26.04.1 LTS
- Treated as a headless server: lid power/brightness tweaks + crash auto-restart script
- Media server:
  - Jellyfin
  - Sonarr + Radarr + Prowlarr + qBittorrent — full *arr pipeline
  - Prowlarr user-agent proxy for indexers that block default UAs
  - Shelfmark — book search/requests, wired to Prowlarr + qBittorrent
  - Calibre-Web Automated (Docker) — ebook library, OPDS, Kobo/KOReader sync
  - Rygel DLNA server — exposes the library to the TV/HA
  - Tailscale Serve publishes all of it tailnet-only: Jellyfin, Sonarr, Radarr, Prowlarr, qBittorrent, Shelfmark, Calibre-Web, Glances, Systems Dashboard, OpenCode
  - No router port forwarding; everything private to the tailnet
- Home Assistant helper:
  - doorbell chime server for the Reolink doorbell
  - ApexCharts card host for the HA energy/gas dashboards
  - EV vs household electricity split poller publishing to HA
  - HA backup pull to OneDrive
  - HA metrics push
- Monitoring:
  - Systems Health Dashboard — web + native Android app + Glance home-screen widget
  - "Fix" button on the dashboard spawns an OpenCode repair session with a snapshot of the failing services
  - Glances for host vitals
  - memory watchdog alerts and starts an OpenCode diagnostic session if RAM runs out
  - ChatGPT + OpenCode Go quota meters on the dashboard
- Vibe-coding station:
  - OpenCode server (systemd user service, port 49374), always on, reachable from the Mac and phone over Tailscale
  - Telegram bot plugin — message the machine to start/continue sessions
  - MCP servers: baku (Blender), browse, chiubaca (notes), cloudflare, homeassistant
  - Rex server on the tailnet + Tagalong listener for the monorepo
  - Headless Chrome + browse — browser automation and screenshots
  - Baku — agent-first control of a warm Blender 5.3 daemon; Blender 4.5 + Python/uv alongside — agents model, rig, render headlessly
  - Claude Code + OpenCode Rune also installed
  - Dev servers exposed over the tailnet: GunFishing64 Vite on 5191, blog/monorepo previews on 8444/8445/5174/5180
  - DeepSeek review swarms on GunFishing64 — character rig, island world, buildings
- The pitch: Mac is the client, the old laptop is the always-on worker; close the lid and agents keep running
- Reality check: 6GB RAM is the bottleneck — hence the watchdog, 91% disk, and the laptop power tweaks

## The useful little things

Not everything needs its own section. These are the tools I built because I needed them, and they've quietly become part of my day.

- **One-Income Planner** — a private, offline single-page app for our household budget. Move the levers, see the gap, and get a month-by-month projection. No build step, no server, no data leaving the browser.
- **ChatGPT Usage** — a Raycast and Tinycast extension that shows my shared ChatGPT and Codex limits in the macOS menu bar. It's sat on a branch waiting for me to open the PR to the Raycast store.
- **The notes MCP** — an [authenticated remote MCP server](https://github.com/chiubaca/chiubaca-monorepo/tree/main/apps/mcp.chiubaca.com) at mcp.chiubaca.com with OAuth via GitHub. It exposes `add_fleeting_note` and `add_attachment`, so an agent can write directly into my vault. This post wasn't written by it, but the next one might be.
- **Agent skills** — a small repo of personal skills for my agents: one writes in my voice, one attaches images to notes. It's a nice way to package the boring parts of a workflow.
- **YouTube Music Controller** — a Raycast extension to control YouTube Music in the browser, with a now-playing view and a menu bar player.
- **Garmin Sync** — a small Python tool that backs up my Garmin Connect data to SQLite, with CSV/JSON/Parquet exports and GPX downloads. One day I'll do something interesting with all that data.
- **Vox** — makes Claude Code talk back. A local Kokoro text-to-speech voice on Apple Silicon, a Stop hook for automatic speech, a Speak button on each reply, and a waveform drawn from the real audio. No API key, no network after the first model download.
- **Systems Dashboard** — a zero-dependency health page for the home server: disk, memory, load, uptime, Tailscale and the media stack.
- **Pingly** — an early MVP of a webhook-driven notification system that agents can drive, with ask and progress primitives. Mostly docs and a Worker for now.
- **Garden reconstruction** — I modelled our garden in Blender from scans, plans and photos. Twenty-two trees, the patio, the greenhouse, the outbuilding, the lot. It's the most detailed 3D model I've ever made of a place I can actually stand in.
- **Renovation montage** — FFmpeg and ImageMagick edit scripts, and a few cuts of the renovation footage. The three-minute "cozy" version is my favourite.
- **Dans Maps** — a CSV-to-Google-Maps tool that drops pins from a spreadsheet and filters them by status. Built in an evening for a very specific spreadsheet.
- **3DS tailnet** — a homebrew New 3DS set up as an SSH terminal on my tailnet. So I can check on things from the sofa.
- **Amber Journal** — a hand-drawn design system prototype for the blog: rough-notation underlines, taped photos, doodles and handwritten list numbers. Still on a branch. One day.

A few of the little ones, up close:

![The Amber Journal prototype styling this very post](attachments/amber-journal.png)

A couple of my favourite bits of whimsy on the blog:

![The Memories scrapbook, with photos taped into the page](attachments/blog-memories.jpg)

![The handwritten sign-off and stamped last-updated badge](attachments/blog-signoff.png)

And the Notebook theme, which is where the whimsy really shows:

![The Notebook theme on a note](attachments/blog-notepad-hero.png)

![The notebook label on the fleeting notes page](attachments/blog-notepad-notes.png)

![The handwritten sign-off and stamped badge in the Notebook theme](attachments/blog-notepad-signoff.png)

![The Memories scrapbook in the Notebook theme](attachments/blog-notepad-memories.jpg)

The doodles draw themselves in when the page loads:

![Doodles drawing in around the note title](attachments/blog-notepad-doodles.gif)

Hovering the nav or a tag redraws the underline and sparkle:

![Nav underline and tag sparkle drawing on hover](attachments/blog-notepad-hover.gif)

The garden reconstruction, from the plan to the finished scene:

![The finished garden reconstruction, seen from above](attachments/garden-reconstructed.jpg)

![The reconstruction aligned against the traced garden plan](attachments/garden-map-alignment.jpg)

![The steps and banks, with the ground profile modelled from the photos](attachments/garden-steps-banks.jpg)

![The patio wall, railing and brick detail](attachments/garden-patio-wall.jpg)

![Looking down the garden towards the greenhouse](attachments/garden.jpg)

And a still from the renovation montage:

![A still from the renovation montage](attachments/renovation.jpg)

## What I learned

The one-shot demos are fun. The thing that actually lasts is smaller and less glamorous: deterministic tools with non-deterministic models on top. If the primitives are good, the agent can be sloppy and the result still works. If the primitives are bad, no prompt will save you.

Architecture still matters. I keep coming back to this. The projects I enjoyed most this year are the ones where I spent the first few evenings drawing boundaries by hand, then let the model fill in the middle. The projects that went badly are the ones where I asked for everything at once and then spent a week untangling it.

AI fatigue is real. I've had months where I loved it and months where I resented it. What helps is remembering that all of this is personal software. None of it is a startup. None of it needs to scale. It just needs to make my life a little better, and let me make something silly with the two hours I get after bedtime.

That's the whole year. I'm curious what next year looks like.

