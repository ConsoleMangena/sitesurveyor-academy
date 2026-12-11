# SiteSurveyor Academy project-description site

A self-contained, static one-page site that presents SiteSurveyor Academy — the
free, hands-on training arm of the product — as a sibling of the
[sitesurveyor-portfolio](https://github.com/ConsoleMangena/sitesurveyor-portfolio)
and
[sitesurveyor-marketplace](https://github.com/ConsoleMangena/sitesurveyor-marketplace)
description sites.

Like its siblings, it is intentionally independent of the workspace codebase:

- **No build step, no dependencies.** Plain HTML, CSS and a few lines of vanilla JS.
- **Own assets.** `assets/` carries its own copies of the logo and favicon, so
  nothing in `apps/` is referenced at runtime.
- **It describes; the app does.** The living curriculum — the page-by-page reader,
  quizzes, reading points, progress and verifiable certificates — runs in the
  SiteSurveyor app at `/academy`, where an account keeps your place. This site is
  the signpost, not the classroom.

## View it locally

Any static file server works. For example:

```bash
npx serve sitesurveyor-academy
# or
python -m http.server -d sitesurveyor-academy 8000
```

Then open the served URL (e.g. http://localhost:8000).

## Deploy

Upload the folder as-is to any static host (Render static site, Netlify, GitHub
Pages, Cloudflare Pages, Nginx). `index.html` is the entry point; no
configuration is required beyond serving the folder at the root of a
(sub)domain.

## Structure

```text
sitesurveyor-academy/
  index.html     The one-page site
  styles.css     The shared DLS family tokens, plus the numbered track cards
  script.js      Mobile navigation toggle
  assets/
    logo.svg     Brand mark (copied from apps/web/public/logo.svg)
    favicon.svg  Favicon (copied from apps/web/public/favicon.svg)
  README.md      This file
```

## Content sources

All copy is drawn from the Academy's own surfaces in the framework repository —
`apps/web/src/pages/public/PublicAcademyPage.tsx` (the tagline), the three
tracks and their blurbs from `lib/academy/curriculum.ts`, the 100% quiz pass
bar (`QUIZ_PASS_PERCENT`), page-by-page reading points, the visitor/account split
and the certificate rules from `AcademyExperience.tsx`. If the product changes,
update this site to match.
