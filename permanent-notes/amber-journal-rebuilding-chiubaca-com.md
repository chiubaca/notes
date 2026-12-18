---
title: Amber Journal, rebuilding chiubaca.com
publish_date: 2026-12-18
last_updated: 2026-12-18
description: Rebuilding chiubaca.com with OpenCode and Antigravity into Amber Journal — a Storybook-backed design system with notebook and chalkboard themes and a scrapbook layer of whimsical animations
status: draft
tags:
  - astro
  - design-systems
  - storybook
  - frontend
  - side-projects
  - ai
---
This year I rebuilt `chiubaca.com` from scratch with OpenCode and Antigravity (agy). What started as a series of design studies ended up as **Amber Journal**: a reading-first design system with two tactile worlds — a warm ruled notebook by day, chalk on a slate blackboard after dark — backed by a Storybook that renders the same Astro components and pages the blog uses, and a scrapbook layer of small hand-drawn animations that only wake up when you hover, focus, or press something.

The writing is still calm. The personality lives in the margins.

## Two themes, one token contract

Both modes share one semantic token layer (`--amber-color-page`, `--amber-color-surface`, `--amber-color-text`, `--amber-color-accent`, and friends) built on CSS `light-dark()`. Typography and layout are identical in both modes; only the material changes.

| | Notebook — light | Chalkboard — dark |
| --- | --- | --- |
| Surface | Warm ruled paper with a red margin line and paper grain | Seasoned matte slate with dusted chalk clouding |
| Ink | Deep green ink, quiet sage secondary text | Dusty white chalk, softer chalk secondary text |
| Accent | Restrained ochre, ballpoint and highlighter | Warm yellow chalk |
| Badges | Crooked rubber-ink stamps | Hand-drawn chalk-splat labels |
| Callouts | Taped cream index cards on the ruled page | Rough chalk-framed boxes with a corner chalk star |

The type trio is **Fraunces** (variable SOFT/WONK serif for titles and reading), **Bricolage Grotesque** (interface, metadata, navigation), and **Nanum Pen Script** (eyebrows, margin notes, handwritten details), all self-hosted. The **Motion** and **Handwriting** stories show the roles in place, and the **Font Pairings** story keeps the earlier Amber Original pairing and the runner-up indie pairings for comparison after I asked agy for less-mainstream reading combinations.

The light mode keeps the warm ruled notebook; dark mode is not an inverted paper theme but a separate physical world in `materials.css`. The same doodle geometry runs in both, rendered as ballpoint and marker in light mode and as displaced chalk strokes with soft dust halos in dark mode.

The **Appearance** select in the footer switches between Light, Dark, and System, persists the choice under `amber-color-mode`, and restores it before first paint. Page-level changes use the View Transitions API: the new colours spread out from the control in a circle, like a sunset or sunrise. Reduced-motion users get the same end colours immediately.

![Storybook's Colour / Light and Dark story comparing the notebook and chalkboard specimens side by side](attachments/amber-storybook-colour.png)

### Notebook

![The chiubaca.com homepage in Notebook mode: ruled paper, deep green ink, ochre tags](attachments/amber-notebook-home.png)

![A permanent note cover in Notebook mode with rough.js stars and scribbles around the title](attachments/amber-notebook-note.png)

![A taped, slightly crooked screenshot and prose in Notebook mode](attachments/amber-notebook-reading.png)

### Chalkboard

![The chiubaca.com homepage in Chalkboard mode: dusted slate, white chalk and yellow chalk](attachments/amber-chalkboard-home.jpg)

![The same permanent note cover in Chalkboard mode, with white and yellow chalk doodles](attachments/amber-chalkboard-note.jpg)

![The same article reading view in Chalkboard mode](attachments/amber-chalkboard-reading.jpg)

### Mobile

![Notebook mode on a phone-width homepage](attachments/amber-notebook-mobile.png)

![Chalkboard mode on a phone-width homepage](attachments/amber-chalkboard-mobile.jpg)

## Storybook is the workshop

Storybook isn't a side demo or a copied component gallery; it's where the design system is reviewed and where the real Astro files run in isolation.

- `apps/chiubaca.com/.storybook` configures `@storybook-astro/framework` and renders the actual components and page compositions: `PostSummary`, `WritingSection`, `JournalShell`, `PermanentNotePage`, `FleetingNotesIndex`, `FleetingNotePage`, `PresenceWidget`, `NoteLikeButton`, and `DoodlepadPage`.
- Foundation stories (Overview, Colour, Typography, Font Pairings, Rhythm, Motion, Handwriting) are DOM/HTML reference stories.
- The toolbar switches **Light / Dark / System** across both the story and the Storybook interface, and the viewport toolbar has 320px, 390px, 768px, and 1440px canvases.
- The Accessibility panel runs axe against stories. Components and patterns include empty, long-title, draft, reconnecting, loading, and mobile states.
- Static builds go to `apps/chiubaca.com/storybook-static` and are checked by `storybook:verify` (prerendered Astro stories, required Markdown elements, media allowlist, script placement). The static build is not part of the blog deployment and needs no render server.
- For Tailnet review, prefer HTTPS via `tailscale serve` so the browser has its normal secure context. An early `webcrypto-compatibility.js` shim covers `crypto.randomUUID()` on plain-HTTP Tailnet IPs because the Astro renderer calls it even for static stories; it uses `crypto.getRandomValues()` and never replaces native implementations.

The Storybook manager in both themes:

![The Amber Journal Storybook in Notebook mode, showing the sidebar of components, foundations, and patterns next to the Overview story](attachments/amber-storybook-manager.png)

![The same Storybook manager in Chalkboard mode with the Dark toolbar selected](attachments/amber-storybook-manager-chalkboard.jpg)

Foundations:

![Storybook Overview story: Amber Journal, three voices one journal, Fraunces, Bricolage Grotesque, Nanum Pen Script, and the essential palette](attachments/amber-storybook-overview.png)

![Storybook Font Pairings story comparing the chosen Soft Letterpress pairing with the previous baseline and other reading pairings](attachments/amber-storybook-font-pairings.png)

![Storybook Typography story showing the role-based reading scale](attachments/amber-storybook-typography.png)

![Storybook Motion story showing the rules of play, navigation specimen, tags, badges, route marker, and doodled arrows](attachments/amber-storybook-motion.png)

Patterns in both modes:

![Storybook Journal pattern in Notebook mode](attachments/amber-storybook-journal-notebook.png)

![Storybook Journal pattern in Chalkboard mode](attachments/amber-storybook-journal-chalkboard.jpg)

![Storybook Permanent note pattern in Notebook mode](attachments/amber-storybook-note-notebook.png)

![Storybook Permanent note pattern in Chalkboard mode](attachments/amber-storybook-note-chalkboard.jpg)

![Storybook Markdown formatting story in Notebook mode: taped index-card callouts, hand-drawn task boxes, and the start of a splattered code block](attachments/amber-storybook-markdown-notebook.png)

![Storybook Markdown formatting story in Chalkboard mode: rough chalk-framed callout boxes with corner stars and yellow chalk labels](attachments/amber-storybook-markdown-chalkboard.jpg)

![Storybook Doodlepad Board story in Notebook mode with pinned guest doodles and the bottom pen toolbar](attachments/amber-storybook-doodlepad-notebook.png)

![Storybook Doodlepad Board story in Chalkboard mode](attachments/amber-storybook-doodlepad-chalkboard.jpg)

![Storybook Presence story showing the live-reader panel and trigger](attachments/amber-storybook-presence.png)

## The whimsy layer

The rule for all of it: the writing stays still; interaction flourishes answer a hover, a focus, or a press; article-cover doodles draw in once on load and then stay still; and `prefers-reduced-motion: reduce` keeps every end state while removing the movement.

### Scribbles, markers, and arrows

`scribbles.ts` supplies the inline SVG doodles, with `motion.css` handling the CSS fallback and `notation.ts` handing nav/footer underlines, prose link markers, and route-title markers over to [rough-notation](https://roughnotation.com/) when JavaScript is available.

- Hovering the wordmark signs it with a little leafy swash.
- Nav and footer links draw a single pen underline.
- Note tags are already highlighted with an ink/chalk mark and sparkle at the top-right corner on hover.
- Link titles with `.amber-route` get a scrapbook marker swipe behind the words.
- Doodled arrows redraw themselves and lean in the direction they point.
- Controls give a chonky scale-down when pressed; focus rings arrive with a small spring.

![Hovering the wordmark draws its swash signature, then hovering a navigation link draws a single pen underline](attachments/amber-whimsy-nav-hover.gif)

![In Chalkboard mode, hovering a tag draws its sparkle, badges straighten slightly, a marker highlight swipes behind the article title, and doodled arrows nudge and redraw](attachments/amber-whimsy-links-tags.gif)

### Covers that draw themselves in

`JournalArt.astro` and `hero-doodles.ts` generate rough.js stars, scribbles, and squiggles during server rendering, with a deterministic seed from the article title so each cover is stable across renders. Each doodle is joined into one continuous SVG subpath and drawn with a normalised path length over `--amber-duration-doodle` (1.4s, staggered by `--amber-delay-doodle-step`), then remains still. No client JavaScript is needed.

![The cover doodles draw themselves in around the title on a Notebook article](attachments/amber-whimsy-hero-doodles-notebook.gif)

![The same cover-doodle draw-in on a Chalkboard article, in white and yellow chalk strokes](attachments/amber-whimsy-hero-doodles-chalkboard.gif)

### The reading page is a scrapbook

`scrapbook.css` plus a handful of tiny custom elements give Markdown the same treatment:

- **Photos** are taped in, slightly crooked, with fold shading. `photo-tape.ts` picks one of six tape layouts and a cross/down/single fold per photo; without JavaScript the CSS tape strip and fold remain.
- **Tables** are sketched by hand with rough.js behind the rendered cells, including a hatched header and a double-struck header rule, with a fixed seed per table. Table text uses the handwriting font. `rough-table.ts` preserves the plain CSS borders as the no-JS fallback.
- **Code blocks** keep the dark Dracula surface in both themes, get flicked with small paint drops, and gain a hand-drawn copy button that becomes a tick with a handwritten **“copied!”** whisper.
- **Callouts and asides** are taped cream index cards in Notebook mode and rough chalk-framed boxes with a corner chalk star in Chalkboard mode; they straighten a little and the star turns on hover.
- **Lists, footnotes, and tasks** use handwritten numbers, dashes, pen-drawn checkboxes and ticks. Footnote refs link to margin sidenotes on wide screens, where a curved arrow nudges toward the referenced line and the note straightens when active.
- **Blockquotes and rules** hang from a wobbly pen line or a squiggle; heading anchors pencil in a `#`.

![Hovering a footnote reference activates its margin sidenote and nudges the curved arrow](attachments/amber-whimsy-sidenote-hover.gif)

![Clicking the hand-drawn copy button on a code block changes it to a tick and shows the handwritten "copied!" whisper](attachments/amber-whimsy-code-copy.gif)

### Sticky breadcrumb

`StickyBreadcrumb.astro` and `sticky-breadcrumb.ts` reveal a discreet frosted top bar once the primary header scrolls out of view. It stays hidden and inert without JS, has a hand-drawn ink/chalk rule along its bottom edge, marker-highlights breadcrumb links on hover, and lets the current page crumb smooth-scroll back to the top (respecting reduced motion).

![Scrolling down a Chalkboard article brings in the frosted sticky breadcrumb bar with a hand-drawn rule and handwritten separators](attachments/amber-whimsy-sticky-breadcrumb.gif)

### Page turns and the sunset wipe

`motion.css` enables cross-document view transitions with `@view-transition { navigation: auto; }`. The header is identical on every route and gets its own `view-transition-name`, so its snapshot swaps instantly while the outgoing page lifts 6px and fades over 180ms and the incoming page rises 8px and fades over 260ms. Fixing the header mismatch and cross-fade was a whole trail of commits in December — the final touch was inlining a tiny Fraunces subset for `chiubaca.` so the wordmark can never paint in a Georgia fallback for a frame.

![Navigating from the journal to All writing fades and lifts the old page out while the new page rises in, with the header staying put](attachments/amber-whimsy-page-turn.gif)

![Choosing Dark in the footer Appearance control spreads Chalkboard out from the control in a circular sunset wipe over the Notebook home page](attachments/amber-whimsy-sunset-wipe.gif)

### Like button

The colophon has a hand-drawn like button (`NoteLikeButton.astro` + `note-like.ts`). Its double-pass pen frame and sketchy heart sit in the same handwriting; pressing it fills the heart with rough hachure strokes, pops sparks, updates the count, and persists a single like per reader through the `NoteLikes` Durable Object in the `live-viewers` Worker. Storybook uses a preview mode so you can try the whole gesture without a backend.

![Clicking the Like button fills the sketchy heart with pen hachure, sparks, and updates the count from 12 to 13](attachments/amber-whimsy-like-button.gif)

### Live readers and Doodlepad

- **Live readers** is the other recent whimsy feature: a quiet hand-drawn presence pill that appears only when another reader is on the same post, with ephemeral cloud notes that drift upward and dissolve. I wrote up the full architecture separately in [live-readers](permanent-notes/live-readers.md).
- **Doodlepad** (`/doodlepad`, `DoodlepadPage.astro`, `doodlepad-controller.ts`, `rough-render.ts`, `doodlepad.css`) is a full-viewport pannable sheet of dotted paper where visitors can draw with rough.js-rendered pen strokes, then sign in with Google or GitHub to leave the doodle on the board with a stamp of their name. The backend adds a Durable Object and OAuth flow to `apps/live-viewers.chiubaca.com`. Its live dot breathes, the sign-in modal eases in, and a fresh name stamp thuds onto the page with a spring.

![A freshly signed-in guest's name stamp thuds onto the Doodlepad sheet under their drawing](attachments/amber-whimsy-doodlepad-stamp.gif)

## How it was built: OpenCode + Antigravity sessions

The work was split across long-running agent sessions in both tools. OpenCode handled a lot of monorepo plumbing, dependency upgrades, backend/Worker work, testing, deployment, and Tailnet previews; Antigravity (agy) handled the long iterative design reviews against Storybook, with screenshots and prompts like “dark mode should look more like chalk on blackboard; light mode should use the existing notebook style; themes distinctly different but motions and doodles consistent”.

A rough trail through the sessions and commits:

- **October — the prototype branch.** Amber Journal started as design studies and a hand-drawn prototype on a branch: the initial token/typography system, scrapbook motion and doodles, pre-highlighted tags and sparkles, code-block splatters and hand-drawn copy, rough tables with taped photos, handwritten list/footnote numbers, rough-notation hovers, and the first permanent-note covers with animated rough.js doodles.
- **7 December — OpenCode worktree session.** Created the `Chiubaca-com-storybook` worktree from `codex-design-system-protoype` and launched Storybook on the Tailnet for review. Early Storybook canvas experiments included ruled-paper backgrounds; the notebook material eventually moved into the shared design system rather than staying as Storybook-only styling.
- **11 December — Antigravity CLI design session.** Prompted agy to build on the playful theme: chalk on blackboard for dark mode, ruled notebook for light mode, distinct materials with consistent motion and doodles. That session produced `materials.css`, chalk/notebook chrome, hand-drawn rules and margin line, margin sidenotes, rubber-stamp/chalk-splat badges, taped index-card/chalk-box callouts, and hand-drawn control frames and code-block whispers. It then explored font pairings and added the comparison story; **Soft Letterpress** — Fraunces + Bricolage Grotesque + Nanum Pen Script — won.
- **12 December — journal refinements and rollout.** The latest fleeting note replaced the old “From the archive” section on the journal index, tags became the shared tag component with an `uncategorised` fallback, and photo tape was wired through the real note pages. A merge commit rolled Amber Journal out across every route and deployed it.
- **13 December — sticky breadcrumb.** Antigravity implemented the discreet sticky breadcrumb that appears when the header scrolls out of view, including the hand-drawn rule and marker hover; a follow-up made the current crumb scroll back to top and fixed the “All writing” arrow direction.
- **15 December — live readers, header polish, and the dependency upgrade.** An OpenCode session set up the `live-viewers.chiubaca.com` Worker with Alchemy and Effect TS, a per-slug `Presence` Durable Object with hibernatable WebSockets, a `client:idle` Preact Astro island, and the Storybook Presence stories. An Antigravity session then reworked the chat into an ephemeral mist conversation, splitting the connected island from the presentational `PresenceWidget` and adding a Storybook-only interaction layer. Another OpenCode session upgraded the monorepo to Astro 7.5.1, Storybook 11.0.5, `@storybook-astro/framework` 2.0.0, Vite+ 1.10, and Wrangler 4.173.1, migrating to `@astrojs/cloudflare` 15's `cloudflare.config.ts` and `cf deploy`. Header consistency fixes removed visual `aria-current` differences, disabled the header cross-fade, and inlined the Fraunces wordmark subset.
- **16–17 December — hand-drawn like button.** An Antigravity session planned the likes architecture and built the hand-drawn `NoteLikeButton` with its hachure heart, sparks, preview mode, and Storybook stories, backed by a `NoteLikes` Durable Object. Follow-ups moved it into the article colophon, removed the old byline text and hover highlight, refined the updated-date margin note, and made the sticky breadcrumb's current item clickable.
- **17–18 December — Doodlepad.** An Antigravity session built the Doodlepad Storybook UI and stories, then added the Durable Object backend, Google/GitHub OAuth, the `/doodlepad` page, and the nav link (replacing Memories). A final fix reserved the scrollbar gutter so the nav stops shifting between scrolling pages and the locked-viewport Doodlepad page, and the Storybook branch was merged into `main`.

The original longer AI-year note is over in [everthing-ive-built-with-ai-this-year](permanent-notes/everthing-ive-built-with-ai-this-year.md); this one is the deeper dive into the blog's design system and the whimsy machinery.

## Where things live

- `apps/chiubaca.com/src/design-system/` — `tokens.css`, `materials.css`, `typography.css`, `journal.css`, `notes.css`, `permanent-notes.css`, `scrapbook.css`, `motion.css`, `doodlepad.css`, `live-readers.css`, `scribbles.ts`, `color-mode.ts`, `token-values.ts`, `catalog.ts`.
- `apps/chiubaca.com/src/design-system/stories/` — foundation and pattern stories, fixtures, `markdown-showcase.md`, story-only review CSS.
- `apps/chiubaca.com/.storybook/` — Storybook main/preview config, theme, manager, story frame, webcrypto compatibility shim, `verify-build.ts`.
- `apps/chiubaca.com/src/components/journal/` — `JournalShell`, `PermanentNotePage`, `FleetingNotePage`, `PostSummary`, `WritingSection`, `StickyBreadcrumb`, `NoteLikeButton`, `DoodleArrow`/`Scribble`, `JournalArt`, `hero-doodles.ts`, `notation.ts`, `photo-tape.ts`, `rough-table.ts`, `code-copy.ts`, `sidenotes.ts`, `appearance.ts`, `sticky-breadcrumb.ts`.
- `apps/chiubaca.com/src/components/doodlepad/` — Doodlepad page, controller, rough renderer, fixtures/types.
- `apps/chiubaca.com/src/components/live-viewers/` — Live readers Preact island, presentational `PresenceWidget`, sketch paths, Storybook interaction layer.
- `apps/live-viewers.chiubaca.com/` — Alchemy/Effect TS Worker with the `Presence` and `NoteLikes` Durable Objects and Doodlepad OAuth/DO backend.
- `docs/amber-personality-todos.md` — the original “calm journal with a curious notebook's edges” design brief and guardrails.

## Reviewing and validating

```sh
vp run storybook            # Storybook dev on http://localhost:6006
vp run storybook:build      # static build into apps/chiubaca.com/storybook-static
vp run storybook:verify     # verify the static artifact and Astro stories
vp test apps/chiubaca.com/.storybook apps/chiubaca.com/src/design-system apps/chiubaca.com/src/components/journal apps/chiubaca.com/src/lib
vp check
```

## What I took from it

- **A design system with two real materials is more fun than a light/dark palette swap.** Keeping the same doodle geometry and motion and swapping the physical medium — ballpoint and marker vs displaced chalk — made both modes worth looking at on their own.
- **Storybook earned its keep because it ran the real Astro components.** Rendering the actual `PermanentNotePage`, `DoodlepadPage`, `PresenceWidget`, and note-like button meant the stories caught real issues (the static Astro renderer seam, the `crypto.randomUUID` HTTP preview gap, the appearance control sync) rather than drifting into a parallel mock.
- **Whimsy works best in the margins.** The prose stays calm; the personality is in covers that draw themselves once, tags that sparkle when reached for, taped photos, sketched tables, a soft pen underline, and the sunset wipe when you choose between notebook and blackboard.
- **Keeping end states under reduced motion forces better motion.** Every interaction still works when still; the animation is just the welcome.
- **Long agent sessions plus a visual review loop suit this kind of work.** Antigravity was good for sitting inside Storybook and iterating on feel from screenshots; OpenCode was good for carrying changes across the monorepo, upgrading dependencies, wiring Cloudflare Workers/Durable Objects, and keeping the tests and deploys moving. The commit trail is the shared memory between them.
