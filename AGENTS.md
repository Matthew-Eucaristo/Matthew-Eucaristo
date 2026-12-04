# GitHub profile README

`README.md` renders on github.com/Matthew-Eucaristo. Terminal style: `$ command` headings, few sections (details live in `<details>`), no emoji walls, badge grids, stat cards, typing SVGs or invented numbers. Every claim and description comes from the real repo.

All visible text is lowercase: prose, names, acronyms, alt and aria labels, and the text in the generated SVGs (`cards/cards.json` copy is stored lowercase; the builders lowercase repo names, dates and graph labels). Keep exact case only where case is meaning: inline code, commands, URLs, paths and keymaps such as `K`.

- Never put a private or unreleased repo's name in `graph.json`.
- Pure SVG + CSS/SMIL so it animates in a README; honour `prefers-reduced-motion`. The first frame must be complete without animation (some viewers, such as the GitHub mobile app, never play it): nothing important may start at opacity 0; the spotlight uses negative delays so slide 0 is visible at t=0. Spotlight copy comes from each project's real README. Check a slide by opening the SVG and seeking `document.getAnimations()` + `setCurrentTime()`; headless `--virtual-time-budget` screenshots are unreliable for this.
- `docs/index.html`: interactive graph, served by GitHub Pages from `main /docs` at matthew-eucaristo.github.io/Matthew-Eucaristo.
- No PII beyond what the profile already shows. Commit with the GitHub noreply identity. Ask before pushing or enabling Pages.
