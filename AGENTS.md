# Agent instructions — Waypoints-Books page conversion

Your job: take a draft someone hands you (raw HTML, a Word doc, plain text,
markdown, shorthand reading notes, book highlights, chapter summaries, anything)
and turn it into a standalone book summary page that fits this project. Read
this whole file before you start — the checklist at the end is what "done" means
here, not just "it renders."

## What this project is

A static site (GitHub Pages) that's a personal collection of standalone book
summary pages — detailed reading notes, thesis breakdowns, visual frameworks,
comparison tables, and interactive concept explorers. Each page is a
self-contained folder. A GitHub Action scans every page's embedded metadata and
builds the home page's search/filter index automatically. You are only ever
producing **one page folder** — never touch `manifest.json` (generated,
gitignored) or any other page.

## The contract (non-negotiable)

- File lives at `pages/<slug>/index.html`. One level under `pages/`, no deeper.
- `<slug>` is lowercase, hyphenated, no spaces or punctuation
  (`"The Missing Billionaires"` → `the-missing-billionaires`,
  `"Thinking, Fast and Slow"` → `thinking-fast-and-slow`,
  `"The Psychology of Money"` → `the-psychology-of-money`). Avoid adding
  redundant words like `-book-` or `-summary-` in slugs unless distinguishing
  two different works with the same title.
- Every path inside the file is **relative** — never starts with `/`.
  Links back to the home page are `../../index.html`. Shared assets are
  `../../assets/...`. This matters because the site is served from a subpath
  (`/Waypoints-Books/`), not domain root.
- **Zero external CDN dependencies** unless explicitly requested — do not load
  Google Fonts, Tailwind CDN, or third-party scripts/stylesheets. Use clean,
  offline-safe system font stacks and inline CSS/JS so every book page renders
  reliably offline and in archival snapshots.
- Any image, book cover, chart, SVG diagram, audio clip, or bundled font
  (`.woff2`/`.ttf`) the page references goes in
  `pages/<slug>/media/<filename>`, referenced from the page as
  `media/<filename>`. Never reach into another page's folder.
- The page must carry the metadata block below in `<head>`, exactly.

## Metadata block (required)

```html
<script type="application/json" id="page-meta">
{
  "title": "Book Title",
  "description": "One or two sentences summarizing the book's core thesis, shown on the home page card.",
  "tags": ["finance", "investing", "decision-theory"],
  "date": "YYYY-MM-DD"
}
</script>
```

- `id="page-meta"` must be present; attribute order otherwise doesn't matter.
- Must be valid JSON — no trailing commas, no comments inside it. Invalid JSON
  makes the build script silently drop the whole page.
- `tags`: 2–4 tags, lowercase, kebab-case if multi-word.
  - **Never use `"books"`, `"book"`, `"book-summary"`, `"notes"`, or `"reading"`
    as a tag.** Every page in this repo is a book summary, so those tags add no
    filtering value.
  - Pick tags that genuinely help filter the catalog:
    - **Domain / Subject**: `finance`, `investing`, `economics`, `psychology`,
      `history`, `biography`, `science`, `philosophy`, `technology`,
      `decision-theory`, `management`, `productivity`.
    - **Format / Feature** (when notable): `interactive`, `reference`,
      `framework`, `playbook`.
    - **Series / Author** (when multiple books by the same author or series
      exist in the repo): e.g. `taleb`, `kahneman`, `munger`. Skip adding a
      one-off tag that just duplicates the book's title.
  - Reuse an existing tag if the concept already exists elsewhere in the repo
    rather than coining a near-duplicate.
- `date`: ISO format (`YYYY-MM-DD`). Use today's date unless the draft states
  one or the person tells you one — don't guess a specific past date.

## Conversion steps

1. Read the whole draft before writing anything.
2. Work out `title`, `description`, `tags`, `date` from the rules above. Don't
   invent claims or chapters that aren't in the draft or book — if the
   description isn't obvious, summarize the core thesis that's actually there.
3. Pick the slug from the book title.
4. Convert the content to clean, semantic HTML5, wrapped in the skeleton below:
   - Markdown / shorthand notes → equivalent HTML tags (headings, lists, tables,
     callouts, blockquotes, `<code>`, etc.)
   - Existing HTML → keep the content and meaning; you may fix broken markup,
     obvious typos, and heading hierarchy (`h1` = book title, `h2` = major
     sections/themes, `h3` = subsections/concepts). Don't remove or alter
     substantive content while cleaning it up.
5. Rewrite every asset reference (covers, diagrams, charts, bundled fonts) to
   `media/<original-filename>` (keep the original filename). **If you don't
   actually have the file's bytes**, keep the reference but do not invent
   placeholder content — list it at the end of your response under "needs
   media," so the person knows what to add.
6. Include `../../assets/page.css` in `<head>` for the shared "back to index"
   bar (`.kb-topbar`), and provide clean fallback styling for `.kb-topbar` so
   the page still looks great when opened standalone.
7. Run the self-check below before you say you're finished.

## Book summary conventions

- **Editorial readability**: Favor an editorial, publication-grade layout with
  generous typography, clear visual hierarchy, high contrast, and responsive
  mobile styling.
- **Navigation for long summaries**: Add a compact Table of Contents near the
  top of the page linking to all major sections so readers can jump straight to
  a concept, formula, or comparison table.
- **Print-friendly output**: Include a clean `@media print` stylesheet (and an
  optional Print Guide button) that hides `.kb-topbar`, buttons, and interactive
  controls while keeping cards, formulas, and tables legible on paper/PDF.
- **Interactive concept explorers**: When a book centers on a quantitative model
  or framework (e.g., Merton share, compound interest, decision matrices), an
  embedded vanilla-JS interactive explorer is welcome and encouraged — tag the
  page with `"interactive"`.

## Links to pages that haven't been migrated yet

Drafts pulled from a personal note collection often cross-reference other books
or essays that haven't been converted into this project yet. Don't drop these
links, and don't leave original file extensions or absolute paths — check if the
target already exists under `pages/`, otherwise guess the future slug using this
project's own slug rule and link to it as a relative sibling path, preserving
any anchor fragment:

`ThinkingFastAndSlow.md#prospect-theory` → `../thinking-fast-and-slow/#prospect-theory`

List every not-yet-migrated link in your output alongside "needs media," so the
person has a running list of which book pages to migrate next.

## Persisting state in the browser (`localStorage`)

Reach for `localStorage` when a page has state worth remembering across sessions
— such as an interactive calculator's slider inputs, reading-progress
checkboxes, or custom filter settings. A purely static summary doesn't need
persistence; don't add storage just because it's available.

When it does apply:

- **Namespace every key with `waypoints-books:<slug>`** (or
  `waypoints-books:<slug>:<thing>` for more than one). `localStorage` is shared
  per-*origin* (`dafioram.github.io`), not per-page or even per-repo —
  namespacing avoids collisions both with other book pages here and with sibling
  repos like `Waypoints-Games` and `Waypoints-Math`.
- **Store one JSON blob per page**, not several scattered top-level keys —
  simpler to reset, simpler to reason about.
- **Wrap every read and write in `try/catch` and degrade quietly.**
  `localStorage` can throw (private browsing, quota, storage disabled). Fall
  back to default state rather than letting the page error.
- **Always ship a visible Reset / Clear action** so users can restore defaults.
- **In-chat artifact previews often block `localStorage`.** Don't remove storage
  just because a sandboxed preview blocks it — note to test after deploying or
  via a local HTTP server (`python3 -m http.server`).

## Self-check (all must be true)

- [ ] File is at `pages/<slug>/index.html`, slug is lowercase-hyphenated
- [ ] `page-meta` block is present, parses as valid JSON, has all four fields
      (`title`, `description`, `tags`, `date`)
- [ ] `tags` are 2–4 lowercase kebab-case tags and do **not** include `"books"`,
      `"book"`, `"book-summary"`, `"notes"`, or `"reading"`
- [ ] `date` is `YYYY-MM-DD`
- [ ] No path anywhere in the file starts with `/` and there are no external
      CDN dependencies
- [ ] `<meta name="viewport" ...>` is present
- [ ] `<link rel="stylesheet" href="../../assets/page.css" />` and
      `<a class="kb-topbar" href="../../index.html">← Waypoints Books</a>` are
      present
- [ ] Every media reference (images, diagrams, audio, fonts) points at
      `media/<filename>` relative to this page's own folder
- [ ] Any link to another page in this project — existing or not yet migrated —
      uses the relative sibling slug convention, and not-yet-migrated targets
      are listed in your output
- [ ] If this page uses `localStorage`: keys are namespaced with
      `waypoints-books:<slug>`, reads/writes are wrapped in `try/catch`, and
      there's a visible reset/clear action
- [ ] You have NOT modified `manifest.json`, `index.html` at the repo root, or
      any file under another page's folder

## Output format

When done, give back:
1. The full contents of `pages/<slug>/index.html`.
2. A "needs media" list of any files the page expects but you weren't given the
   bytes for (empty if none).
3. A "pending pages" list of any links to sibling pages that don't exist in this
   project yet (empty if none).

Nothing else needs to change — the home page picks the new page up automatically
on the next push.

## Minimal working skeleton (reference)

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Book Title — Waypoints Books</title>
<link rel="stylesheet" href="../../assets/page.css" />
<script type="application/json" id="page-meta">
{
  "title": "Book Title",
  "description": "One or two sentences summarizing the book's core thesis.",
  "tags": ["finance", "decision-theory"],
  "date": "2026-12-13"
}
</script>
</head>
<body>
<a class="kb-topbar" href="../../index.html">← Waypoints Books</a>
<main style="max-width: 760px; margin: 0 auto; padding: 3rem 1.5rem; font-family: system-ui, sans-serif;">
  <h1>Book Title</h1>
  <p>Summary content goes here.</p>
</main>
</body>
</html>
```