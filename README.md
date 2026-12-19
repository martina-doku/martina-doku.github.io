# martinadoku.github.io

Personal website of Martina Doku, version 0 ("under construction").

## Files

- `index.html`: the page (text, styles and a few lines of script, all in one file)
- `assets/under-construction.mp4`: robot clip (no audio, square crop, colour-graded, 2× speed, 24 s, 2.7 MB)
- `assets/under-construction.jpg`: still frame, shown before the video loads and to visitors who turn off motion
- `assets/og-image.jpg`: the image shown when the link is shared on LinkedIn, X, etc.
- `assets/fonts/`: Literata typeface, self-hosted (SIL Open Font License)
- `favicon.svg`: browser tab icon (a single spike)
- `robots.txt`, `sitemap.xml`: for Google
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Before publishing

In `index.html`:
1. Edit the two bio paragraphs so they sound like you.
2. Uncomment the Email / Scholar / ORCID / LinkedIn lines and add your links.
3. Add the same profile URLs to the `"sameAs"` list in the JSON block near the top.

## Getting the address martinadoku.github.io

GitHub gives every account and organization exactly one address of the form
`NAME.github.io`, where NAME is the account name. To get `martinadoku.github.io`
you need an account or organization called `martinadoku`
(case doesn't matter). Check that https://github.com/martinadoku is free.

Option A (recommended): create a free organization
1. GitHub, then + (top right), then New organization, then the Free plan, named `martinadoku`.
2. In that organization, create a public repository named exactly `martinadoku.github.io`.
3. Upload all these files (including the hidden `.nojekyll`).
4. Settings, then Pages, then Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
5. After a minute or two the site is live at https://martinadoku.github.io

Your personal account stays `MartinaDoku2001` and nothing else changes.

Option B: rename your account to `MartinaDoku`
Settings, then Account, then Change username. Then create the repository
`martinadoku.github.io` in your account. GitHub redirects old repository links,
but not links to your old profile page.

## After it is live

1. Google Search Console (search.google.com/search-console): add the URL-prefix
   property `https://martinadoku.github.io/`, verify it (the HTML-tag method:
   paste the meta tag into the `<head>` of `index.html`), then submit
   `sitemap.xml` and use "Request indexing" on the homepage.
2. Add the URL to your Google Scholar profile (homepage field), ORCID, GitHub
   profile, LinkedIn, your email signature, and ask the lab to link it from the
   members page.
