# SINADA Design portfolio (sinadadesign/sinada-portfolio)

Single-file, dependency-free portfolio for SINADA Design (سنادة), a bilingual Arabic/English brand-identity studio. Deployed on GitHub Pages.

**Before changing anything, read `.claude/skills/sinada-portfolio-architect/SKILL.md`.** It is the source of truth for brand, architecture, animation and performance rules.

## Files

- `index.html`: entire site (inline CSS and JS). Project data and password hash live in `<script id="sd-data" type="application/json">`. About 1.8MB because images are base64; never print it in full.
- `admin/index.html` and `admin.html`: redirects to `index.html#admin` (no fetch, works on file:// and any host). First login uses the legacy PIN in the data, then asks for a new password.
- `logo.png`: brand mark.

## Hard rules

1. Keep every existing feature: lamp intro, 3D cube, 3D gallery with lightbox, pen cursor and trail, hover sounds, `/admin`. Optimizations must never remove one.
2. Palette: `#080808` / `#050505` carbon-fiber dark, `#D16002` orange accent (`#E56B00` hover), `#FFD98A` warm highlight. Fonts: Anton, Cairo, Caveat, Syne.
3. Animate only `transform` and `opacity`. No live `blur()`, no `backdrop-filter`, no animated `box-shadow` or `text-shadow` on big or many elements. Use radial-gradient pseudo-elements.
4. Passive, throttled (rAF) or debounced listeners. Pause off-screen or covered loops (`IntersectionObserver`, `body.intro-on`, `body.gal`, `document.hidden`).
5. Desktop-only (`(hover:hover) and (pointer:fine)`): pen cursor, trail, tilt, hover sounds. Touch devices get none of it, and the nodes are removed.
6. Honor `prefers-reduced-motion`.
7. Sound = short one-shot effects only (under about 200ms). No music, drones, pads or loops. Hover sounds only after the lamp is lit and sound is on.
8. Gallery hover: hovered slide lifts, scales 1.08 and glows; others frost over with a gradient overlay (no `filter:blur`).
9. Home page is a luxury showroom: compact hero, projects on pedestals along a looping 3D arc with a fixed spotlight, far logo with subtle parallax. Keep it uncluttered and mobile-safe (no horizontal scroll). Only `transform`/`opacity` move; reflections live in the item layer.
10. Never store a plain password. Admin uses PBKDF2-SHA256 hash in `DATA.auth`.

## Edit and test

- Patch with a script that asserts each anchor string appears exactly once; add new CSS as a labelled block at the end of `<style>`.
- Test with headless Chromium: no console errors, intro fires (focus `#pull`, press Enter), cube idle behind intro, trail clears when still, `cursor:none` in the gallery, `#cur` and `#trail` absent in a touch context.
- Export from `/admin/` ("Save & Export index.html") replaces `index.html`; commit it alongside `logo.png`.
