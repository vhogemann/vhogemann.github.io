# AGENTS.md

Guide for agents working in `vhogemann.github.io` (Victor Högemann's personal blog).

## Repository & Hosting

- **Engine**: Jekyll (`~> 3.9.2`, `github-pages` gem, `kramdown` + `kramdown-parser-gfm`, `jekyll-feed`).
- **Branch & Publishing**: Deployed via GitHub Pages from branch `gh-pages` using the **`docs/`** directory as the site root.
- **Important**: All Jekyll files, posts, pages, and assets MUST live under `docs/`. Do **not** place `_posts/` or `assets/` at the repository root—GitHub Pages will ignore them.

## Project Structure

```text
.
├── AGENTS.md
└── docs/                              # Jekyll site root (GitHub Pages source)
    ├── _config.yml                    # Site metadata, social links, build config
    ├── _includes/
    │   ├── head.html                  # Meta tags, TuiCss + site-theme.css, Atom feed
    │   ├── header.html                # Fixed top nav bar + cyan TUI site banner
    │   └── footer.html                # Social links (GitHub, Twitter/X, LinkedIn, Mastodon) + copyright
    ├── _layouts/
    │   ├── default.html               # Base HTML shell (loads tuicss.min.js)
    │   ├── home.html                  # 2-column responsive grid of post cards
    │   ├── page.html                  # Generic TUI window wrapper for static pages
    │   └── post.html                  # Single post window (date, categories, #tags, body)
    ├── _posts/                        # Blog posts (YYYY-MM-DD-slug.md)
    ├── assets/
    │   ├── css/site-theme.css         # Custom styling on top of TuiCss
    │   ├── vendor/tuicss/             # Vendored TuiCss CSS, JS, and background PNGs
    │   ├── images/posts/<slug>/       # Preferred image directory for new posts
    │   └── ...                        # Legacy post images & subfolders
    ├── index.md                       # Home page (`layout: home`)
    ├── about.md                       # About page (`layout: page`, `/about/`)
    ├── 404.html                       # 404 page (`layout: default`)
    ├── Gemfile / Gemfile.lock         # Ruby / Jekyll dependencies
    ├── Dockerfile                     # Local dev/build image (`jekyll/jekyll:pages`)
    ├── docker-compose.yml             # `jekyll` serve + `jekyll-build` profile
    └── serve.sh                       # Convenience script to build & run local server on :4000
```

## Theme & Styling

- Although `docs/_config.yml` specifies `theme: minima`, the site overrides layouts and includes with a custom retro terminal UI built on **TuiCss** (`docs/assets/vendor/tuicss/tuicss.min.css` & `tuicss.min.js`).
- Custom layout, grid, code blocks, tags, tables, and responsive breakpoints (`<= 980px` single-column grid, `<= 640px` compact nav) live in `docs/assets/css/site-theme.css`.
- `home.html` renders each post's `image` on its card along with a 220-char plain-text excerpt (`post.excerpt`).
- `post.html` displays `page.date`, `page.categories`, and `page.tags` as `#tag` chips. The hero `page.image` block in `post.html` is intentionally commented out—images shown inside posts come from the markdown body.

## Content & Post Conventions

- **Location**: `docs/_posts/YYYY-MM-DD-slug.md`
- **Front matter**:
  ```yaml
  ---
  layout: post
  title: "Post Title"
  date: YYYY-MM-DD HH:MM:SS +0000
  image: /assets/images/posts/YYYY-MM-DD-slug/cover.png
  categories: [Category1, Category2]
  tags: [tag1, tag2]
  excerpt: "Optional short summary used on home cards and meta description."
  ---
  ```
- **Images**:
  - Store new post assets in `docs/assets/images/posts/<YYYY-MM-DD-slug>/` and reference them from markdown/front matter using root-relative paths like `/assets/images/posts/<YYYY-MM-DD-slug>/file.png`.
  - Older posts (2023–2025) store images directly in `docs/assets/` or topic subfolders (`docs/assets/adventures-in-vibe-coding/`, `docs/assets/hosting-gcp-cloud-run/`, `docs/assets/rinha-2024-q1/`, etc.).
- **Languages**: Posts are written in English and Portuguese (some older posts exist in both languages; Portuguese posts typically include the `portuguese` tag).
- **Automated publishing**: Recent posts are published programmatically by `social-worker` directly into `docs/_posts/` and `docs/assets/images/posts/`.

## Local Development & Verification

Run all Docker commands from `docs/`:

```bash
cd docs

# Build image and serve with live reload at http://localhost:4000
./serve.sh

# Or via Docker Compose:
docker compose up

# One-off production build (outputs to docs/_site/, gitignored):
docker compose --profile build run --rm jekyll-build
```

## Known Quirks / Minor Backlog

- `docs/_config.yml` has a typo `show_excertps: true` (unused by custom `home.html`) and an empty `url: ""`.
- `docs/Gemfile` lists `gem "jekyll-feed", "~> 0.6"` twice and enables both `jekyll` and `github-pages`.
- `docs/about.md` has a small typo (`"radom"`).
- `docs/_posts/2024-10-07-hosting-gcp-cloud-run.md` (English version) still has `portuguese` in `tags`.
- `docs/assets/.DS_Store` is currently tracked in git.
