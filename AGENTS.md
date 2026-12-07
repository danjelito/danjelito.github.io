# AGENTS.md

Static Jekyll site (Academic Pages theme), hosted on GitHub Pages. Content-only — no tests, no lint; deploy is a push to `master` (the default branch is `master`, not `main`). A build check runs on GitHub, see Commands.

Repo overview and local setup live in `README.md`; this file only covers what's easy to get wrong.

## Commands

- Dev server: `bundle exec jekyll serve` (http://localhost:4000) or `docker compose up`
- `bundle install` first — `connection_pool` is pinned to `2.5.0` in `Gemfile` (Ruby 3.3+ workaround); don't bump it
- JS edits: `npm run build:js` minifies `assets/js/_main.js` into `assets/js/main.min.js`
- Build check: `.github/workflows/build.yml` runs on every push to `master` and every pull request, using the same container GitHub Pages uses. A red run there means the live site will not rebuild.

## Gotchas

- `_config.yml` changes require restarting `jekyll serve` — the file is not hot-reloaded.
- JS: `main.min.js` is committed and is what's actually served. `assets/js/_main.js` is excluded from the build (`_config.yml` `exclude:`). Always edit `_main.js` then run `npm run build:js` and commit the regenerated `main.min.js`.
- `_site/` and `Gemfile.lock` are gitignored — never commit them. GitHub Pages builds `_site/` on push.
- `future: false` is set, so a post or portfolio item dated in the future is **not** published and its URL 404s until that date. `TODO.md` relies on this to hold back the M2–M10 posts. If you add an item and cannot find it on the site, check its date before anything else.
- `sitemap.xml` is overridden in the repo root to apply the same future-date rule; `jekyll-sitemap`'s own template lists future documents, which produced 404s in the sitemap.
- GitHub Pages builds with **Jekyll 3.10 / Liquid 4.0.4**; a local `jekyll build` on a newer gem can pass while the Pages build fails. The trap here: `where_exp` takes a single comparison, so `x == nil or y <= z` raises a Liquid syntax error. Put the extra test in an ordinary `if`. `.github/workflows/build.yml` builds with the same container GitHub Pages uses on every push, so a broken template fails there instead of on the live site.
- GitHub Pages safe mode restricts plugins — keep `_config.yml` `whitelist:` in sync with `plugins:`.

## Content conventions

- Blog posts (`_posts/YYYY-MM-DD-slug.md`) need an explicit `permalink: /posts/YYYY/slug/` in frontmatter; without it the global `/:categories/:title/` default applies. `date` + `tags` required.
- Book reviews (`_book_reviews/`) need only `title`, `date`, `tags` — permalink is auto-derived as `/book-reviews/:name/` from the filename, so the whole filename including the date prefix becomes the URL (`2026-04-17-hyperion.md` → `/book-reviews/2026-04-17-hyperion/`). The URL carries whatever the filename says, so an extra word in the filename lands in the URL; keep filenames to `YYYY-MM-DD-slug.md`.
- Portfolio items (`_portfolio/YYYY-MM-DD-slug.md`) require `collection: portfolio` in frontmatter; `title` + `excerpt` (excerpt can embed an `<img>`).
- Portfolio is rendered reverse-chronologically via `site.portfolio reversed` in `_pages/portfolio.html`.
- Navigation is hand-edited in `_data/navigation.yml`.
- Homepage is `_pages/about.md` (permalink `/`). The live resume is `_pages/resume.md` (plain Markdown).

## Style

- Commit messages are short and conventional-style ("Add article on Jakarta's traffic…").
- Content is mixed English/Indonesian.
