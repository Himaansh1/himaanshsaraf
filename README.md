# Himaansh Saraf — Portfolio

Personal portfolio site for **Himaansh Saraf** — a 9th grade student preparing for NEET
with the goal of becoming a doctor.

🔗 **Live site:** _(add your GitHub Pages link here once it's deployed)_

## About the site

A single-page portfolio covering:

- **About** — who Himaansh is and what drives him
- **Stats** — Olympiad medals, COP summits, years scouting, art exams
- **Motivation** — quotes on discipline and hard work, each with its meaning
- **Interests** — hobbies, tech, academics, and soft skills in interactive bubbles
- **Achievements** — art exams, four international Olympiad medals (with certificates),
  COP26–28 participation, and scouting
- **Gallery** — artwork _(appears automatically once images are added to `art/`)_
- **Journey** — a timeline of how he got here
- **The Road Ahead** — NEET, medical school, and becoming a doctor
- **Contact** — email and phone

## Built with

Plain **HTML, CSS, and JavaScript** — no frameworks, no build step, no dependencies.
The entire site is one self-contained `index.html` file.

Notable details:

- Light/dark themes that follow the device setting, with a manual toggle
- Magnetic cursor, scroll-reveal animations, and count-up statistics
- Certificate lightbox with keyboard and screen-reader support
- Fully responsive across phones, tablets, and laptops
- Respects `prefers-reduced-motion` throughout
- Certificate images are embedded as data URIs, so the page works standalone

## Files

| File | Purpose |
|------|---------|
| `index.html` | The complete site — markup, styles, scripts, and embedded certificates |
| `og-image.png` | Social share preview card (WhatsApp, X, etc.) |
| `certificates/` | Full-resolution certificate originals (backup; the site embeds its own copies) |
| `art/` | Artwork images — add `art-1.jpg` … `art-6.jpg` to switch the Gallery on |
| `_headers` | HTTP security headers (applies on Netlify/Cloudflare Pages; ignored by GitHub Pages) |

## Running it

Open `index.html` in any browser. That's it — there's nothing to install or build.

## Adding artwork

Drop images into `art/` named `art-1.jpg` through `art-6.jpg`. The Gallery section and
its nav link reveal themselves automatically; any missing slot is removed on its own,
so there are never broken tiles.

---

© 2026 Himaansh Saraf. All rights reserved.
