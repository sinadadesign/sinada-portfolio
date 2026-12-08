---
name: sinada-portfolio-architect
description: Build, extend or optimize the SINADA Design (سنادة) portfolio site, a single-file dark brand-identity portfolio with a pull-cord lamp intro, 3D bilingual cube, 3D circular gallery, brush-pen canvas cursor, hover sounds and a password-protected /admin. Use for any change to sinadadesign/sinada-portfolio.
---

# SINADA Portfolio Architect

Single deliverable: `index.html` (inline CSS and JS, data in `<script id="sd-data" type="application/json">`), plus `logo.png`, optional `ambient.mp3`, and `admin/index.html` (a 10-line loader). No build step, no framework, no bundler. Hosted on GitHub Pages.

## 1. Brand identity

- Name: **SINADA Design** (Arabic: **سنادة**). Owner: Mujahid Sinada, freelance graphic and brand-identity designer. Bilingual Arabic/English is the core selling point.
- Surface: carbon-fiber dark. Page `#080808`, intro `#050505`, cards `#111111`, lines `rgba(255,255,255,.08)`.
- Accent: royal orange `#D16002` (`--acc`), hover `#E56B00` (`--acc2`), glow `rgba(209,96,2,.35)`. Warm highlight yellow `#FFD98A` / `#FFE9B8` / `#FFC24D` only for light, lamp, pen-trail head and hints.
- Type: Anton (display, uppercase, tight leading), Cairo (Arabic and body), Caveat 700 (script "Design" signature, rotated about -3 to -4deg), Syne 800 (English cube faces).
- Style: minimalist, high contrast, large type, one accent. Orange is for action and focus, never for body text. No gradients on text, no pastel UI chrome. Project imagery may be colorful; the shell never is.
- Logo: `logo.png` (rounded square, 40px nav, 72px footer). An inline SVG fallback (`FB`) swaps in if it fails to load.
- Copy: short, confident, sentence case. No em dashes in UI text.

## 2. Interactive architecture (keep all of these intact)

1. **Pull-cord lamp intro** (`#intro`). Carbon-fiber CSS background, swaying lamp (`sway` keyframes), draggable cord (`.pull`, pointer events, pull 26px or tap/Enter/Space to fire). Fire sequence: click sound, then `lit` (filament and glass light up, glow fades in), `go` at 950ms (flood radial scales and the screen fades), removed at 2600ms. `nav, main, footer` are `inert` while it shows. Skipped entirely on `/admin`.
2. **3D rotating bilingual cube** (`#cube`, 6 faces alternating Arabic white `.ar.w` and English orange `.en.o`: تميّز / Impact / هوية / Elevate / ثقة / Iconic). Driven by one rAF loop that sets `rotateX/rotateY`. Hover slows it, lights the face (`.hot`, scanlines and letters lifting in Z with a holographic glow) and plays the hum.
3. **Luxury showroom (home page).** A compact hero (small headline, compact cube) sits above the showroom `#show`: a CSS 3D stage with perspective `--P:1100px` and horizon `--oy:20%`. Layers, back to front: far logo `.sr-bg` (dimmed, behind a warm glow, gentle parallax from the pointer and from the carousel position), floor `.sr-floor` (a plane `rotateX(90deg)` in its own perspective layer with a faint grid, warm pool and a fade mask), `.sr-pool` light pool, `.sr-cone` spotlight (clip-path cone, fixed over the centre pedestal), then `.sr-world` with one `.pd` per project: framed cover on a pedestal disc with a flipped, masked floor reflection. Items sit on a looping deep arc: `place()` sets only `transform` (translate3d, rotateY, scale) and `opacity`, plus `z-index`, from the fractional position `pos` with wrapped distance `wrapD`; items at the far side fade to 0 so the loop never pops. Navigate by drag (inertia and snap), arrow buttons, Left/Right keys, or clicking a side pedestal; clicking the centre pedestal (or "Open showcase") opens the circular gallery. Category filters rebuild `vis`. One rAF loop runs on demand and sleeps when settled or off-screen (`IntersectionObserver`). Floor and items are separate perspective containers with identical `perspective` and `perspective-origin` so they project consistently without 3D sorting problems; reflections must stay in the item layer, never in the floor. Keep `renderCards()` as the entry point (admin calls it).
4. **3D circular brand gallery** (`#modal`, `#ring`). N slides placed by `rotateY(k*360/N) translateZ(R)`, `R = (w/2)/tan(PI/N)*1.08`. Drag with inertia, wheel, arrows, buttons, snap to the nearest slide. Hover focus (mouse only): `setHot()` adds `.hot` to the slide under the pointer and `.hov` to the ring. The hot slide lifts via `--lift` (inside `translateZ(calc(R + var(--lift)))`), uses the independent `scale:1.08` property, gets an orange glow and a bilingual "اضغط للتكبير · Click to zoom" pill (`::after`). The other slides get a frosted haze (`::before` gradient fading in, plus `scale:.96`), never `filter:blur`. Click a slide to open the zoom lightbox (`#lb`): wheel and double-click zoom (max 5x), drag to pan, arrows, Esc returns to the ring and re-aligns it to the slide you were viewing.
5. **Brush-pen canvas cursor.** `#cur` is an inline SVG pencil/pen (orange tip, cream collar, white body, hotspot at 2,2). `#trail` is one fixed full-viewport `<canvas>`, `pointer-events:none`, z-index 699 (cursor 700). Trail: points live 480ms, each segment is stroked twice (wide soft orange with `lighter` blending, then a thin line fading from cream-yellow to orange), width `1 + 8*life^2` so it tapers to nothing. Only the dirty rectangle is cleared. The loop stops when no points remain. The cursor grows and tilts over `a, button, .slide, .pull` and hides over inputs.
6. **Sound policy: short one-shot effects only.** Web Audio, no files. There is no background music, no ambient pad, no drone, no loop, no `<audio>` tag. Every voice has a fixed stop time (all under about 200ms): `click` (pull-chain "tak-tik", about 130ms, plays when the cord is pulled), `tick` (about 45ms, quiet glassy tick on hover over cards, gallery images, tabs, filters, buttons), `hum` (a higher soft tick for the cube), `whoosh` (about 200ms, ring turns and lightbox). Hover sounds are mouse-only and stay locked until the lamp is lit (`SND.arm()` is called in the intro `fire()`); they also need the nav toggle on (`localStorage["sd-sound"]`). Never add a sustained oscillator, looping buffer or `setInterval` audio. Slide hover ticks are skipped while the ring is moving (`ringRun||drag`).
7. **Admin route.** `admin/index.html` and root `admin.html` are plain redirects (meta refresh plus `location.replace`) to `index.html#admin`. They never `fetch` (fetch fails on `file://` and was the cause of "Could not load the site"). `index.html` sets `ADMIN_ROUTE` from the path (`/admin`, `/admin/`, `/admin.html`), the hash (`#admin`) or `?admin`; `SITE_URL` is where Close returns to. Admin mode removes the intro and hides nav/main/footer. The public site has no lock button or edit controls. Login uses PBKDF2-SHA256 (200,000 iterations, 16-byte salt) stored as `DATA.auth`; a legacy plain `pin` forces setting a password on first login. Failed attempts back off (1.5s per failure, max 8s). Add, edit, reorder and delete projects; images are resized to 1200px and converted to WebP/JPEG. "Save & Export" serializes the live `outerHTML` with fresh JSON into a new `index.html`. Drafts live in `localStorage["sd-draft"]`. Never ship a plain-text password. Publishing still requires the owner's GitHub login.

Data model: `{projects:[{id,n,ar,c,col,bg,s,cover,imgs[]}], auth?}`. Categories: brand, logo, pack, social, type.

## 3. Frontend and animation rules

- Vanilla JS, no dependencies. The 3D here is CSS 3D (`perspective`, `preserve-3d`, `translateZ`) driven by rAF. Reach for Three.js only for real geometry or lighting; if added, load a pinned version from cdnjs/jsdelivr, render on demand (not a permanent loop), cap `devicePixelRatio` at 1.5 to 2, and dispose of geometry/materials/renderers on close.
- Animate only `transform` and `opacity`. Pair with `will-change` only on elements that are actively animating, and drop it when idle (`.card` gets it on hover only; `.lb img` only while `.lb.act`).
- One rAF loop per effect, started on demand and stopped when idle (tilt, ring, trail, cube). Never run a permanent loop for something that is not moving.
- Respect `prefers-reduced-motion` in CSS (`animation:none`) and JS (trail off, cube static).
- Accessibility: real `<button>` elements, `aria-label` on icon buttons, `:focus-visible` outline in `--acc`, `inert` on the page under modal overlays, Escape closes layers in order (lightbox, gallery, admin).
- Arabic text: `lang="ar" dir="rtl"`, Cairo font; never uppercase it or letter-space it.
- Keep markup, CSS and JS in the one `index.html`. The export function re-serializes the live DOM, so anything injected at runtime must be removed or idempotent (the `<base>` tag is stripped on export).

## 4. 60fps GPU rules (performance contract)

Do not remove any feature to gain speed. Make it cheaper instead.

- **No live `filter: blur()` and no `backdrop-filter`.** Fake glass with a darker translucent gradient. Fake glow with a pre-rendered `radial-gradient` on a pseudo-element whose `opacity` (not `box-shadow`) transitions.
- **No animating `box-shadow` or `text-shadow`** on large or many elements. Cards keep one static `0 12px 24px rgba(0,0,0,.5)` and the orange glow is a `::before` radial gradient fading with opacity. Cube glow is a gradient layer, and the `holo` pulse animates opacity. Big color transitions (intro watermark) cross-fade opacity instead of animating `color`.
- Only one allowed animated `box-shadow`: the single hovered gallery slide (one layer, 400ms).
- Static decorative shadows that would be heavy (the `.slash` divider) are a pseudo-element gradient, not a blur shadow.
- `backface-visibility:hidden` and `transform:translateZ(0)` on 3D cards, slides and their images to promote stable GPU layers. Use `contain: layout paint` on slides.
- **Pointer and scroll handlers:** `{passive:true}` always; never read layout in a handler. Cache `getBoundingClientRect()` on `pointerenter` and invalidate it on scroll through one rAF-throttled flag. Debounce `resize` (120-150ms). Handlers only store values; the rAF loop does the work.
- **Pause what nobody sees:** `IntersectionObserver` on the hero stage pauses the cube loop and CSS float; the cube also pauses while the intro covers it (`body.intro-on`), while the gallery is open (`body.gal`), and when `document.hidden`. Dispatch `sd:wake` to restart loops after a state change. The trail loop stops when empty or when the tab is hidden.
- **Images:** `loading="lazy" decoding="async" draggable="false"` on grid thumbnails. Gallery slides use `decoding="async"` and stay eager so the ring never shows blank faces mid-rotation. Uploaded art is resized to 1200px and recompressed in the admin. Keep `width/height` or `aspect-ratio` so nothing shifts layout.
- Canvas: cap DPR at 1.5, clear only the dirty rect, use `globalCompositeOperation:"lighter"` for glow instead of `shadowBlur`.
- Check before shipping: no console errors, cube idle behind the intro, trail fully clears after about 0.5s of stillness, no native cursor visible anywhere on desktop.

## 5. Mobile vs desktop

- Desktop gate: `matchMedia("(hover:hover) and (pointer:fine)")`. Only then: pen cursor, trail canvas, `cursor:none`, card 3D tilt, hover sounds. On other devices the `#cur` and `#trail` nodes are removed from the DOM in JS and hidden in CSS (`@media(hover:none),(pointer:coarse)`), and no pointer listeners are attached.
- Under the fine-pointer media query, hide the native cursor on everything with `*,*::before,*::after{cursor:none!important}` and restore `cursor:text` on inputs. A plain `body{cursor:none}` is not enough: `cursor:grab` and `cursor:zoom-in` on the gallery override it and show the native cursor beside the pen.
- Breakpoints: 900px (about and hint collapse), 800px (hero single column, smaller cube), 700px (hide WhatsApp in nav, filters become a horizontal scroller, ring 70vw, controls centered at the bottom), 520px (nav wordmark hidden), 380px (tighten tabs).
- Touch: the ring uses pointer events with `touch-action: pan-y`; the lightbox image uses `touch-action:none`. Tap or Enter fires the lamp cord. Tap targets are 44px or larger.

## 6. Workflow for future changes

1. Treat `index.html` as 1.8MB: the single `sd-data` line holds base64 images. Never print it. View with `awk '{print substr($0,1,300)}'`, edit with a script that asserts each target string occurs exactly once (`str.count(a)==1`) before replacing.
2. Add new CSS as a clearly labelled block at the end of `<style>`; add JS inside the existing sections. Do not reorder existing code.
3. Test headlessly (Playwright, Chromium): intro fires by focusing `#pull` and pressing Enter (the swaying lamp is never "stable" for `click`), cube idle then spinning, trail pixels present then cleared, gallery cursor computed style is `none`, mobile context removes `#cur` and `#trail`, no page errors.
4. Commit the three things together: `index.html`, `admin/index.html`, and any docs.
