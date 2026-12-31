# CHANGES

This file lists every way this site differs from the upstream [al-folio](https://github.com/alshedivat/al-folio) starter. Check it before you pull in upstream updates, so you know which files are yours and which can safely take the upstream version.

## Baseline

| Item                       | Value                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------- |
| Created from               | al-folio template ("Use this template"), 2026-11-29                                |
| Upstream commit            | `alshedivat/al-folio@e5f84cc` (main, 2026-11-23)                                   |
| This repo's initial commit | `914d522`                                                                          |
| `al_folio_core` pin        | `1.0.15` (see `Gemfile` for all plugin pins)                                       |
| Previous site              | `mohas95/mohas95.github.io-old` (al-folio v0.x, ~v0.13.4), private archived backup |

## How to use this file

- **Coding agents** (Claude, Copilot, Codex, etc.) are told to keep this file up to date by [`SITE_AGENTS.md`](SITE_AGENTS.md), which `AGENTS.md` points to.
- Add an entry whenever you change a **starter file**: `_config.yml`, `Gemfile`, `.github/workflows/*`, `docker-compose*.yml`, `Dockerfile`, `bin/*`.
- Add an entry whenever you add a **local override** of a gem-owned file (`_includes/`, `_layouts/`, `_sass/`). Also run `bundle exec al-folio upgrade overrides audit` and commit `.al-folio-overrides.yml`.
- Content changes (posts, projects, news, papers) don't need entries, because those files are always yours. The migration is recorded under _Content migrated_ for reference.
- When updating from upstream, files listed under **Starter files changed** need a manual merge. Every other starter file can take the upstream version as is.

---

## Starter files changed

### `.github/workflows/deploy.yml`

- **2026-11-29** (`bd15f40`): changed `ruby-version: "3.3.5"` to `"3.3"`. GitHub's `ubuntu-26.04` runner only provides the latest patch of each Ruby series, so the deploy job failed with 3.3.5.
  - _On upstream update:_ keep `"3.3"`, or a newer series if upstream moves on. Don't go back to an exact patch version.

### Other workflows with an exact Ruby version

- **2026-12-30**: changed `ruby-version` to `"3.3"` in `upgrade-check.yml`, `unit-tests.yml`, `visual-regression.yml` and `copilot-setup-steps.yml` (were `"3.3.5"`), and in `axe.yml` and `broken-links-site.yml` (were `"3.2.2"`). Same cause as `deploy.yml`: `upgrade-check` failed at _Setup Ruby_ because `ubuntu-26.04` doesn't provide 3.3.5. All workflows now use the same Ruby series.
  - _On upstream update:_ keep `"3.3"`, or a newer series if upstream moves on. Don't go back to an exact patch version.

### `AGENTS.md`

- **2026-11-29**: added a short "Site note" block under the title. It says this is a personal site, sends agents to `SITE_AGENTS.md`, and
  requires every change to be logged here. `CLAUDE.md` imports `AGENTS.md`, and `.github/copilot-instructions.md` points to it, so the note
  reaches Claude, Copilot and Codex.
  - _On upstream update:_ take the upstream `AGENTS.md`, then put the Site note block back under the title.

### `_config.yml`

- **2026-11-29** (`df421ac`): site identity, and `url`/`baseurl` for the test repo.
  - `title: Mohamed Debbagh` (changed from `Mohamed Debbagh Portfolio` in a local edit)
  - `first_name: Mohamed`, `middle_name:` (empty), `last_name: Debbagh`
  - `url: https://mohas95.github.io`
  - `baseurl: /mohas95.github.io_migration` while testing; **cleared to empty on 2026-11-29** when the repo was renamed to `mohas95.github.io` (`7efc3c2`). Don't set it to `/`: that produces `//assets/...` links and breaks the site.

- **2026-11-29**: ported settings from the old site's `_config.yml`.
  - `contact_note`: "The best way to reach me is through email."
  - `description`: "A portfolio page showcasing the works of Mohamed Debbagh."
  - `footer_text`: removed the Jekyll/al-folio credit and the Unsplash line; kept "Hosted by GitHub Pages"
  - `icon: android-chrome-512x512.png` (image copied from the old site to `assets/img/`)
  - `footer_fixed: false`, `max_width: 1200px`
  - `analytics.google: G-C4YR61JVD8`. **v1 moved this key**: it was `google_analytics:` plus `enable_google_analytics: true` on the old site. In v1, filling in the ID is enough.
  - `google_site_verification: FKv0P22d5lOQfxAP1Flg2JLoqQ4UTKhBWNG2sfT4tWQ`, `enable_google_verification: true`
  - `blog_name: Featured lectures/talks`, `blog_description: a selection of lectures, talks, presentations and teaching materials`
  - `external_sources: []` (removed the al-folio demo Medium/Google feeds)
  - `display_tags` and `display_categories` set to the old site's values (later normalized; see the talks entry below)
  - `scholar.last_name: [Debbagh]`, `first_name: [Mohamed, M.]`. **Fix**: the old site still had `Einstein`, so your name was never highlighted in the publication list.
  - `exclude`: added `CHANGES.md` so this file isn't published on the site (and `SITE_AGENTS.md`, added on 2026-11-29)
  - **2026-11-29**: `scholar.first_name` now also includes `M` (no period), so papers that list you as "Debbagh, M" highlight your name too.
- **2026-11-29**: talks URLs set back to the old site's, so existing links and search results keep working.
  - `permalink: /lectures/:year/:title/` (was `/blog/...`)
  - `jekyll-archives` posts year/tag/category archives now live under `/lectures/...`
  - `display_tags`: `simulation, computer-vision, robotics, electronics, perspectives, 5-minutes-or-less`, and `display_categories`: `talks, seminar, course-lecture, full-course`. All lowercase now, to match the posts. The old site mixed `Talks`/`talks` and `Course-lecture`/`course-lecture`, so some category links didn't match their posts. Removed `conference-presentation`, which no post used.
  - **Not ported, by decision**: the `datasets`/`robotfleet` collections (works uses `_projects` categories instead) and the old `exclude` entries for hidden pages (handled by the demo cleanup).

- **2026-11-29**: turned on v1 features.
  - **Link previews and SEO:** `serve_og_meta: true` and `serve_schema_org: true` add Open Graph/Twitter card tags and Schema.org data. `og_image: /assets/img/og-image.jpg` points to a **new** 1200×630 preview card (photo, name, title, focus, URL in the theme colour), generated with Pillow.
  - `keywords`: replaced the template's "jekyll, jekyll-theme, …" with research keywords.
  - **Email protection:** `protect_email: true` (`al_email_protect`). Addresses are split at build time, so the HTML has no `user@host` or `mailto:`, and clicking an address copies it.
  - **Cookie consent:** `enable_cookie_consent: true` (`al_cookie`) adds a GDPR consent banner. Google Analytics only loads after a visitor accepts analytics cookies, so analytics will count fewer visits than before.

## Navigation and pages (`_pages/`)

These are starter example pages that have been changed. On an upstream update, keep your versions. Only pull in upstream changes to a page's body if you want new features.

- **2026-11-29**: simplified the nav bar to **about · publications · talks · works ▾ (projects / datasets / robots) · awards & recognitions**.
  - `publications.md`: `nav_order: 1` (was 2)
  - `blog.md`: renamed to the **talks** page: `title: talks`, `permalink: /talks/`, `nav_order: 2`. The filename is still `blog.md`.
  - **2026-11-29**: `blog.md` (talks page): the tag, category and year links in the page body now point to `/lectures/...` instead of `/blog/...`, to match the permalink change.
  - `dropdown.md`: became the **works** menu: `title: works`, `nav_order: 3`, children projects (`/projects/`), datasets (`/datasets/`), robots (`/robots/`), separated by dividers.
  - `projects.md`: `nav: false` (now only reachable through the works menu)
  - `datasets.md`: **new** page at `/datasets/`, `nav: false`. It lists `_projects` entries with `category: datasets` (see _Works_).
  - `robots.md`: **new** page at `/robots/`, `nav: false`. It lists `_projects` entries with `category: robots` (see _Works_).
  - **2026-11-29**: `projects.md`: `display_categories: [research, open-source hardware, software libraries, utility software]`, and the old description restored. The body is the upstream v1 template.
  - `recognitions.md`: placeholder at first, now the full page (see _Content migrated_) **awards & recognitions** at `/awards/`, `nav: true`, `nav_order: 4`. It uses the same filename and URL as the old site, so old links keep working.
  - Hidden from the nav (`nav: false`), files kept for now: `cv.md`, `profiles.md` (people), `repositories.md`, `teaching.md`. `books.md` and `plugins.md` were already hidden.
- **2026-12-30**: added **Live Grows** to the works menu, to list YouTube live streams of the grows.
  - `live_grows.md`: **new** page at `/live-grows/`, `nav: false`. Streams are the `streams:` list in its front matter (newest first). Set `live: false` when a stream ends, to remove its LIVE badge. Scoped CSS (`.live-grow*`) in the page.
  - `dropdown.md`: new `Live Grows` child after robots. Its `live: true` turns on the red dot, which `_includes/header.liquid` draws (see _Local overrides_).
- **2026-12-30**: `profiles.md` (`/people/`): set `published: false`. It's an al-folio demo page whose photo (`assets/img/prof_pic.jpg`) was already deleted, and its broken image links failed the _Check for broken links on site_ workflow. To use the page, replace the demo profiles and remove that line.

## Data files (`_data/`)

- **2026-11-29**: `socials.yml` ported from the old site.
  - Active: `email: mohamed.debbagh@mail.mcgill.ca`, `github_username: mohas95`, `orcid_id: 0009-0009-4636-1024`, `scholar_userid: fHozot8AAAAJ`, in the same order as the old site.
  - **Fix**: the old file had `github_username: mohas95# your...`. With no space before `#`, YAML read the comment as part of the username, which broke the GitHub icon link.
  - Removed v1 demo entries: `cv_pdf` (example PDF), `inspirehep_id`, `rss_icon`, and the Einstein `custom_social`. `cv_pdf` is kept as a commented line, since v1 can show a CV download icon in the socials.
  - Kept the old file's commented list of supported socials as a reference.

- **2026-11-29**: `venues.yml` replaced. The al-folio demo venues are gone, and there's a badge entry (link and colour) for every `abbr` in `papers.bib`: PLANT PHENOMICS, ESWA, IAPR, ECPA, ICPA, CSBE, ASABE, PREPRINT. Every badge now has a colour; on the old site several had none.
- **2026-11-29**: `coauthors.yml` replaced. The demo entries are gone, and co-author names now link to lab pages for Lefsrud, Sun and Adamchuk (the same URLs as the about-page affiliations). Add more people here using the same format.

- **2026-11-29**: `citations.yml` replaced. It held al-folio's demo data (Einstein's Google Scholar profile, about 1,000 papers). Scholar article IDs repeat across different people's profiles, so your publication badges were showing his citation counts. It's now seeded by hand with your 9 papers' counts from your Scholar profile (`fHozot8AAAAJ`) on 2026-11-29.
  - Kept up to date by the starter workflow `.github/workflows/update-citations.yml` (Mon/Wed/Fri), which runs `bin/update_scholar_citations.py` using `scholar_userid` from `socials.yml`. It only runs on the default branch, and Google Scholar sometimes blocks GitHub's servers. If counts go stale, run the script locally (`pip install -r requirements.txt`).

## Site-specific files

- **2026-11-29**: `SITE_AGENTS.md` (**new**): rules for coding agents working on this site. They cover logging every change here, where
  site rules differ from the al-folio starter rules (overrides allowed, `baseurl`), and the content conventions for talks, works, news,
  awards, gallery, video and GIF encoding. The file is excluded from the Jekyll build.

## GitHub repository settings

Changes made in the GitHub web UI. No files changed, so there's nothing to merge on upstream updates.

- **2026-11-29**: disabled the **Lighthouse Badger** workflow (Actions → Disable workflow). It was configured for al-folio's demo site and
  needs a `LIGHTHOUSE_BADGER_TOKEN`, so it failed after every Pages build. Check scores manually with PageSpeed Insights instead.
- **2026-11-29**: disabled the **Update TOCs** workflow. It regenerates TOCs in al-folio's own docs, and on this repo it only reformatted
  `CHANGES.md` and auto-committed to `main`, which caused rejected pushes.
- **2026-11-29**: the old site's repo `mohas95.github.io-old` was made **private** and **archived** (read-only backup). On a free GitHub
  plan, private repos can't serve GitHub Pages, so the old copy at `https://mohas95.github.io/mohas95.github.io-old/` should stop being
  published. Confirmed on 2026-11-29: the old URL no longer serves the site.
- Still enabled, and expected to show results: **Deploy**, **Update Google Scholar Citations**, **Prettier** (fails if files aren't
  Prettier-formatted, but doesn't block deploys), **axe** (accessibility), **CodeQL**, **upgrade-check**.

## Local overrides of gem-owned files

These files shadow the same path in a gem, so your copy wins. **After every `bundle update`**, run `bundle exec al-folio upgrade overrides audit`. If an override is flagged stale, compare it with `… overrides diff <path>`, re-apply the change below to the new upstream version, then run `… overrides accept <path>`.

### `_includes/header.liquid` (from `al_folio_core` 1.0.15)

- **2026-11-29**: removed the "ctrl k" text from the search button in the nav bar, keeping only the magnifying-glass icon. The `Ctrl+K` shortcut still works.
  - On one line:
    `<span class="nav-link">ctrl k <i class="fa-solid fa-magnifying-glass"></i></span>` → `<span class="nav-link"><i class="fa-solid fa-magnifying-glass"></i></span>`
  - Your old v0 site had made the same change.
  - **To do**: run `bundle exec al-folio upgrade overrides audit` once (inside Docker: `docker compose run --rm jekyll bundle exec al-folio upgrade overrides audit`) and commit the `.al-folio-overrides.yml` it creates.
- **2026-12-30**: a works-menu entry with `live: true` in `_pages/dropdown.md` now gets a pulsing red dot after its title (used by Live Grows). The dot is white while you're on that page, because red doesn't show on the highlight colour.
  - Added an `{% if child.live %}` block with a Font Awesome circle icon, right after `{{- child.title -}}` in the dropdown loop.
  - _On upstream update:_ copy the new `header.liquid`, then re-apply this block and the search button change above.

## Content migrated from the old site

### About page (`_pages/about.md`), 2026-11-29

Ported from the old site and cleaned up. The text is the same apart from light grammar fixes.

- **Sidebar** (`profile.more_info`): rebuilt as tidy lists of location, research affiliations and industry affiliations. The stacked `<p><br>` blocks are gone. The old lab is marked "(past)" instead of struck through. Email and Google Scholar were removed here because they already appear in the socials row at the bottom of the page.
- **Research interests**: shown as a three-column card grid (one column on mobile) instead of a nested bullet list.
- **Gallery**: rewritten as a scoped, theme-aware component (`.about-gallery`, in the page's own `<style>`/`<script>`):
  - The slide list moved to front matter (`gallery:`), so you can add, remove or reorder slides and add captions without touching HTML.
  - Media loads lazily: only the current and next slide load, and thumbnails are small JPGs.
  - Prev/next buttons, a counter, play/pause, arrow keys, and pause on hover. Videos advance when they finish. Respects reduced-motion settings. Uses the theme's colours, so it works in dark mode.
  - **Fixed** from the old version:
    - The old CSS set global `* {}`, `img {}` and `.active {}` rules, which leaked into the whole site (for example, it dimmed the active nav item).
    - The email copy button toggled `fa-copy`, but the icon was `fa-clone`, so it never changed.
    - The autoplay interval was inconsistent (20 s at first, 8 s after toggling).
- **2026-11-29**: added **MycoNurseries** (https://www.myconurseries.org/) to the industry affiliations as the second entry, after Ferme d'Hiver, with the `fa-duotone fa-light fa-mushroom` icon.
- **2026-11-29**: research interests, Computer Vision, Sensor Fusion & Robotics column: added "Multimodal representation learning" and "World models for plant growth and robotic systems".
- **Font Awesome Pro kit** (`kit.fontawesome.com/32bbae1131.js`): loaded from a `<script>` at the top of the page content instead of overriding `head.liquid`, so no gem-owned file is overridden. Only the about page uses Pro icons.
- **Front matter options kept from the old site**: `selected_papers: true`, `social: true`, `announcements.enabled: true` (limit 5), `latest_posts.enabled: false`. Since news and publications were migrated (see below), both sections show your own content.

### Publications, 2026-11-29

- `_bibliography/papers.bib`: ported from the old site (9 entries) with two fixes:
  - `Debbagh2024Generative`: removed a stray `"` in the `editor` field (`Nobile, Nicola"`).
  - `adamchuk2023instrumentation`: added `abbr={ECPA}` (European Conference on Precision Agriculture 2023). It had no badge before.
- `_pages/publications.md`: v1 template page with the old description and the "full list on Google Scholar" line restored.
- `assets/img/publication_preview/`: `01.gif`, `02.png` and `03.png` copied from the old site. The demo previews (`brownian-motion.gif`, `wave-mechanics.gif`) are left in place for now.
- The "selected publications" section on the about page now shows your two `selected={true}` papers, instead of demo papers.

### Talks (`_posts/`), 2026-11-29

All 10 posts were ported. The URLs are unchanged (`/lectures/YYYY/name/`).

- **Embeds**: the 13 copies of the inline `.embed-container` `<style>` block are gone. Each embed is now a single `<iframe>` that sizes itself with `aspect-ratio: 16/9`. PDFs use `height: 80vh` and get a "Download PDF" link. Commented-out embeds were removed.
- **Links**: asset links like `/assets/...` now use `{{ '/assets/...' | relative_url }}`, so they work under any `baseurl`, including the test repo.
- **Front matter**:
  - Tags are space-separated. The old `computer-vision, 5-minutes-or-less` style created tags like `computer-vision,` with the comma included.
  - Tags and categories are lowercase.
- **Typos fixed**:
  - "ecture" → "Lecture" (capacitors)
  - "Compuational" → "Computational" (Intro CV)
  - In the B21 post: "Perspectices", "attendence", "failurs"
  - Fixed a double slash in the CRF YouTube URL.
- **CFIA post**: removed the empty "**Abstract** —" line. Add the abstract when you have it.
- `_posts/_template.md`: **new** copy-and-fill template for future talks. Jekyll ignores it because the name starts with `_`.
- **Assets**:
  - `assets/papers/2023-03-17_NeRF_Literature_Review.pdf`
  - `assets/talks/B21Showcase2026/`: `gallery/1–9.jpg`, `pamphlet.jpg`, `Poster_Perspective_of_AI_Alignment.pdf`
  - Not copied, because no page uses them: the other `assets/papers/*.pdf` files (NST, attr_to_img, the ASABE 2023 poster and report) and `poster1–3*.jpg`. They're still in the old repo.
- **Demo posts**: the 33 al-folio demo posts in `_posts/` were each overwritten with a stub (`published: false`), so they no longer appear on the site. The files themselves still need deleting by hand; files can't be deleted from the Claude session.

### News (`_news/`), 2026-11-29

All 5 news items from the old site are ported. They show on the about page (limit 5, scrollable).

- The three demo files were overwritten instead of deleted: `announcement_1.md` (Hello World), `announcement_2.md` (Google talk) and `announcement_3.md` (Plant Phenomics). `announcement_4_CFIA.md` and `announcement_5_b212026showcase.md` keep their old names. The order on the page comes from each item's `date`, not the filename.
- Links to your own talk pages now use `{{ '/lectures/...' | relative_url }}` instead of the hard-coded `https://mohas95.github.io/...`, so they work on the test repo too. The Google talk item now links to its talk page; the YouTube video is embedded there.
- Wording: "Checkout" → "Check out", "presented to the CFIA" → "presented to the Canadian Food Inspection Agency (CFIA)", and the journal name is now in italics.
- **To add news**: create `_news/announcement_N.md` with the same front matter (`date`, `inline: true`) and a one-line body.

### Awards & recognitions (`_pages/recognitions.md`), 2026-11-29

The placeholder was replaced with a redesigned page. Same URL (`/awards/`), same entries as the old site.

- **Data-driven**: awards, certificates and memberships are lists in the page's front matter (`awards:`, `certificates:`, `memberships:`). You edit those lists, not HTML.
- **Awards**: each row has an icon, title, organization, year (right-aligned) and pill-style link buttons. Organization names were split out of the old one-line titles.
- **Certificates and memberships**: a responsive card grid. Each card has a sharp preview and opens the PDF. The old previews were 120px wide and blurry; new 640px previews were rendered from page 1 of each PDF with `pdftoppm`.
- Scoped CSS in the page itself (`.rec-*` classes), using theme colours, so it works in dark mode.
- **Fixed**: the old `/assets/...` links ignored `baseurl` (they now use `relative_url`), and the HTML used non-standard `<Strong>` tags.
- **2026-11-29**: added **Mitacs Accelerate Research Internship** (2022–2026; partners Gardyn, Canadensys Aerospace × CSA and Ferme d'Hiver) as one entry, second in the list after the BLUE fellowship. It links to the Mitacs program page (https://www.mitacs.ca/our-programs/accelerate/).
- **Assets**: `assets/certificates/` holds 6 PDFs, renamed to URL-friendly names (no spaces). New previews are in `assets/certificates/preview/*.jpg`.
  - `2026-b21-blue-fellowship`, `2023-canada-ukraine-young-scientists-workshop`, `2022-hazardous-waste-management`, `2022-whmis-2015`, `2021-ivado-mila-deep-learning-school`, `2024-ieee-computer-society`
  - Not ported: the 4 Udacity certificates, which were commented out on the old site. They're still in the old repo.

### Works: projects, robots, datasets (`_projects/`), 2026-11-29

**Structure:** one `_projects` collection, as on the old site. The `category` field decides which works page a card appears on:

| Page     | Categories                                                           |
| -------- | -------------------------------------------------------------------- |
| projects | research, open-source hardware, software libraries, utility software |
| robots   | robots                                                               |
| datasets | datasets                                                             |

`robots.md` and `datasets.md` each show a single card grid for their category (`works_category:` in front matter), with an empty-state message when nothing is in it yet.

**Category names tidied:**

- `open-source hardware system` → `open-source hardware`
- `software library` → `software libraries`
- `utility software packages` → `utility software`
- `Ag-Robots` → `robots`

**Entries ported:**

| Category             | Entries                                   |
| -------------------- | ----------------------------------------- |
| research             | HORTIS                                    |
| open-source hardware | Kiichigo Motion Firmware, Atmino, Nutrino |
| software libraries   | Pico Captive Connect, Pico Common Sensors |
| utility software     | CamPi Server, WIPI                        |
| robots               | BERR-E, Cotton Rover                      |

**Cleanup:**

- Detail pages switched from the `distill` layout to `page`. All of them had copied the full distill demo front matter (mermaid, charts, tikzjax, a demo bibliography, `.fake-img` styles) without using any of it.
- **HORTIS**: kept the real content (overview, research objectives, documentation, contributors) and removed about 30 KB of pasted al-folio distill demo sections (footnotes, code blocks, mermaid, leaflet, charts, TikZ…). The placeholder data table (`B`/`C`/`E`/`F` cells) became a list of data types. Old internal names "CHIP&PRD"/"CHIP system" were replaced with HORTIS. Typos fixed ("aquisition", "Aknowledgement", "pHD"). Atmino and Nutrino are linked with `relative_url`. Added a sidebar table of contents.
- **Cotton Rover**: the inline `.embed-container` styles were replaced with single `<iframe>`s.
- **Fixed broken images**: Atmino and Nutrino pointed to `.png` files, but the images are `.jpg`.
- **GitHub icons**: added `github:` to the 5 entries whose repos are public. Atmino and Nutrino repos are private, so they have no link.
- **Placeholders**: Atmino, Nutrino and BERR-E still have placeholder bodies, and their one-line descriptions are written from their titles. Write real ones when ready.
- Not ported: `3_project.md` and `distill_template.md` (demos).
- `_projects/_template.md`: **new** copy-and-fill template.
- The 9 demo projects (`1_project.md`–`9_project.md`) were overwritten with `published: false` stubs, so they no longer appear on the site. Delete the stubs by hand.
- **Images** (`assets/img/`):
  - `Atmino.jpg`, `Nutrino.jpg`, `berre.png`, `cottonRover.png`, `pico.png`, `rpi_logo.png` and `wipi_portal_preview.png` copied as they were.
  - `HORTIS.gif` and `motion.gif` were re-encoded at 320px wide with ffmpeg (128-colour palette), as **full frames** (`-gifflags -offsetting-transdiff`).
    - **Why full frames:** with `imagemagick.enabled`, the theme turns card images into responsive `.webp` files (`convert in.gif … out.webp`, without `-coalesce`). GIFs that store only the changed pixels per frame come out of that conversion as speckled, broken frames. That broke the HORTIS card, and left a small glitch in Kiichigo's.
    - Sizes: HORTIS 7.5 MB → 6.5 MB, motion 3.5 MB → 2.8 MB. Browsers load the much smaller `.webp` versions; the GIF is only a fallback.
    - **For future GIF card images:** re-encode with `ffmpeg -i in.gif -vf "scale=320:-2:flags=lanczos,split[a][b];[a]palettegen=max_colors=128[p];[b][p]paletteuse" -gifflags -offsetting-transdiff out.gif`.
    - `publication_preview/01.gif` was left as the original. The publications page shows it directly (`avoid_scaling`), so the conversion doesn't matter there, and a full-frame version would be 9.6 MB.

### New project: SI-PGS (`_projects/SI-PGS.md`), 2026-11-29

A research project page for the ANNPR 2024 paper _Generative Plant Growth Simulation from Sequence-Informed Environmental Conditions_,
built from the paper PDF (arXiv 2405.14796v3) and the [GitHub repo](https://github.com/mohas95/Sequence-Informed-Plant-Growth-Simulation).

- `category: research`, `importance: 2` (after HORTIS), URL `/projects/SI-PGS/`, `github:` icon on the card, sidebar TOC.
- **Layout**: a research-paper header (title, linked authors, affiliations, venue, and Paper/arXiv/Code/BibTeX buttons), then a teaser
  video, abstract, motivation, method (with figures), dataset, results table (Table 1), key findings, supplemental video, code, citation
  and acknowledgements. Scoped CSS (`.rp-*`) that works in dark mode. The page text paraphrases and summarizes the paper; the numbers come
  from Table 1.
- **Assets** in `assets/img/projects/sipgs/`:
  - `fig1.jpg`, `fig2.jpg`, `fig3.jpg`, `fig4.jpg`: Figures 1–4 cropped from the PDF, rendered at 216 dpi with `pdftoppm`
  - `s1-outputs.mp4` and `s2-beta.mp4`: the repo's Fig. S1/S2 GIFs (79 MB and 21 MB) converted to H.264 (8.2 MB and 2.2 MB), with
    `s1-poster.jpg` and `s2-poster.jpg` posters
  - `sipgs-card.gif`: the card animation (SI-PGS β = 0.90 panel from Fig. S1, every 8th frame, 280px, 96 colours, full frames,
    3.2 MB)
- `_bibliography/papers.bib`: `Debbagh2024Generative` gained `code=` (GitHub) and `website=` (this page), so the publications entry shows
  **Code** and **Website** buttons.

### Publication update, 2026-11-30

- `_bibliography/papers.bib`: the chickpea-pod SAM paper went from preprint to published in _Computers and Electronics in Agriculture_ 251,
  111968 (1 September 2026), DOI `10.1016/j.compag.2026.111968`.
  - Key renamed `jiang2025adapting` → `jiang2026adapting`. `abbr` changed `PREPRINT` → `COMPAG`. Added `journal`, `volume`, `pages`,
    `issn` and `url` (ScienceDirect), and replaced the arXiv DOI with the journal DOI.
  - Kept `arxiv={2509.25805}` (arXiv button) and the same `google_scholar_id`, so the citation badge keeps working.
  - Title uses the journal's capitalization.
  - **Abstract still the arXiv v1 text**: the published abstract was revised (for example, it reports 4.62% trainable parameters, where
    arXiv v1 says 4.26%). Replace it with the journal abstract.
- `_data/venues.yml`: added a `COMPAG` badge that links to the journal.

### Project pages: Nutrino, Atmino, campi server, 2026-12-09

Written from each project's GitHub README (repos cloned on 2026-12-09). Each page has an overview, hardware or features, data format,
getting-started steps and a link to the full README.

- `_projects/Nutrino.md`: replaced the placeholder with a full page: sensors and pins, MQTT topics and an example reading, the
  calibration procedure, and build/setup steps. Added `github:` (the repo is now public) and a sidebar TOC. The description now says what
  it measures.
  - **New assets** in `assets/img/projects/nutrino/`: `circuit.jpg` (the v1.1 schematic, rendered from the repo's PDF with `pdftoppm`)
    and `pcb.jpg` (top layer of the v1.1 PCB PDF). Each links to its PDF on GitHub.
- `_projects/Atmino.md`: same for Atmino: sensors and pins (SHT35, K30, PAR), the K30 power note, MQTT output, build/setup steps,
  `github:` and a sidebar TOC.
- `_projects/campi_server.md` (**new**, replaces `pi_cam_server.md`): the repo was renamed `pi_cam_server` → `campi_server` and reached
  v1.0.1. The card was a redirect to the old repo; it's now a full page at `/projects/campi/` (title "campi server") covering cameras,
  pipelines, the data API, the publish/timelapse/monitor plugins, install steps and the roadmap. `pi_cam_server.md` was deleted; it had no
  page URL of its own (it redirected), so no links break.

### campi server page: v1.0.2 and the new docs, 2026-12-09

- **2026-12-09**: `_projects/campi_server.md` updated for campi v1.0.2, after the repo's documentation was reworked. _Why:_ the page
  linked to sections of the old README that moved, and didn't mention the new licence terms.
  - The description and overview now lead with what campi is for (research and computer-vision rigs that run unattended), as on the new
    README.
  - New sections: _Use it from code_ (a `curl` and Python capture example), _Documentation_ (a table linking the new guides `INSTALL.md`,
    `CAMERAS.md`, `API.md` plus `PIPELINES.md`, `PLUGINS.md`, `STREAMING.md` and the change log), _Contributing_ and _License_ (GPL v3
    with the plugin exception, and the "Cite this repository" button).
  - Features gained a _Built to run unattended_ group; the roadmap now matches the repo's (login first, then hardware encoding).
  - Same URL (`/projects/campi/`), card image and category, so nothing else on the site changes.

### Assets

- `assets/img/pro_pic.jpg`: profile photo, copied from the old site.
- `assets/img/slideshow/`: gallery media. **GIFs converted to MP4** (H.264, CRF 26, max width 1280) with ffmpeg: `011`, `014`, `016`, `017`, `018`. That took them from about 160 MB to about 13 MB. JPGs `001`–`010` copied as is. Unused old files (`012.gif`, `012.jpg`, `015.gif`) were not copied.
- `assets/img/slideshow/thumbs/`: new 240px-tall JPG thumbnails, taken from a middle frame for videos.
- **2026-11-29**: `018.mp4` replaced with a new clip (`farm.mp4`, uploaded; 32 s, 6-plant reconstruction view). The upload used the MPEG-4 Part 2 codec, which Chrome and Firefox can't play, so it was re-encoded to H.264 1280×720 (17 MB down to 2.4 MB). `thumbs/018.jpg` was regenerated from the 16 s mark.

## Remaining al-folio demo content

This is still in the repo, and some of it is **still published on the live site**, even where it isn't linked from the nav. Delete it, or ask Claude to hide it.

- **Visible on the site:**
  - `_projects/1_project.md`–`9_project.md`: now hidden stubs (`published: false`). Delete them by hand.
  - `_books/the_godfather.md` and `_teachings/*.md`: published at `/books/...` and `/teachings/...`. Their collections are still enabled in `_config.yml` (`collections: books, teachings`).
  - Hidden-from-nav pages that are still reachable by URL: `cv.md` (`/cv/`, Einstein's CV), `repositories.md`, `teaching.md`, `books.md`, `plugins.md`. (`profiles.md` is hidden since 2026-12-30.)
- **Demo data:** `_data/cv.yml` (Einstein), `_data/repositories.yml`, `_data/featured_plugins.yml`, `assets/json/resume.json`.
- **Demo assets**, about 50 MB in total:
  - `assets/img/1–12.jpg`, `prof_pic.jpg`, `prof_pic_color.png` (14 MB), `rhino.png`, `book_covers/`, `template_error.png`
  - `assets/video/*.mp4` (about 27 MB), `assets/audio/*.mp3`, `assets/plotly/demo.html` (4 MB)
  - `assets/rendercv/rendercv_output/Albert_Einstein_CV.pdf`, `assets/pdf/example_pdf.pdf`, `assets/jupyter/blog.ipynb`, `assets/html/relativity.html`, `assets/bibliography/2018-12-22-distill.bib`
  - `assets/img/publication_preview/brownian-motion.gif`, `wave-mechanics.gif`
- `_pages/about_einstein.md`: excluded from the build by the starter config, so it's harmless.
- The 33 stub demo posts in `_posts/` (`published: false`).

## Open decisions

- Replace the arXiv abstract of `jiang2026adapting` in `papers.bib` with the published journal abstract.
- `apple_touch_icon` (needs a 180×180 PNG).
- Citation auto-deploy: add a `PAT` secret and uncomment `token: ${{ secrets.PAT }}` in `.github/workflows/update-citations.yml`.
- Paper missing from `papers.bib`: "Development of a low-cost wireless sensor network for passive in situ measurement of soil greenhouse gas emissions" (on Google Scholar, 6 citations).
- Font Awesome Pro kit: add `localhost` to the kit's allowed domains if the Pro icons don't show during local testing.

## Pending / to do

- [x] Simplify the nav bar (about, publications, talks, works ▾, awards & recognitions)
- [x] Port `_config.yml` settings from the old site (structural ones pending, see _Open decisions_)
- [x] Socials
- [x] About page (including gallery media)
- [x] Publications (plus venues, coauthors, citations)
- [x] Talks (hid the 33 demo posts)
- [x] News
- [x] Awards & recognitions
- [x] Projects, datasets, robots (single `_projects` collection with categories)
- [x] SI-PGS research project page
- [x] Write real content for Atmino and Nutrino (2026-12-09), and turn the CamPi card into a campi server page
- [ ] Write real content for BERR-E
- [ ] Run the overrides audit once and commit `.al-folio-overrides.yml`
- [ ] Remove the remaining demo content (see above)
- [x] Test locally, commit and push
- [x] Rename repos (old site to `mohas95.github.io-old`, this repo to `mohas95.github.io`) and clear `baseurl`; live since 2026-11-29 (`7efc3c2`)
- [x] Old repo `mohas95.github.io-old` made private and archived; the old URL no longer serves the site
- [x] Local folder renamed to `~/repo/mohas95.github.io`, and the remote set to `git@github.com:mohas95/mohas95.github.io.git`
