# Agent Development Guide (AGENTS.md)

This repository contains a Jekyll-based academic personal homepage. This document provides essential information for AI agents and developers working on this codebase.

## 🛠 Tech Stack

- **Static Site Generator:** [Jekyll](https://jekyllrb.com/)
- **Theme Engine:** Liquid
- **Styling:** SCSS (Sass)
- **Scripting:** Python 3 (Google Scholar Crawler)
- **Deployment:** GitHub Pages & GitHub Actions

---

## 🚀 Commands

### Site Development
- **Install dependencies:** `bundle install`
- **Run local server:** `bundle exec jekyll liveserve` or `bash run_server.sh`
- **Build site:** `bundle exec jekyll build`
- **Clean build:** `bundle exec jekyll clean`

### Google Scholar Crawler
- **Location:** `./google_scholar_crawler/`
- **Install dependencies:** `pip install -r google_scholar_crawler/requirements.txt`
- **Run crawler locally:**
  ```bash
  cd google_scholar_crawler
  export GOOGLE_SCHOLAR_ID=your_id_here
  python3 main.py
  ```

---

## 📁 Project Structure

- `_config.yml`: Global site configuration.
- `_pages/`: Markdown content files (e.g., `about.md`).
- `_includes/`: Reusable HTML components.
- `_layouts/`: Page templates (e.g., `default.html`).
- `_sass/`: SCSS partials for styling.
- `assets/`: Static assets (CSS, JS, Fonts, Images).
- `google_scholar_crawler/`: Python script to fetch citation data.
- `_data/`: YAML/JSON data files used by Jekyll.

---

## 🎨 Coding Style & Conventions

### 1. Markdown & Front Matter
- All pages in `_pages/` must start with YAML front matter.
- Use `layout: default` unless a specific layout is required.
- Use GitHub Flavored Markdown (GFM).
- **Naming:** Use `kebab-case.md` for page filenames.

### 2. Liquid Templates
- Keep logic in templates minimal.
- Use `{% include component.html %}` for modularity.
- Access site variables via `{{ site.variable_name }}`.
- Use `snake_case` for local Liquid variables.

### 3. SCSS / Styling
- **No Direct CSS:** Do not modify `assets/css/main.scss` directly for component styles.
- **Partials:** Add/modify partials in `_sass/`. Follow `_filename.scss` naming (snake_case).
- **Variables:** Use variables from `_sass/_variables.scss` for colors, spacing, and typography.
- **BEM:** Use a simplified BEM or descriptive naming convention (e.g., `.author-profile`, `.masthead`).

### 4. HTML
- Use semantic HTML tags (`<nav>`, `<header>`, `<footer>`, `<section>`).
- Ensure accessibility (alt tags for images, aria-labels where necessary).

### 5. Python (Crawler)
- **Type Hints:** Use type hints for function signatures.
- **Imports:** Standard library first, then third-party.
- **Configuration:** Use `os.environ` for secrets (e.g., `GOOGLE_SCHOLAR_ID`).
- **Clean Code:** Keep `main.py` concise; move complex logic to modules if it grows.

---

## 🤖 Agent Rules

- **Always read `_config.yml`** before suggesting configuration changes.
- **Verify file existence** before referencing them in Liquid tags or `@import` statements.
- **Preserve Front Matter:** When editing Markdown files, never remove or accidentally corrupt the YAML front matter.
- **Check Dependencies:** Before suggesting Python or Ruby code, verify `Gemfile` or `requirements.txt`.
- **Incremental Changes:** Prefer small, focused edits over large rewrites.

---

## 🧪 Testing & Verification

Since there is no formal test suite, verification relies on build success and visual inspection:
- **Build Check:** Run `bundle exec jekyll build`. If it fails, check for Liquid syntax errors or missing files.
- **Crawler Test:** Run the crawler locally with a mock/test ID to verify it generates `results/gs_data.json` correctly.
- **Link Checking:** Ensure internal links use relative paths or `{{ site.baseurl }}`.

---

## 🔄 CI/CD Flow

1. **Trigger:** Changes pushed to `main` or scheduled cron (08:00 UTC).
2. **Action:** `Get Citation Data` workflow runs.
3. **Execution:**
   - Installs Python dependencies.
   - Runs `google_scholar_crawler/main.py`.
   - Pushes `gs_data.json` to `google-scholar-stats` branch.
4. **Deployment:** GitHub Pages rebuilds from the updated branches.

---

## 📝 Common Tasks

### Adding a new page
1. Create `_pages/new-page.md`.
2. Add mandatory front matter:
   ```yaml
   ---
   title: "New Page Title"
   permalink: /new-page/
   ---
   ```
3. Link the page in `_includes/masthead.html` or equivalent navigation.

### Updating Author Info
- Modify the `author` section in `_config.yml`. This updates the sidebar and metadata.

### Customizing Styles
1. Identify the relevant partial in `_sass/` (e.g., `_base.scss` or `_variables.scss`).
2. Apply SCSS changes using existing variables where possible.
3. Verify with `bundle exec jekyll liveserve`.

---

## ⚠️ Known Issues & Troubleshooting
- **Missing Gems:** Run `bundle install` if Jekyll fails to start.
- **Liquid Errors:** Often caused by referencing undefined variables or typos in `{% include %}` paths.
- **Crawler Failures:** Usually due to Google Scholar rate limiting or an invalid `GOOGLE_SCHOLAR_ID`.
