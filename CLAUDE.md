# SINADA Design portfolio - project guide for Claude

Repository: sinadadesign/sinada-portfolio (GitHub Pages, static, no build step).

## Read first
Use the skill `.claude/skills/sinada-portfolio-architect/SKILL.md` for every change. It holds the brand rules, the interactive specs, the performance rules and the test checklist. This file is only the quick reference.

## Files
- `index.html` - the entire site (HTML, CSS, JS, project data JSON, compressed images).
- `admin/index.html` - loader for the password-protected `/admin/` route. Do not copy site code into it.
- `logo.png` - official logo. `ambient.mp3` - optional background music.

## Brand
SINADA Design / سنادة. Carbon black `#050505` / `#080808`, cards `#111111`, white, muted `#A0A0A0`, royal orange `#D16002` (hover `#E56B00`). Warm yellow only for light sources. Fonts: Anton, Caveat, Cairo (800/900), Syne 800. Diagonal-slice motif, bilingual Arabic/English.

## Features that must never be removed
Lamp pull-cord intro, 3D bilingual hologram cube, filterable project grid with 3D tilt, 3D circular gallery, full-screen lightbox with back navigation, brush-nib cursor with canvas trail (desktop only), synthesized hover/whoosh sounds with the Sound toggle, `/admin/` password route with export, mobile layout.

## Hard rules
- No live blur or backdrop-filter, no animated shadows. Animate transform and opacity only.
- Every rAF loop must stop when idle or off-screen.
- Desktop layout stays unchanged when fixing mobile; mobile fixes live in max-width media queries.
- Cursor and trail are removed completely on touch devices.
- Never write plaintext passwords. The admin password is a salted PBKDF2 hash.
- Never split Arabic words into per-letter transforms.
- Deliver complete files, verified with `node --check` and a browser test over http://localhost.

## Workflow
1. Edit `index.html` with exact-match replacements.
2. Test desktop (1280x800) and mobile (390x844 touch).
3. Test `/admin/`: login, add project, export, reopen the exported file.
4. Commit `index.html`, `admin/index.html`, `logo.png`, `CLAUDE.md`, `.claude/`.
