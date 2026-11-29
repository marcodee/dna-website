# dorey.com.au

Source for the Dorey & Associates site. GitHub Pages builds it with Jekyll from the `main` branch; there is nothing to install or run.

## Adding a case study

Create a markdown file in `_work/`, for example `_work/cms-replacement.md`:

```markdown
---
title: "Short, plain title"
summary: "One sentence on what changed. Shown on the home page and at the top of the article."
organisation: City of Melbourne
role: Acting Head of Digital
years: 2021–2023
services: [Digital strategy, CMS]
order: 2
published: false
---

The story, in ordinary paragraphs.
```

`order` sets the position on the home page (lowest first). `published: false` keeps it off the live site while you draft; delete that line to publish.

## Adding a note

Same pattern in `_notes/`, with a `date`:

```markdown
---
title: "Why keyword rules failed on 1,365 workshop insights"
date: 2026-12-01
summary: "One sentence."
published: false
---
```

The Notes section on the home page appears automatically once at least one note is published.

## Working in draft

Do larger changes on a branch (for example `rebuild`) and merge to `main` when ready. Only `main` is published.

## Files

- `index.html` – the home page
- `_layouts/` – page templates
- `assets/site.css` – all styles
- `images/` – headshot, logo, favicon, social preview
- Contact form posts to Formspree (form ID in `index.html`)
