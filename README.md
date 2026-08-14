# Himaansh Saraf — Portfolio

Personal portfolio site for **Himaansh Saraf** — a 9th grade student preparing for NEET
with the goal of becoming a doctor.

🔗 **Live site:** https://himaansh1.github.io/himaanshsaraf/

## About the site

A single-page portfolio covering:

- **About** — who Himaansh is and what drives him
- **Stats** — Olympiad medals, COP summits, years scouting, art exams
- **Motivation** — quotes on discipline and hard work, each with its meaning
- **Interests** — hobbies, tech, academics, and soft skills in interactive bubbles
- **Achievements** — art exams, four international Olympiad medals (with certificates),
  COP26–28 participation, and scouting
- **Gallery** — nine paintings and sketches, each with a note on why it was made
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
- Every image ships twice: a compact copy embedded in the HTML shows instantly,
  then the full-quality file from `art/` or `certificates/` is swapped in once it
  loads. If those folders are missing, the embedded copies simply stay.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The complete site — markup, styles, scripts, and embedded images |
| `og-image.jpg` | Social share preview card (WhatsApp, X, etc.) |
| `certificates/` | Full-resolution Olympiad certificates (`ifeo`/`ifso`/`ifco`/`ifmo`.jpg) |
| `art/` | Full-resolution artwork, `art-1.jpg` … `art-9.jpg` |
| `sitemap.xml`, `robots.txt` | Search-engine indexing |
| `_headers` | HTTP security headers (applies on Netlify/Cloudflare Pages; ignored by GitHub Pages) |

## Running it

Open `index.html` in any browser. That's it — there's nothing to install or build.

## Adding artwork

Add a `<figure class="art-card">` to the gallery grid in `index.html` pointing at
`art/art-10.jpg`, and drop the file into `art/`. A tile whose image fails to load
removes itself, and if every tile goes the section and its nav link hide too — so
there are never broken images.

---

© 2026 Himaansh Saraf. All rights reserved.
