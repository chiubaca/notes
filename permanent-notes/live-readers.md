---
title: Live readers, fleeting notes
publish_date: 2026-12-15
last_updated: 2026-12-16
description: How I added live reader presence and disappearing cloud notes to my blog with Astro, Preact, Effect TS, Alchemy and Cloudflare Durable Objects
status: draft
tags:
  - astro
  - cloudflare
  - durable-objects
  - effect-ts
  - alchemy
  - side-projects
---
I added a small feature to my blog that I've wanted for a while: when another person is reading the same post as you, a quiet hand-drawn whisper appears in the bottom corner. It tells you who else is here. Click it and you can float a note to them. The note drifts up the page like a cloud, hangs there for a few seconds in your own ink colour, and then dissolves. No history, no bubbles, no database. If you looked away, you missed it.

![The hand-drawn "Quiet Heron is reading too" presence trigger sitting in the bottom corner of an article](attachments/live-readers-presence.png)

That's the whole idea: a fleeting conversation in the same moment, not a chat widget bolted onto a blog.

## What happens on the page

- The island doesn't connect on page load. It waits until you scroll into the article body, so people who bounce off the cover don't count as readers.
- Presence only renders if someone else is in the same post's room. The sticky trigger shows up to three hand-sketched dots in each reader's colour and a label like "Quiet Heron is reading too".
- Clicking the trigger morphs the same hand-drawn shell into an inline composer. Press Enter and your words are broadcast to everyone currently on that post.
- Notes float upward with a little sway and rotation, in your assigned ink tone (yours uses the page accent). The lifetime scales with the text length, roughly 8 to 13 seconds, and then the note is removed from the DOM. Reduced-motion users get a simple fade instead of the drift.
- Messages are capped at 240 characters, validated, and never stored anywhere. Leave the page or refresh and the conversation is gone.

![Two readers' notes drifting up the page while the composer is open](attachments/live-readers-notes.png)

## How it works

The backend lives in its own app in the monorepo, `apps/live-viewers.chiubaca.com`, written in Effect TS and deployed with Alchemy.

### One Durable Object per post

The core is a `Presence` Durable Object. There's one instance per blog slug via `presence.getByName(slug)`, which gives each post a single-threaded coordinator without me running any servers or databases.

Each Durable Object keeps hibernatable WebSockets open with `Cloudflare.upgrade()`. I stash `{ connId, reader }` in the socket attachment, which survives hibernation. When Cloudflare evicts an idle object and wakes it for the next message, the constructor runs again and rebuilds the in-memory session map from `state.getWebSockets()`. That means the entire state of a room is just the sockets currently attached to it. Nothing is written to storage, because there's nothing worth remembering.

The protocol is tiny:

- Connect to `/ws/<slug>?id=<readerId>&name=<name>`.
- Server replies with `welcome` (`you` + `readers`) and broadcasts `presence` whenever someone joins or leaves.
- Clients send `{ type: "chat", text }`; the Durable Object sanitises and trims it, gives it an id, and broadcasts it to every socket in the room.
- Duplicate reader ids replace the older connection, invalid attachments are closed, and oversized frames or malformed JSON are ignored.

The Worker in front (`src/worker.ts`) routes `/ws/<slug>` to the right Durable Object and exposes `/presence/<slug>` for a JSON snapshot and `/health` for a quick check. It also validates the blog slug and checks the `Origin` header against an allowlist (`chiubaca.com`, Tailscale and local dev hosts). Alchemy owns the infrastructure: the Worker, the Durable Object class, the custom domain `live-viewers.chiubaca.com`, and its state store. Effect gives the Durable Object's fetch and WebSocket handlers a typed effect runtime, and `alchemy deploy` ships it all.

### The Astro island

On the blog, a permanent note page mounts a Preact island (`apps/chiubaca.com/src/components/live-viewers`) with `client:idle`, so none of this touches the main page bundle or blocks the article from rendering.

`LiveReaders.tsx` does the connection work: wait for the article body to intersect the viewport, open a WebSocket to `wss://live-viewers.chiubaca.com` (or `ws://<host>:1337` in local dev), keep a reader identity in `sessionStorage`, and reconnect with backoff if the connection drops. When a `chat` message arrives, it adds it to state and schedules its removal after the cloud's lifetime.

`PresenceWidget.tsx` is the presentational half. It renders the trigger, dots and composer using hand-drawn SVG paths from `sketch.ts` (shared with the Storybook stories, so the rough pen look is the same in both). Each floating note gets deterministic CSS custom properties from `cloudStyle(id, text, own)` based on a hash of the message id: drift, rise, sway and rotation. That means the same note always floats the same way and concurrent notes don't all stack on top of each other. The actual motion is one CSS keyframe animation in `live-readers.css`; `readerToneMap` assigns each reader a distinct tone so you can tell whose words are whose at a glance.

The island never renders the trigger until another reader is present, so reading alone stays quiet.

## Seeing it move

![Scrolling into the article makes the presence trigger appear, then clicking opens the inline composer](attachments/live-readers-presence.gif)

![Two readers' notes and a reply float up the page in different colours before dissolving](attachments/live-readers-notes.gif)

## Chalkboard and mobile views

The presence whisper and floating notes use the same semantic tokens in Chalkboard mode, with lighter ink tones for the clouds and reader dots:

![Presence trigger in Chalkboard mode](attachments/live-readers-presence-dark.jpg)

![Floating notes in Chalkboard mode](attachments/live-readers-notes-dark.jpg)

On mobile, the hand-drawn shell spans the bottom of the viewport and notes stack above it without breaking out of the screen, in both Notebook and Chalkboard modes:

![Presence trigger on mobile in Notebook mode](attachments/live-readers-presence-mobile.jpg)

![Mobile floating note in Notebook mode](attachments/live-readers-notes-mobile.jpg)

![Presence trigger on mobile in Chalkboard mode](attachments/live-readers-presence-mobile-dark.jpg)

![Mobile floating note in Chalkboard mode](attachments/live-readers-notes-mobile-dark.jpg)

## Developing and reviewing

- `pnpm --filter live-viewers.chiubaca.com dev` runs the Worker and Durable Object locally in `workerd` via `alchemy dev` (port 1337).
- `pnpm --filter chiubaca.com dev` runs the blog against it; the island automatically points at port 1337 on non-`chiubaca.com` hosts.
- Storybook has a `Components/Presence` story with collapsed, composer, multi-reader and reconnecting states. A small Storybook-only interaction layer mirrors the open/send/close behaviour without opening a socket.
- Presence is checked with `GET /presence/<slug>`, and the Worker has a `/health` endpoint for a quick sanity check.

The whole thing is intentionally small: one Durable Object class, a handful of socket messages, a Preact island, and no durable state. The impermanence is the feature.
