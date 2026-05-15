# Claude Training — IM Global Partners

> Internal training site for the 4-week Claude rollout across six teams.
> Source content: Markdown in `program/`. Rendered site: HTML in `site/` (generated).

---

## Quick start

```bash
# One-time setup
uv venv .venv
source .venv/bin/activate
uv pip install -r requirements.txt

# Serve locally (live reload at http://127.0.0.1:8000)
mkdocs serve

# Build the static site to ./site/
mkdocs build --clean
```

If you don't have `uv` installed, swap the first three lines for `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`.

---

## Repo layout

```
traning/
├── README.md                 ← this file
├── requirements.txt          ← pinned mkdocs-material version
├── mkdocs.yml                ← site config + navigation
├── instructions/             ← the master prompt that drove the program design
├── program/                  ← source content (33 Markdown files, ~7,500 lines)
│   ├── index.md              ← Home page
│   ├── 01-audience-and-competency-map.md
│   ├── 02-evaluation-plan.md
│   ├── 03-facilitator-playbook.md
│   ├── references.md
│   ├── foundation/           ← F1–F5 manuals
│   ├── products/             ← P1–P4 manuals + P5 feature deep-dives
│   ├── playbooks/            ← 6 role playbooks
│   ├── decks/                ← 4 Marp-compatible deck outlines
│   └── reinforcement/        ← spacing schedule + nudge bank + office hours + manager briefs
└── site/                     ← generated; do not edit; gitignore if you add git
```

---

## Editing content

All learner-facing content lives in `program/`. Edit the `.md` files directly. When you save, `mkdocs serve` live-reloads the browser. When you're ready to publish, run `mkdocs build` and deploy `site/`.

- Internal cross-references use Markdown link syntax: `[F2](foundation/F2-prompting-essentials.md)`. MkDocs auto-resolves the path.
- Adding a new page: create the `.md` file in `program/`, then add it to the `nav:` section of `mkdocs.yml`.
- `[awaiting IM Global Partners ...]` placeholders are intentional — find them across the program with `grep -r '\[awaiting' program/`.

---

## Deploying — double-click access from a NAS share

`mkdocs build` produces a self-contained static site in `site/`. The build is configured (`use_directory_urls: false` in `mkdocs.yml`) so every page is a real `.html` file with `.html`-extension links — meaning **a user can double-click `index.html` from a NAS share and the whole site works without any web server**.

```bash
# Build
source .venv/bin/activate
mkdocs build --clean

# Copy to the NAS share (adapt path to your mount)
rsync -av --delete site/ /Volumes/<nas-share>/claude-training/
```

Users then open the NAS share in Finder / Explorer and double-click `index.html`. Browser opens via `file://` and the navigation works fully.

### What works on file:// vs HTTP

| Feature | `file://` (double-click) | HTTP (web server) |
|---|---|---|
| Page navigation | ✅ | ✅ |
| Cross-references between manuals | ✅ | ✅ |
| Light / dark mode toggle | ✅ | ✅ |
| Code-block copy button | ✅ | ✅ |
| Sidebar nav + breadcrumbs | ✅ | ✅ |
| Browser Ctrl+F search | ✅ | ✅ |
| **Full-text site search bar** | ❌ Chrome blocks the search-index fetch | ✅ |

If full-text search across all 33 pages matters more than zero-setup access, run the site behind a tiny static server instead — see "Option B" below.

### Option B (alternative) — Tiny static HTTP server

If you want full-text search to work, serve via any tiny HTTP server. Two zero-install options:

```bash
# From the site/ directory, using built-in Python
cd site && python3 -m http.server 8080
# Then open http://localhost:8080

# Or, while editing, with auto-reload:
mkdocs serve
# Then open http://127.0.0.1:8000
```

For multi-user internal access without per-user setup, point a firm web server (IIS / Nginx / Apache) at `site/` — same artifact, no rebuild needed.

---

## Brand and styling

The site is themed for IM Global Partners — modern professional aesthetic, light only, navy + white restrained palette, generous whitespace. Comparable in tone to Stripe / Linear / Vercel documentation, with IMGP navy as the brand colour.

All brand tokens flow from a single CSS file: `program/assets/stylesheets/imgp-brand.css`.

To retune the brand, edit only the variables at the top:

```css
:root {
  /* IMGP navy — placeholder, replace with exact hex from the logo */
  --imgp-navy: #0b2545;
  --imgp-navy-700: #14305c;
  --imgp-navy-500: #1d4e89;   /* mid-blue, used for links */
  --imgp-navy-100: #e7eef7;   /* very pale blue, for subtle highlights */

  /* Neutral scale */
  --imgp-ink: #0f1419;        /* near-black for body text */
  --imgp-ink-700: #2d3748;    /* secondary text */
  --imgp-ink-500: #5a6878;    /* muted text */
  /* ... */
}
```

Then rebuild (`mkdocs build --clean`). Everything — header, nav, links, table headers, code blocks, blockquotes, footer, print styles — picks up the change automatically.

The site is light-only by design (no dark-mode toggle) to stay aligned with IMGP's brand identity.

> **Note on the placeholder hex.** `#0b2545` is a medium-deep institutional navy chosen by approximation. Replace it with the exact value from the IMGP logo (e.g., from the brand book, `logo-blue.png` palette inspection, or a designer) for a faithful match.

---

## Converting decks to PPTX

The 4 deck Markdown files in `program/decks/` are Marp-compatible. To produce PPTX:

```bash
# Install Marp CLI (one-time)
npm install -g @marp-team/marp-cli

# Convert one deck
marp program/decks/kickoff-all-hands.md --pptx -o kickoff-all-hands.pptx

# Convert all four decks
for f in program/decks/*.md; do
  marp "$f" --pptx -o "decks-output/$(basename "${f%.md}.pptx")"
done
```

Speaker notes (the HTML comments inside each slide) carry across to PowerPoint's notes pane. Facilitators can then customize in the firm's PPT template.

---

## Theme and branding

The site uses Material for MkDocs with a `blue grey` primary / `indigo` accent palette by default. To brand for IM Global Partners, edit `mkdocs.yml` → `theme.palette` and (optionally) add `extra_css` for custom typography or colors.

Material supports a wide palette of named colors out of the box. For exact brand colors, override with a small CSS file referenced via `extra_css`.

---

## Health check

If you suspect something is wrong with the site, run:

```bash
source .venv/bin/activate
mkdocs build --clean --strict
```

`--strict` turns warnings into errors. Useful before any release.

---

## Versioning

This is **v0.1** of the program. Open items embedded across the assets are tracked at the end of each file. Search for them with:

```bash
grep -rn '\[awaiting' program/ | wc -l   # count open items
grep -rn '\[VERIFY' program/             # external references to verify
```

When the firm's AI policy lands and slots in, increment the version (`mkdocs.yml` → `site_description`) and re-publish.

---

## Owner

Boris Marchand · IM Global Partners rollout · 2026
# training
