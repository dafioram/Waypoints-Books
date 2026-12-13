# Waypoints Books

A GitHub Pages site that's a personal, growing collection of standalone book
summary pages — detailed reading notes, thesis breakdowns, visual frameworks,
comparison tables, and interactive concept explorers. The home page
(`index.html`) lists every book automatically. No registry file to
hand-maintain, no build tooling beyond one small script.

## Adding a new book

1. Copy `pages/_template/` to `pages/<book-slug>/` (lowercase, hyphenated).
2. Edit `pages/<book-slug>/index.html`: fill in the `<title>`, the summary
   content, and — the only required part — the `page-meta` script block near
   the top of `<head>`:

   ```html
   <script type="application/json" id="page-meta">
   {
     "title": "The Missing Billionaires",
     "description": "One or two sentences summarizing the book's core thesis.",
     "tags": ["finance", "investing", "decision-theory"],
     "date": "2026-12-13"
   }
   </script>
   ```

3. Commit and push to `main`. That's it — the book shows up on the home page
   automatically once the deploy finishes (usually well under a minute; check
   the **Actions** tab on GitHub for progress).

If you're converting raw reading notes or highlights with an AI assistant,
point it at `AGENTS.md` for the full formatting contract, tagging rules, and
self-check. Put any book covers, charts, or extra assets inside
`pages/<book-slug>/media/` so pages never collide with each other.

## How the auto-listing works

Every book page embeds its own metadata in a `page-meta` JSON block. On every
push to `main`, a GitHub Action runs `scripts/build-manifest.mjs`, which:

1. Walks every folder under `pages/` (skipping ones starting with `_`,
   like `pages/_template/`).
2. Reads each `index.html`, pulls out the `page-meta` block.
3. Writes the collected list to `manifest.json` at the repo root.

The home page (`index.html` + `assets/site.js`) fetches `manifest.json`
at load time and renders it as the searchable card grid, with tag chips
built from whatever tags show up across all your books. There's nothing
to configure when you add a tag — it just appears as a filter once a
page uses it.

`manifest.json` is gitignored and regenerated fresh on every deploy — it's
not something you maintain by hand or commit.

## Local preview

`fetch()` can't read local files over the `file://` protocol, so generate
the manifest locally and serve the repo over HTTP:

```bash
./gen-manifest.sh
# or: node scripts/build-manifest.mjs

python3 run.py
# or: python3 -m http.server 8000
# then open http://localhost:8000
```

No `npm install` needed; the manifest script only uses Node's built-in
`fs`/`path` modules.

## One-time repo setup

1. Push this repo to GitHub.
2. In **Settings → Pages**, set **Build and deployment → Source** to
   **GitHub Actions** (not "Deploy from a branch").
3. Push to `main`. The included workflow
   (`.github/workflows/deploy.yml`) builds `manifest.json` and deploys.

## Structure

```
index.html                  home page: hero, search, tag filters, card grid
AGENTS.md                   page conversion contract for AI assistants
run.py                      local HTTP preview server (port 8000)
gen-manifest.sh             shortcut to regenerate manifest.json locally
assets/
  style.css                 home page styling
  site.js                   fetches manifest.json, renders + filters cards
  page.css                  shared "back to index" bar for book pages
pages/
  _template/index.html      starter template for new book pages
  missing-billionaires/     The Missing Billionaires summary + Merton explorer
scripts/
  build-manifest.mjs        generates manifest.json from pages/*/index.html
.github/workflows/
  deploy.yml                regenerates manifest.json + deploys on push
```

## Design notes

- **Folder-per-book**, not one flat HTML file per book, so a page with
  diagrams, charts, or media assets never collides with another page.
- **Metadata lives inside the page**, not in a separate registry you have to
  remember to update — one file in, one file touched.
- **No JS framework, no bundler.** Book pages are self-contained HTML/CSS/JS
  designed to render cleanly offline and print cleanly to PDF. The only build
  step is the manifest script, which has zero dependencies.