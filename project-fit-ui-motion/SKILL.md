---
name: project-fit-ui-motion
description: Use when building or redesigning a website, landing page or admin dashboard. Reads CLAUDE.md, researches real references, creates or follows the project's DESIGN.md, avoids generic AI-looking UI, and adds a purposeful motion system - page transitions and content reveal for dashboards, scroll storytelling for public sites.
---

# Project-fit UI with motion

Goal: every site or dashboard looks like it was designed for this one project by a person, not generated from a default template, and moves in a way that helps the user.

## The mechanism (always the same order)

1. Read `CLAUDE.md` at the project root to understand the project.
2. Look for `DESIGN.md` at the project root.
   - If it exists: read it and follow it exactly. Do not invent new colors, fonts, spacing or motion. Skip to section 5.
   - If it does not exist: create it (sections 1-4) before writing any UI code.
3. Build the requested UI using only what `DESIGN.md` defines.
4. If the work needs something `DESIGN.md` does not cover (a new component pattern, a new state, a new animation), add it to `DESIGN.md` first, then use it.

Never write UI code before `DESIGN.md` exists. Change the direction in `DESIGN.md` only when the user asks for a different direction, and then update the file before the code.

## 1. Understand the project

- From `CLAUDE.md` take: what the project is, who uses it, the stack, the language and direction, and any brand notes.
- If `CLAUDE.md` is missing or thin, read the code (routes, models, existing views, package files) to fill the gaps, and suggest adding the missing project description to `CLAUDE.md`.
- Follow the existing stack (Laravel Blade, React, Vue, Tailwind, plain CSS). Do not introduce a new framework for design reasons.
- Existing brand assets (logo, colors, fonts, earlier pages) win over anything below.
- Right-to-left projects (Arabic, Hebrew, Persian) are designed RTL from the start, not mirrored afterwards.

## 2. Create DESIGN.md

Write `DESIGN.md` at the project root with these parts:

- **Project and users**: who uses it and the one task they do most.
- **Personality**: three words for this project (for example: a restaurant system is warm, fast, appetizing; a pharmacy POS is clinical, exact, calm; a kids e-learning site is playful, bright, simple).
- **References**: the result of the reference research below. For each reference: the source, what we take from it, and what we leave.
- **Must not look like**: the banned list from section 4 plus anything specific to this project.
- **Tokens**: color, type, spacing, radius, shadow (section 3).
- **Layout rules**: section 5, applied to this project.
- **Motion**: tokens and rules (section 6), the chosen library, and each page's reveal.
- **Scroll storyboard**: for public sites only (see the cinematic scroll section).
- **Components**: a growing list of the patterns already built (buttons, tables, forms, cards, modals, empty states) and where their code lives, so later work reuses them.

Then add a short line to `CLAUDE.md` saying: all UI work must read and follow `DESIGN.md`. This makes every later session use the same mechanism.

Ask at most one question if something essential is missing; otherwise decide and say what you decided. After creating the file, show the user the direction in a few lines before building many pages.

## Reference research (before writing DESIGN.md)

Do this once per project, before choosing tokens. Look at real work instead of designing from memory.

Sources, in this order:

1. **The user's own inspiration**: screenshots, links or pages they send. These show their taste and carry the most weight. If a source cannot be opened (login walls, blocked pages), ask for screenshots. If they send a large collection, ask which few fit this project, or pick the ones closest to its domain and say which.
2. **The best in the same domain**: find and open 2-3 strong sites or products of the same kind as this project (same industry, same type of user).
3. **Premium benchmarks for craft**: 1-2 world-class sites chosen by project type. Product and marketing sites: Apple-level product pages and similar. Dashboards and tools: the best SaaS dashboards. Open the live site with the web or browser tools; do not describe it from memory, since sites change.

What to extract from each reference:

- Layout: grid, whitespace, density, how wide the content runs.
- Type: sizes, weights, contrast between heading and body, line length.
- Color: how few colors are used and where the accent appears.
- Imagery: photos, product shots, illustration or none, and how they are cropped and placed.
- Rhythm: how sections differ from each other and what breaks the repetition.
- Motion: what moves, what triggers it (load, scroll, hover), how long, how subtle.
- Details: hover and focus states, borders, radius, shadows, icons.

Rules:

- Take principles and patterns, never copy. No reused layouts one-to-one, no assets, text, logos or a look that could be mistaken for the reference brand.
- Keep 2-3 influences at most. Mixing more gives a design with no identity.
- The project's personality decides what fits. Premium does not mean suitable: huge whitespace and cinematic scroll suit a product page, not a POS or a delivery dashboard.
- Existing brand assets still win over any reference.
- If no tools can reach the web and the user sent nothing, pick a direction that fits the domain and say that it was chosen without live references.

## 3. Design tokens

Define tokens once in code (CSS variables or Tailwind theme), mirror them in `DESIGN.md`, and use only them:

- Color: one primary, one accent at most, a neutral scale tinted slightly toward the primary, plus semantic success/warning/danger. No pure black on pure white.
- Type: fonts chosen by the rules in "Fonts by project and language" below. One display font with character and one text font, or one family used with strong weight and size contrast. Clear scale with real contrast between heading and body.
- Spacing on one scale (4 or 8 based), one radius family, at most two shadow levels.
- Motion tokens (section 6).

## Fonts by project and language

The font is chosen per project, never by habit. The language decides which fonts are possible; the personality decides which one wins.

How to choose:

1. List the languages the product is shown in (from `CLAUDE.md`, the content, the locale files). Every chosen font must fully cover its script, including the weights that will be used.
2. Match the personality words from `DESIGN.md` to a type style, then pick within it:
   - Arabic, modern and neutral (SaaS, dashboards, tools): IBM Plex Sans Arabic, Readex Pro, Alexandria, Noto Sans Arabic.
   - Arabic, friendly and rounded (consumer apps, food, education, kids): Tajawal, Almarai, Baloo Bhaijaan 2.
   - Arabic, geometric kufi with presence (brands, headlines, tech): Noto Kufi Arabic, Reem Kufi, Changa.
   - Arabic, classic and editorial (publishing, law, culture, luxury, long reading): Amiri, Noto Naskh Arabic, Markazi Text, El Messiri for headings.
   - Latin, modern product: Manrope, Plus Jakarta Sans, Urbanist, DM Sans, Outfit, Sora.
   - Latin, technical or data-heavy: IBM Plex Sans, Space Grotesk, with a mono such as JetBrains Mono for code and IDs.
   - Latin, editorial or premium: Fraunces, Instrument Serif, Playfair Display for headings with a quiet sans for text.
   - These lists are starting points, not limits. Look at what the references use and search for a better fit when none of these suits the project.
3. Dashboards and long reading need a text font that stays clear at small sizes and has tabular figures. Expressive display fonts are for headings and public pages only.
4. Do not reuse the previous project's font unless the brand requires it. Inter, Cairo, Roboto and system defaults are not chosen automatically; pick them only with a reason written in `DESIGN.md`.

More than one language:

- Prefer one family that covers both scripts (for example IBM Plex Sans with IBM Plex Sans Arabic, Noto Sans with Noto Sans Arabic, Readex Pro, Alexandria, Rubik), or a matched pair with similar weight, proportions and mood. Check them side by side in a mixed sentence.
- Set fonts per language with `:lang()` or a per-locale class, each with its own stack and fallback, so each script uses its own font and Latin words inside Arabic text still look right.
- Tune each language separately: its own size, line height and weights. Never assume the Latin values fit the other script.

Arabic and other RTL scripts:

- Slightly larger size and more line height than Latin (around 1.6-1.8 for body text) so marks and joins have room.
- No letter-spacing and no uppercase transforms; they break or do nothing. Use weight, size and color for emphasis, not italics.
- Decide between Western digits and Arabic-Indic digits once per project and keep it everywhere; use tabular figures in tables and prices.
- Test with real text that has diacritics, long words, numbers and mixed Arabic and English.

Loading and checks:

- Before using a font, confirm it exists, supports the script and has the needed weights by opening its source page. Do not rely on memory for font names or coverage.
- Check the licence allows the use (web, commercial, client work).
- Self-host as WOFF2 or load from a reliable CDN, only the weights used (variable fonts when available), with `font-display: swap`, subsetting per script, and a fallback stack close in metrics to avoid layout jump.
- Record in `DESIGN.md`: the fonts, why they fit this project, the weights, the size scale per language, and the digit style.

## 4. Banned defaults

Unless the brand already uses them:

- Purple or blue-to-purple gradients, gradient text, glowing blobs.
- Emoji as icons. Use one consistent icon set.
- A row of four identical stat cards, then a chart, then a table, as the automatic dashboard layout.
- Every element wrapped in a rounded card with a soft shadow.
- Centered hero, three feature cards, testimonial strip as the automatic landing layout.
- Lorem ipsum, names and content in the wrong language for the product, round placeholder numbers.
- The same radius, padding and weight everywhere, so nothing has hierarchy.
- Ready-made looks that show up whatever the subject: cream background with a serif headline and a clay accent; near-black background with one acid-green accent; newspaper layout with hairlines and no radius. Each is fine when the project calls for it, never as a starting point.
- Template chrome: a small ALL-CAPS label above every heading, one word of the headline in a different color or italic, numbered markers (01, 02, 03) on content that is not a sequence, items joined with middle dots, an arrow added to every button and link, a monospace font for small labels without a reason.
- A hero that is a big number with a small label and a gradient accent, unless that truly is the best opening for this product.

## 5. Layout follows the main task

- Dashboards: the first screen is the thing the user acts on, not a summary. Delivery: live orders and their states. POS: search, cart, keyboard shortcuts. CRM: today's follow-ups. Statistics go where they support a decision.
- Density fits the user: operators working all day need compact tables and fast actions; owners checking in need a calm overview.
- Design empty, loading, error and long-content states, not only the happy path.
- Marketing sites: one clear idea per section, real product visuals or screenshots, varied section rhythm instead of repeating the same block.
- Use realistic content in the product's language: real-looking names, prices, statuses, dates.

## 6. Motion system

Motion has a job: show where something came from, confirm an action, or guide attention. If it does none of these, remove it.

Tokens:

- Durations: 120ms (hover, press), 200ms (small UI changes), 320ms (panels, modals, page transitions), up to 600ms only for one hero or signature moment.
- Easing: ease-out for things entering, ease-in for leaving, a standard ease-in-out for moving. One optional spring for playful brands.
- Stagger: 40-60ms between items, capped at about 6 items.

What to build:

- Page transitions: a consistent enter/exit between routes (short fade plus a small 8-16px shift). Shared elements (a card image becoming the detail header) morph where it helps orientation.
- Scroll reveal on marketing pages: elements fade and rise once as they enter the viewport. Never re-animate on scroll back, never hide content that fails to animate.
- Micro-interactions: hover, press and focus feedback on every interactive element; toggles, tabs and accordions animate their state change.
- Lists and data: items animate in and out when added, removed or reordered; skeletons instead of spinners for loading; optional count-up on key numbers, first load only.
- Modals, drawers, toasts: enter from where they logically come from, exit faster than they enter.

How much:

- Dashboards and tools: fast and functional, no scroll effects, nothing that delays work. Page transitions and the content reveal of each page are still required (see the dashboard section below).
- Marketing and brand sites: more expressive, with one signature moment per page, not ten competing ones.

Rules:

- Animate only transform and opacity. No animating width, height, top, left or box-shadow in loops.
- Respect `prefers-reduced-motion`: replace movement with a simple fade or no animation.
- RTL: directional motion mirrors. Things slide in from the start side of the reading direction.
- Motion must never block input or make the user wait to click.
- Do not give every section the same fade-and-rise and every card the same hover lift. That sameness is itself a generated look. Vary the entrance by content type and keep the strongest motion for the moments that matter.
- In single-page apps, clean up on route change: kill or revert scroll triggers and timelines so they do not pile up or fire on the wrong page.

Implementation by stack:

- React: Motion (formerly Framer Motion) for component, layout and route transitions.
- When the project uses Motion, use the Motion AI Kit as described under "Helper tools".
- Vue: built-in `<Transition>` and `<TransitionGroup>`.
- Blade or plain multi-page sites: CSS transitions plus the View Transitions API as progressive enhancement, and a small IntersectionObserver utility for scroll reveal.
- Heavy scroll storytelling on a landing page only: GSAP with ScrollTrigger.
- Check the current docs of whichever library is used before writing its API from memory.

## Pattern library

A menu of patterns that separate crafted work from default output. Pick the ones that fit the project's personality and record the choice in `DESIGN.md`. They are principles to rebuild in the project's own identity, never a look to clone.

Identity:

- A named two-color pairing tied to the domain (for example deep green on warm stone for a plant nursery store, signal orange on slate blue for a logistics tracker). Name the pairing in `DESIGN.md`.
- The page background is a tinted neutral that leans toward the brand color, never flat grey or pure white.
- One brand color carries logo, primary button, active nav item and the main chart series. Semantic colors appear only for status.
- One font family with character, one shared size scale, tabular figures for every number, code and price.
- Offer 3-5 accent presets and light and dark mode through CSS variables when the product is meant to be resold or white-labelled.

Layout:

- Chrome floats: the top bar and the icon rail are rounded shapes sitting on the background, not full-width bars glued to the edges.
- Page-level tabs sit as a segmented control in the top bar, with a solid pill marking the current one.
- The greeting area holds the date, one sentence saying what needs attention today, and the two actions the user most often takes.
- KPI cards differ from each other: each has its own icon color, a small sparkline or thumbnail, and a caption with context ("across 3 branches"), not four clones.
- Every chart has a plain sentence under it that states the takeaway ("68 of 90 orders delivered, 22 still on the road").
- Alert and activity rows are tinted by severity or type, with an icon chip on the start side and a chevron or time on the end side.
- Real product imagery inside lists and cards wherever the domain has physical items.
- Showcase or consumer-facing apps may use a full-bleed photographic background with frosted panels. Keep this out of dense back-office tools.
- Tap targets are at least 44px on touch screens without changing the visual size.

Motion on first load (one choreography, about one second in total, then still):

- Headline words rise into place one after another from behind a mask.
- Cards and list rows fade and rise in order, top to bottom.
- Key numbers count up from zero to their value.
- Charts draw themselves: bars grow from the baseline, lines draw from the start, gauges fill segment by segment.
- Run it once per page visit. Never replay it on data refresh.

Motion in use:

- The active-tab pill slides to the new tab and the label changes color as the pill arrives.
- Page content cross-fades with a small shift when switching sections.
- Theme toggle: the new theme spreads from the toggle instead of snapping.
- Search icon expands into a search field in place.

Signature micro-interactions (at most one or two per product, on its most important actions):

- The control acts out its action: a send button whose icon takes off, a save button that settles into a check, an upload button that shows its progress inside itself.
- A one-time-code field that reacts box by box and confirms when complete.
- A tab or nav marker with a physical feel.
- These confirm that an action started, progressed and finished. Each state (idle, working, done, failed) must be clear, and the control stays usable with motion disabled.

Craft rules behind these:

- Animate transform and opacity only, also for charts and counters where possible.
- Keep animation code in one module (for example `motion.js`) and style per page in separate files, with all look-and-feel values as CSS variables documented in the README.
- A small animation library is fine when it earns its size; keep total dependencies low.

## Dashboard page transitions and content reveal (required)

Every dashboard page gets both: a transition when navigating to it, and an ordered reveal of its content. A page that simply appears is not finished.

- Leaving: the old page's content fades and shifts out fast (about 120-150ms). The shell (rail, top bar) never moves or reloads; only the content area changes. The nav marker slides to the new item at the same time.
- Arriving: the new page builds in reading order. Page title and actions first, then the summary row, then the main block (table, board, chart), then secondary panels. 40-60ms between groups, whole reveal under about 700ms.
- Each content type enters in its own way: table rows cascade from the top, board columns rise one after another, cards fade and rise, numbers count up, charts draw, progress bars fill to their value.
- Give each page a reveal that suits its content, so Orders, Products and Reports do not all enter identically, while durations and easing stay the shared tokens.
- Detail views open from what was clicked: a row or card expands into a side panel or detail page, and closes back to it.
- Data arriving later replaces skeletons with a soft fade, without replaying the whole reveal. Returning to a page already seen in this session plays a shorter version. Tab switches inside a page reveal only the tab's content.
- The user can click and type from the first frame; the reveal never blocks input.
- Implement it once as a small shared page-transition module that every page registers with, not per-page copies. Works for SPA routes (React, Vue) and for Blade through the View Transitions API with a per-page entrance script.
- Record each page's reveal in the Motion part of `DESIGN.md`.

## Public websites: cinematic scroll

For public-facing sites (company, product, landing pages) where a premium result is wanted: the page moves with the scroll the way the best product pages do, and no two sites share one template. This section overrides the restrained motion level of section 6 for these sites. Dashboards stay as described above.

Storyboard first:

- Before any code, write a **Scroll storyboard** in `DESIGN.md`: the page as a list of scenes. For each scene: the one idea it communicates, what is on screen, how it moves as the user scrolls, and which asset it needs.
- One idea per screen. Large type, generous space, few colors. The premium feel comes from this restraint as much as from the motion.

Scene techniques (a menu, pick what serves the story):

- Pinned scene: the stage stays fixed while scroll progress drives the animation, then releases.
- Hero media that scales down from full-bleed into a framed card, or the reverse, as the user scrolls.
- Mask and clip reveals: an image or section opens from a shape, a line or the center.
- Text that changes line by line with scroll progress: lines brighten, fade, or swap while the visual stays pinned.
- Product rotation or exploded view: an image sequence drawn on canvas, or a 3D model, scrubbed by scroll.
- 3D flips and tilts: cards or devices rotate on X or Y with perspective as they enter or as the pointer moves.
- Horizontal gallery inside a pinned vertical scroll.
- Parallax depth: foreground, subject and background move at different speeds.
- Video that plays when in view and pauses when out; scrubbed video for short sequences.
- Feature grid (bento) where each tile has its own small loop or hover reaction.
- Sticky sub-navigation with a buy or contact action that appears after the hero.

Implementation:

- GSAP with ScrollTrigger for pinning and scrubbing; optional smooth scrolling with Lenis; CSS scroll-driven animations as progressive enhancement where supported; Three.js or a model viewer only when a real 3D model exists.
- Scroll-scrubbed motion follows the scroll position, so the duration tokens of section 6 apply only to the non-scrubbed parts.
- Check the current docs of each library before writing its API from memory.
- Designer-made vector animation (icons, loaders, illustrations): Lottie, in the compressed `.lottie` format, lazy-loaded, with playback driven by scroll or a timeline when it should follow the page.
- Explaining a product or diagram part by part: pin it and reveal each labeled part in sequence with the scroll, drawing connector lines as they appear, one clear scroll segment per step.
- Real 3D (product viewer, 3D hero): in React use three with react-three-fiber and drei, postprocessing only lightly. Models as compressed GLB with low polygon counts, the canvas lazy-loaded, pixel ratio capped, rendering on demand for static scenes, and always a poster image fallback for weak devices and reduced motion. Use it only when a real model exists or can be made.

Assets decide the result:

- This style depends on strong visuals: product photos, renders, device mockups with real screenshots, short videos. List the needed assets in the storyboard and ask the user for them early. If they do not exist, design scenes around what does (type, screenshots, diagrams, UI pieces animated in code) and say what a better asset would unlock. Never fill the gap with stock-looking placeholders.

Performance and fallbacks:

- Transform and opacity only; compress sequences and media (AVIF, WebP, modern video codecs); lazy-load everything below the first scene; preload only the first frames.
- Must stay smooth on a mid-range phone. On small screens shorten pins, drop heavy sequences for a single image or short video, and keep content readable without any animation.
- `prefers-reduced-motion`: show every scene as a normal static section with all content visible.
- Content and SEO never depend on the animation: text is real HTML, present in the page from the start.

Not one template:

- Each site gets its own concept and its own signature move, chosen for its product and recorded in `DESIGN.md`.
- Do not reuse the previous project's section order, hero type or signature move. Vary the hero (full-bleed video, pinned product, oversized type, split screen, interactive object), the rhythm of sections, and the navigation style from site to site.
- If two sites by the same team would look like siblings when placed side by side, change the concept before building.

## Plan check before code

After writing the direction in `DESIGN.md` and before building, test it: would this same palette, type and layout have come out for any other project of this kind? If a part reads like the default answer, change that part and note what changed and why. Spend the boldness in one place: one memorable element per page, everything around it quiet. Before finishing, remove one decoration that does not serve the project.

## Quality floor (every screen, without announcing it)

- Accessibility: text contrast at least 4.5:1, visible keyboard focus, full keyboard navigation, labels on icon-only buttons, alt text on meaningful images, never color alone to carry meaning (charts and statuses get a label or icon too).
- Touch: targets at least 44px with space between them, no hover-only actions, feedback on every press and while loading.
- Forms: visible labels (not placeholder-only), the error next to its field saying what is wrong and how to fix it, helper text where needed, focus moved to the first error.
- Navigation: predictable back behavior, a clear current location, deep links that work, no overloaded menus.
- Performance: modern image formats, lazy loading, space reserved for media so the layout does not jump, long lists virtualized.
- Responsive: built mobile-first, no horizontal scroll, zoom never disabled.
- Light and dark themes both checked for contrast when both exist.

## Words in the interface

- Name things the way the user thinks of them, not the way the system stores them.
- A button says exactly what happens ("Save changes", not "Submit"), and the same action keeps the same name through the whole flow, including the confirmation message.
- Errors say what happened and what to do next, without apology or vagueness. Empty states invite the first action.
- Sentence case, plain verbs, no filler. Each piece of text does one job.
- Write real copy for the product in its language; copy can make a design feel as templated as the layout.

## Helper tools

This skill decides the design and what moves and why. These tools help write it correctly. Use them when present; never depend on them.

**Motion AI Kit** (from the team behind the Motion library, formerly Framer Motion):

- What it is: the official `/motion` skill plus a docs MCP. It knows the current Motion APIs for React, Vue and plain JavaScript, searches the live Motion docs, and can write spring curves as CSS.
- When to use it: any project whose motion is written with Motion. Before writing Motion code, check whether `/motion` or the Motion MCP is available in the session and use it for API details, current syntax and spring or easing values, instead of writing Motion APIs from memory.
- Division of work: durations, easing choices, what animates and in which order still come from `DESIGN.md` and this skill. The kit only answers how to express that in Motion.
- If it is not installed and the project uses Motion: carry on with the current docs, and tell the user once that the free skill can be added with `npx motion-ai` (they run it themselves). Do not install it without being asked.
- Not needed for projects animated with GSAP or plain CSS.

## 7. Build one screen, check it, then expand

1. On a new project, build the most important screen fully, with real content, states and motion.
2. Look at it (screenshot or preview where possible) and run the check below. Fix before continuing.
3. Only then apply the same system to the remaining pages, reusing components and tokens.
4. After each piece of work, update the Components part of `DESIGN.md` with anything new.

Check:

- Would someone guess the domain of this project from the screen alone, without reading the text?
- Is there a clear first thing the eye lands on?
- Does anything from the banned list appear?
- Do all values come from the tokens in `DESIGN.md`?
- Does every animation have a job, and does the page still work with motion disabled?
- Does every dashboard page have its transition and its content reveal?
- Is RTL correct for alignment, icons with direction, and motion?
- Does it hold up on mobile width?
- Does it pass the quality floor: contrast, keyboard focus, touch targets, form errors?
- Does the copy use the user's words, with buttons that say what they do?

Finish by telling the user, in a few lines, what was built and what changed in `DESIGN.md`.
