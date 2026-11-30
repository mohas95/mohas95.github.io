# Site rules for coding agents

This repository is **Mohamed Debbagh's personal academic website** (`https://mohas95.github.io`), created from the
[al-folio](https://github.com/alshedivat/al-folio) v1 template. It is **not** the al-folio starter repo. Where these rules
conflict with `AGENTS.md`, `CLAUDE.md` or `docs/`, **these rules win**.

## 1. Log every change in `CHANGES.md` (required)

Every change you make to this repo must be recorded in [`CHANGES.md`](CHANGES.md) **in the same task, before you finish**.
A change is not done until it is logged. This applies to every agent and tool (Claude, Copilot, Codex, Cursor, etc.).

- Put the entry in the matching section:
  - **Starter files changed**: `_config.yml`, `Gemfile`, `.github/workflows/*`, `docker-compose*.yml`, `Dockerfile`, `bin/*`, `AGENTS.md`, `CLAUDE.md`
  - **Navigation and pages**: `_pages/*`
  - **Data files**: `_data/*`
  - **Local overrides of gem-owned files**: anything under `_includes/`, `_layouts/`, `_sass/`
  - **Content**: posts, projects, news, publications, awards and assets (a short entry is enough)
  - **GitHub repository settings**: changes made in the GitHub UI (workflows, Pages, secrets) that the user tells you about
- Each entry starts with the date in bold (`- **YYYY-MM-DD**: ...`) and says **what** changed, **why**, and, for starter
  files and overrides, **what to do on an upstream al-folio update**.
- Update the **Pending / to do** and **Open decisions** lists when you finish or create an item.
- Keep the file **Prettier-formatted** (`printWidth: 150`): use `_italics_` (not `*italics*`), and pad table columns to
  equal width. The `Prettier` workflow checks this on every push.

## 2. Things that differ from the al-folio starter rules

- **Local overrides are allowed here.** The "stop sign" in `AGENTS.md` applies to the starter repo only. If you override a
  gem file, copy it from the **pinned gem version** in `Gemfile`, change as little as possible, log it under _Local
  overrides_, and tell the user to run `bundle exec al-folio upgrade overrides audit` and commit `.al-folio-overrides.yml`.
- `baseurl` is **empty** (this repo is `mohas95.github.io`). Never set it to `/`, because that produces `//assets/...`
  links and breaks the site.
- Do not edit `README.md`, `CLAUDE.md` or `docs/` content; they are al-folio's documentation.

## 3. Site conventions

- **Links to site files**: always `{{ '/path/' | relative_url }}`, never a bare `/assets/...` or a hard-coded
  `https://mohas95.github.io/...`.
- **Talks**: `_posts/YYYY-MM-DD-name.md`, copied from `_posts/_template.md`. URLs are `/lectures/:year/:title/`.
  Categories: `talks`, `seminar`, `course-lecture`, `full-course`. Tags are lowercase and space-separated.
- **Works**: one `_projects/` collection. The `category` field picks the page:
  - projects page: `research`, `open-source hardware`, `software libraries`, `utility software`
  - robots page: `robots`
  - datasets page: `datasets`

  Start new entries from `_projects/_template.md`.
- **News**: `_news/announcement_N.md` with `inline: true` and a dated front matter.
- **Awards, certificates, memberships**: edit the front-matter lists in `_pages/recognitions.md`. Certificate PDFs go in
  `assets/certificates/` with a 640px JPG preview of the same name in `assets/certificates/preview/`.
- **About-page gallery**: edit the `gallery:` list in `_pages/about.md`. Media goes in `assets/img/slideshow/`, and a
  240px-tall JPG thumbnail with the same base name goes in `thumbs/`.
- **Embeds**: one `<iframe>` with `style="width:100%; aspect-ratio:16/9; border:0;" loading="lazy" allowfullscreen`.
  Don't paste the old `.embed-container` `<style>` blocks.
- **Video**: H.264 MP4 only (`ffmpeg ... -c:v libx264 -crf 26 -pix_fmt yuv420p -movflags +faststart -an`). Convert
  MPEG-4 Part 2 or GIF animations.
- **GIF card images**: save every frame complete (`-gifflags -offsetting-transdiff`). Otherwise the theme's WebP
  conversion produces speckled frames.
- **Citations**: `_data/citations.yml` is keyed `fHozot8AAAAJ:<google_scholar_id>` and is refreshed by
  `.github/workflows/update-citations.yml`.
- **Font Awesome Pro** icons are only loaded on the about page, by a kit `<script>` at the top of `_pages/about.md`.

## 4. Before you finish

- Run or ask the user to run `docker compose up` and check the pages you touched.
- Confirm that `CHANGES.md` has an entry for every file you changed.
