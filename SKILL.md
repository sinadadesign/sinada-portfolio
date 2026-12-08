---
name: sinada-portfolio-architect
description: Build, extend and optimize the SINADA Design (سنادة) portfolio website - a single-file dark luxury portfolio with a pull-cord lamp intro, 3D bilingual hologram cube, 3D circular brand gallery with lightbox, brush-nib cursor trail, synthesized sound, and a password-protected /admin route. Use for any change to sinadadesign/sinada-portfolio, for new sections that must match its brand, or for performance and mobile fixes.
---

# SINADA Portfolio Architect

## 1. Repository and delivery rules
- `index.html` is the whole site: HTML, CSS, JS and the project data live in one file, ready for GitHub Pages with no build step.
- `admin/index.html` is a tiny loader. It fetches `../index.html`, injects `<base href="../">`, and rewrites the document so the address stays `/admin/`. Never copy site code into it.
- `logo.png` sits beside `index.html`. Optional: `ambient.mp3` (loops at volume 0.2; if missing, the synthesized pad plays).
- Project data is JSON in `<script id="sd-data" type="application/json">`: `{projects:[{id,n,ar,c,col,bg,s,cover,imgs[]}], auth:{s,i,h}}`. Images are compressed data URIs (max 1200px wide, WebP with JPEG fallback).
- Export (Admin > Save & Export) rebuilds the file from `SRC`, a copy of `document.documentElement.outerHTML` captured at the very first line of the main script. Rules that keep export safe: capture `SRC` before any JS touches the DOM, build dynamic DOM only after it, strip `<base>` tags on export, escape `<` as `\u003c` inside the JSON, replace only the `sd-data` block.
- Always deliver complete files. Verify with `node --check` on the extracted script and a Playwright run (see section 9).

## 2. Brand identity
- Name: **SINADA Design** (Latin) and **سنادة** (Arabic). The logo is a white sliced "SINADA" wordmark with a pencil-shaped I and a script "Design", on orange. Use `logo.png`; if it fails to load, fall back to the inline SVG recreation.
- Palette: carbon black `#050505` (intro, carbon-fibre texture), page background `#080808`, cards `#111111`, white `#FFFFFF`, muted text `#A0A0A0`, royal orange `#D16002` (hover `#E56B00`, glow `rgba(209,96,2,.35)`). Warm yellow (`#FFD98A`, `#FFE3A3`) is used only for light sources (the bulb, hologram highlights), never as a UI fill.
- Text on orange is black (`#000`) for contrast; white on orange only for large display text.
- Typography: Anton (uppercase display headings, echoing the heavy logo), Caveat 700 (script accents like "Design"), Cairo 800/900 (Arabic, `dir="rtl"`, never split Arabic words into letter spans), Syne 800 uppercase (English words on the cube), Inter-like system sans for body.
- Motif: diagonal slice and paper-cut depth (slanted orange divider, clipped card labels, diagonal shine on hover). Minimalist, high contrast, generous spacing, bilingual Arabic/English everywhere.
- Voice: short, confident, studio tone. Pull-cord prompt: `اسحب الحبل` / "Pull the cord".

## 3. Interactive architecture
1. **Lamp intro** (`#intro`, z-index 600): carbon texture, faint "SINADA" background type, hanging bulb with a brass pull-cord bead. Pull by drag (>=26px), tap, click or Enter/Space. Sequence: `lit` (bulb glow, sound click + lamp tone) then `go` after 950ms (flood + fade) then remove after 2.6s. Main content is `inert` while it shows. Skipped on `/admin`. Reduced-motion users skip the animation.
2. **Hero cube** (`#cube`, 6 faces): front `تميّز`, right `IMPACT`, back `هوية`, left `ELEVATE`, top `ثقة`, bottom `ICONIC`. Arabic white, English orange. Rotation is JS-driven (speed lerps to 4% on hover). On hover the hovered face's English letters are split into spans that pop to translateZ 35-55px with staggered delays, Arabic words pop as one element with two orange depth ghost layers (keeps ligatures intact), plus a transform-animated scanline overlay.
3. **Portfolio grid**: pill-indicator category filters (All, Brand Identity, Logo Design, Packaging & Mockups, Social Media Kits, Typography) with an empty-state message; 3D tilt cards (scale 1.04, +/-8deg) with an orange inner glow and "Open Showcase" badge.
4. **3D ring gallery** (`#modal`): each project's images on a CSS 3D cylinder (`rotateY(k*360/N) translateZ(R)`, `R = max(260, (w/2)/tan(PI/max(N,4)))*1.08`), `object-fit: contain` in a square `#1A1A1A` frame. Drag, wheel, arrows, keys, inertia then snap. Tap detection: pointerup with <6px movement uses `elementFromPoint` (pointer capture hides the real target).
5. **Lightbox** (`#lb`, z-index 120): image up to 92vw x 88vh, wheel zoom (1x-5x), double-click zoom, drag to pan, arrows/keys. Back hierarchy: image -> ring ("Back to 3D Circle", Esc) -> grid ("← Back to All Projects", Esc).
6. **Brush cursor**: SVG pen nib (tip is the hotspot) plus one `<canvas id="trail">` (`pointer-events:none`, z-index 699). Trail = last 480ms of points, tapered width `1 + 8*life^2`, orange glow pass (`lighter`) plus a yellow-to-orange core, dirty-rect clearing, rAF runs only while points exist. Created only when `(hover:hover) and (pointer:fine)`; removed completely on touch.
7. **Sound** (Web Audio, no files): cube hover hum, 60ms card tick, whoosh on ring step and lightbox open, lamp click/tone. Ambient pad loops Am/F/C/G, or `ambient.mp3` if present. Toggle button in the navbar ("🔊 Sound On / 🔇 Muted", saved in `localStorage` key `sd-sound`). Audio unlocks on first pointerdown/keydown (not on the toggle itself). Effects peak about 0.2, music bus 0.25. Suspend on `visibilitychange`.
8. **Admin** (`/admin/` only, no visible button or shortcut): password login using PBKDF2-SHA-256 (200k iterations, random salt, stored as `auth`), failed-attempt delay, forced password change if the legacy plain `pin` exists. Panel: add/edit/delete/reorder projects, cover + multi-image upload with canvas compression, draft in `localStorage` key `sd-draft`, export. Honest limit: client-side only; real protection is GitHub write access.

## 4. Performance rules (60fps target)
- No live `filter: blur()` or `backdrop-filter`. Fake glass with opaque-enough gradients. Replace glows with pre-rendered `radial-gradient` pseudo-elements and animate only `opacity`.
- Never animate `box-shadow`, `text-shadow`, `background-position`, `width/height`, `top/left`. Animate `transform` and `opacity` only. Apply `will-change: transform` to ring, lightbox image, hovered card, hot cube scanline; never to everything.
- `backdrop-filter`, `filter` and `opacity < 1` on an element flatten `transform-style: preserve-3d`. Put glass on a leaf pseudo-element, not on a face that has 3D children.
- Every rAF loop must be able to stop: tilt loop runs only for cards with pending motion, ring loop stops when settled (`kick()` restarts it), cursor trail stops when no points remain, cube loop stops off-screen (IntersectionObserver), while the gallery is open, and when the tab is hidden (`sd:wake` event restarts it).
- Throttle input: pointermove only stores coordinates, work happens in rAF; cache `getBoundingClientRect` and invalidate on a passive scroll listener; debounce `resize` (120ms); passive listeners everywhere except wheel handlers that call `preventDefault`.
- Images: `loading="lazy" decoding="async"` on grid cards, `decoding="async"` on ring and lightbox images; compress uploads to 1200px WebP; `contain: layout paint` on ring slides.
- Update text only when it changes (counter), write `style.transform` once per frame, avoid layout reads inside loops.

## 5. Frontend, 3D and animation practice
- This site uses CSS 3D transforms, `perspective`, `requestAnimationFrame` with lerp, Web Audio and Canvas 2D. It uses no Three.js and no GSAP, and no framework. Keep it that way unless a feature needs real WebGL (meshes, lighting, shaders).
- If Three.js is ever needed: load a pinned UMD build from `cdnjs.cloudflare.com`, cap `devicePixelRatio` at 1.5-2, share one renderer, dispose geometries/textures, render on demand, and pause when off-screen. Use GSAP only for sequenced timelines that CSS keyframes cannot express; pin the version and respect `prefers-reduced-motion`.
- Easing: `cubic-bezier(.2,.8,.2,1)` for entrances, `ease-in-out` for ambient sway, springs (`cubic-bezier(.3,1.7,.5,1)`) for the pull cord.
- Arabic: never apply per-letter transforms or letter-spacing to Arabic (breaks joining). Use whole-word layers.
- Escape all user-entered text (`esc()`), including text placed inside generated SVG.

## 6. Responsive rules
- Desktop (hover + fine pointer): custom cursor, trail, tilt, cursor-based hover sounds. Desktop layout, proportions and interactions must not change when editing mobile CSS; scope mobile fixes to `@media (max-width:700px)` / `(max-width:380px)`.
- Mobile/touch: no cursor, no trail, no hover-only features, 44px minimum tap targets, filters scroll horizontally in one row, navbar icons stay in place (sound button collapses to its icon, logo text hides under 520px), no horizontal overflow (check `scrollWidth == innerWidth` at 390 and 360px), ring width 70vw, info text clear of controls.
- Respect `prefers-reduced-motion`: no sway, no cube spin, instant intro.

## 7. Accessibility
- Intro cord is a real `<button>` with an aria-label and keyboard support; main content is `inert` until the light is on. Dialogs use `role="dialog" aria-modal`. Visible focus styles on interactive elements. Cube faces carry `aria-label`.

## 8. How to change things safely
1. Read the relevant section of this file, then edit `index.html` with targeted replacements that assert each anchor exists exactly once.
2. Keep admin and export working: re-run an export, open the exported file, confirm project count, images and no `<base>`.
3. Never put plaintext secrets in the file.

## 9. Test checklist
- `node --check` on the extracted `<script>` body.
- Serve over `http://localhost` (the admin route and `crypto.subtle` need it) and test with Playwright at 1280x800 and 390x844 (touch): intro pull, filters, tilt, ring drag, lightbox, Esc chain, `/admin/` login, export, mobile cursor absent.
- Count rAF callbacks per second in idle states to prove loops stop.
- Pitfalls already met: filtered category with zero projects (show the empty message), Playwright cannot click the swaying cord (use keyboard Enter), headless runs are noisy so compare ratios not absolutes.

## 10. Skills and tools used to build this project
- Claude `frontend-design` skill (distinctive, non-templated visual design), Playwright for verification, Web Audio API, Canvas 2D, IntersectionObserver, PBKDF2 via `crypto.subtle`.
