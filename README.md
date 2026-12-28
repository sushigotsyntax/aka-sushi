# aka-sushi 🍣

**Manvi Singh — aka Sushi**
Technical Systems Analyst · Banking, Payments & FinTech

Analyst Test Engineer at Tieto Fintech, Pune · 3+ years in core banking · ISTQB CTFL.
Requirements in. Systems that make sense out.

## What’s inside

A multi-page portfolio in a single self-contained `index.html`:

- **Home** — person-first intro, current-focus card, and doors to each section
- **Work** — case studies: Lilium Bank (flagship project), QAlytics, MXscope, BankApiScope, Flagged! (AML alert-triage game), Nine Lives Bookshelf, Pocket Server, The Lab
- **Case studies** — problem, requirements, diagrams, architecture decisions, testing
- **About + Systems** — real timeline, knowledge map (ISO 20022, SEPA, PSD2/Open Banking, REST APIs, Oracle PL/SQL, COBOL, testing), reading shelf
- **Playground** — film dump, reading, the kitty planner, and Lily
- **Contact** — email, LinkedIn, GitHub, Medium, and a downloadable résumé (embedded in the page)

Signature details: Lily the cat drags every page transition in, Mini Manvi changes pose and outfit per page, headline reveals, handwritten write-ins, and mono type-ins — all static under `prefers-reduced-motion`.

> Lilium Bank is a portfolio project, not the name of this site. Every example uses synthetic data. Lily supervises quality. 🐾

## Run locally

Open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

No build step. Fonts load from Google Fonts; everything else (images, character art, résumé PDF) is embedded in the file.

## Structure

```
aka-sushi/
├── index.html      # markup and embedded assets
├── css/styles.css  # stylesheet
├── js/main.js      # routing, case studies, knowledge map
├── og-image.png    # social preview image
├── robots.txt
├── sitemap.xml
├── README.md
└── .gitignore
```

## Contact

- Email: [merrysushi.codes@gmail.com](mailto:merrysushi.codes@gmail.com)
- LinkedIn: [linkedin.com/in/manvillous](https://www.linkedin.com/in/manvillous)
- GitHub: [@sushigotsyntax](https://github.com/sushigotsyntax)
- Writing: [Notes from Sushi on Medium](https://notesfromsushi.medium.com/the-first-note-f156dd707bf2)

## Architecture & decisions

- **No framework, no build step.** Semantic HTML + one stylesheet + vanilla JS.
  The site must stay hostable anywhere (GitHub Pages, any static host) by
  copying the folder — deliberate simplicity over tooling.
- **Design tokens** (cream paper, deep navy, lavender, lily pink) are CSS
  custom properties in `css/styles.css`; type voices are display / body /
  handwritten (Caveat, embedded) / mono for paths and logs.
- **Hash routing** (`#/work`, `#/case/lilium-bank`, …) keeps it a true
  multi-page feel on static hosting with no server rewrites.
- **Assets are embedded as data URIs** (character art, photo, résumé PDF)
  so the confirmed version ships exactly as reviewed, with no broken
  relative links. Trade-off: larger HTML, accepted for a portfolio of
  this size; extract to `assets/` if it grows.
- **Accessibility:** semantic landmarks, focus-visible outlines, tap
  targets, and every animation (Lily-drag transitions, headline reveals,
  handwritten write-ins, mono type-ins) is disabled under
  `prefers-reduced-motion`. Interactive elements are never hidden
  pending animation.
- **Content rules:** Manvi is the professional name, Sushi the signature;
  Lilium Bank is a project, never the site brand; synthetic data only;
  no invented metrics.

## Licence

Copyright (c) 2026 Manvi Singh. All rights reserved — public for viewing
and evaluation; the design, content and artwork are not licensed for reuse.
See [LICENSE](LICENSE).
