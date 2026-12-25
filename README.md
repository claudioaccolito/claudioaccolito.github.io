# claudioaccolito.github.io

Personal site on GitHub Pages: a small hub that links my experiments.

- [Paper Plane](https://claudioaccolito.github.io/paper-plane/) — 3D paper plane game ([repo](https://github.com/claudioaccolito/paper-plane))
- [Sunset Poem](https://claudioaccolito.github.io/sunset-poem/) — a day that scrolls by with the page ([repo](https://github.com/claudioaccolito/sunset-poem))
- [Mambo Pilot](https://claudioaccolito.github.io/mambo-pilot/) — fly a Parrot Mambo over Web Bluetooth ([repo](https://github.com/claudioaccolito/mambo-pilot))
- [Edicola](https://claudioaccolito.github.io/news/) — text-only, privacy-first news reader PWA ([repo](https://github.com/claudioaccolito/news))
- [Habits](https://github.com/claudioaccolito/habits) — self-hosted habit tracker (links to the repo: it needs its own server, so there is no Pages version)

Every other experiment is its own repository with GitHub Pages enabled, so it is served under `/<repo-name>/`.

Files: `index.html` (the hub), `404.html`, `css/base.css` + `css/hub.css`, `js/stars.js` (starry background), `fonts/` (EB Garamond and Inter, SIL Open Font License, see `fonts/OFL.txt`).

Static files, no build step. To add an experiment, copy one of the `<article class="card">` blocks in `index.html`.
