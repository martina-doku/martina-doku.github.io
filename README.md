# Personal website, version 1 (work in progress)

One page: Publications, Projects, CV and Contact. Address: https://martina-doku.github.io/

## Still to add

- Publication figures: in `assets/pubs/` (16:10), one per paper.
- Project media: all four projects have an image or video in `assets/projects/`. To change one, replace the file or the `<img>`/`<video>` tag in its `<article class="proj">` block (16:10 works best; keep videos short, silent and under ~5 MB).

## Files

- `assets/cv-martina-doku.pdf`: web copy of the CV, with the phone number removed.
- `assets/steel.jpg`: brushed-steel texture (generated, free to use) for the wall, plates and footer.
- `assets/og-image.jpg`: link-preview image (currently the robot clip still; replace with your photo later).
- `assets/fonts/`: Tenor Sans (name and headings) and Archivo (text), self-hosted (SIL Open Font License).

## Adding a paper or project

Copy one `<article class="pub">` (Publications) or `<article class="proj">` (Projects) block and edit it.
Papers under review are deliberately left out of the page.

## Working privately

Keep this version on a separate branch (for example `redesign`) or only on your computer.
GitHub Pages publishes only the `main` branch, so the live site stays unchanged until you merge.
