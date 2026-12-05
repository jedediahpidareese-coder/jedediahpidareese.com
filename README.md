# jedediahpidareese.com

Personal academic website. Plain HTML/CSS, no build step. Hosted on GitHub Pages
with a custom Namecheap domain.

## Files

- `index.html` — home
- `research.html`, `teaching.html`, `evaluations.html`, `cv.html`, `contact.html` — inner pages
- `the-pivotal-voter.html`, `what-one-vote-is-worth.html` — two vote essays still in
  development. They are listed in `.gitignore` and are not published (taken off the
  site 2026-12-04). Each contains its own styles and data and does not use `style.css`.
- `404.html` — served when a URL doesn't exist
- `assets/css/style.css` — styling for every page except the two essays. Colors,
  fonts, and spacing are CSS custom properties at the top of the file.
- `assets/img/portrait.jpg` — the headshot on the home page
- `assets/cv.pdf`, `assets/teaching-philosophy.pdf`, `assets/teaching-evaluations.pdf`,
  `assets/domain-abolition-1871.pdf`, `assets/post-3-11-japan.pdf` — hosted PDFs.
  Replace a file in place and raise the `?v=` number on every link to it.
- `Syllabi/` — syllabus PDFs linked from the teaching page
- `CNAME` — tells GitHub Pages which domain serves this site
- `.nojekyll` — tells GitHub Pages not to run Jekyll on the site

## Design notes

- **Hanko (印)**: the vermilion seal next to the name reads 慈恵努, ateji for
  ジェド (Jed): compassion, blessing, endeavor. The red field is
  `assets/img/hanko.svg`; the three characters are in the header of each `.html` file.
- **Great Wave watermark**: `assets/img/hero.jpg` (Hokusai's Great Wave) sits behind
  every page that uses `style.css`, at 5 percent opacity. The opacity is set in
  `body::before` near the top of `style.css`.
- **Footer wave**: the seigaiha (青海波, "blue sea waves") pattern at the foot of
  every page.

## Editing the site

Easiest way (no command line): edit files directly in the GitHub web UI.

1. Open the repo on GitHub.
2. Click the file you want to change.
3. Click the pencil icon (top-right of the file view).
4. Edit, scroll down, write a short commit message, click **Commit changes**.
5. Wait ~1 minute. GitHub Pages rebuilds and serves the new version.

### Common edits

- **Add a new publication:** open `research.html`, find an existing
  `<article class="entry">…</article>` block, copy it, paste below, and edit
  the title / journal / abstract / link.
- **Update the CV summary:** edit `cv.html`. Each line is a `<div class="cv-row">`
  with a date on the left and a description on the right — copy a row and
  modify it to add new entries.
- **Change a course or evaluation:** edit `teaching.html`.
- **Change colors or fonts:** open `assets/css/style.css`. The first ~25 lines
  define `--ink`, `--paper`, `--indigo`, fonts, and spacing as variables. Change
  those and the whole site updates.

## Local preview

Open any `.html` file directly in a browser — most things will work. Some
features (e.g. paths starting with `/`) only resolve correctly when the site is
served over HTTP, so for full fidelity:

```
# in this folder, with Python installed:
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment notes

The site lives on GitHub Pages. The `CNAME` file binds it to
`jedediahpidareese.com`. Your Namecheap DNS records point the apex
(`jedediahpidareese.com`) and `www` subdomain at GitHub's Pages servers.

If the domain ever stops resolving:
- Check Namecheap DNS hasn't changed.
- Check the GitHub Pages settings (Settings → Pages on the repo) still shows
  the custom domain configured and HTTPS enforced.
