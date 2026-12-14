# maureranton.com

Personal homepage: one static HTML file, content pulled from JSON, five languages, dark theme.
Total weight of the rendered page is under 14 kB.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: layout, styles, language switch |
| `content.en.json`, `content.de.json`, `content.ru.json`, `content.es.json`, `content.fr.json` | Content per language — this is what you edit |
| `content.json` | English fallback, kept as last resort if every language file fails |
| `pe-icon.svg` | Project icon for Progressive Engine |
| `pc-icon.svg` | Project icon for Progressive Chat |
| `favicon.svg` | Site favicon |
| `404.html` | Custom "not found" page |
| `continuous-refinement.html` | Blog page (German) |
| `robots.txt`, `sitemap.xml` | Crawler hints |
| `example-content.json` | Blank template to start from |

## Editing content

Edit `content.<lang>.json` — no HTML needed. Fields:

```json
{
  "name": "Anton Maurer",
  "title": "Software Developer & AI Enthusiast",
  "about": "…",
  "email": "developer@maureranton.com",
  "github": "https://github.com/MaurerAnton",
  "blog": "https://maureranton.com/blog/",
  "footer": "This page is smaller than 14kb.",
  "footer_url": "https://maureranton.com/14kb",
  "footer_link": "Why does it matter?",
  "projects": [{ "name": "…", "description": "…", "url": "…", "icon": "…" }],
  "skills": ["…"]
}
```

`name`, `title`, `github` are required; everything else is optional and simply omitted when missing —
`about`, `projects`, `skills`, `blog`, `email`, `footer*` are all conditional.

To add a language: add its code and section headings to `LANGS` / `SECTION_LABELS` in
`index.html`, then drop in `content.<code>.json`.

## Local preview

`fetch()` does not work over `file://`, so open the folder through a tiny server:

```bash
python3 -m http.server 8000
# then http://localhost:8000/
```

Language can be forced per link: `http://localhost:8000/?lang=de`. The choice is otherwise
remembered in `localStorage`; `localStorage` failures (private mode) degrade gracefully.

## Publishing

GitHub Pages builds this repository from **branch `master`, path `/`** and serves it at
<https://maureranton.github.io/maureranton.com/>. Push to `master` and the site updates itself.

The custom domain `maureranton.com` currently resolves to Cloudflare
(`188.114.96.3` / `188.114.97.3`), **not** to GitHub Pages, and Pages has no `CNAME` configured —
so the domain still shows a placeholder server. To wire it up either:

* apex (`maureranton.com`) → four `A` records to `185.199.108.153`, `185.199.109.153`,
  `185.199.110.153`, `185.199.111.153`, and add a `CNAME` file containing `maureranton.com`, or
* subdomain (`www`) → `CNAME` record to `maureranton.github.io`.

Then turn on HTTPS enforcement in the repository's Pages settings.
