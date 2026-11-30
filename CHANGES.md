# CHANGES

This file lists every way this site differs from the upstream [al-folio](https://github.com/alshedivat/al-folio) starter. Check it before you pull in upstream updates, so you know which files are yours and which can safely take the upstream version.

## Baseline

| Item | Value |
| --- | --- |
| Created from | al-folio template ("Use this template"), 2026-11-29 |
| Upstream commit | `alshedivat/al-folio@e5f84cc` (main, 2026-11-23) |
| This repo's initial commit | `914d522` |
| `al_folio_core` pin | `1.0.15` (see `Gemfile` for all plugin pins) |
| Previous site | `mohas95/mohas95.github.io` (al-folio v0.x, around v0.13.4), kept as a backup |

## How to use this file

- Add an entry whenever you change a **starter file**: `_config.yml`, `Gemfile`, `.github/workflows/*`, `docker-compose*.yml`, `Dockerfile`, `bin/*`.
- Add an entry whenever you add a **local override** of a gem-owned file (`_includes/`, `_layouts/`, `_sass/`). Also run `bundle exec al-folio upgrade overrides audit` and commit `.al-folio-overrides.yml`.
- You don't need to log content changes (posts, projects, news, papers). Those are always yours.
- When updating from upstream, files listed under **Starter files changed** need a manual merge. Every other starter file can take the upstream version as is.

---

## Starter files changed

### `.github/workflows/deploy.yml`

- **2026-11-29** (`bd15f40`): changed `ruby-version: "3.3.5"` to `"3.3"`. GitHub's `ubuntu-26.04` runner only provides the latest patch of each Ruby series, so the deploy job failed with 3.3.5.
  - *On upstream update:* keep `"3.3"`, or a newer series if upstream moves on. Don't go back to an exact patch version.

### `_config.yml`

- **2026-11-29** (`df421ac`): site identity, and `url`/`baseurl` for the test repo.
  - `title: Mohamed Debbagh` (uncommitted local edit; it was `Mohamed Debbagh Portfolio`)
  - `first_name: Mohamed`, `middle_name:` (empty), `last_name: Debbagh`
  - `url: https://mohas95.github.io`
  - `baseurl: /mohas95.github.io_migration`. **Temporary**: set it back to empty after renaming this repo to `mohas95.github.io`.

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
  - `display_tags` and `display_categories` set to the old site's values
  - `scholar.last_name: [Debbagh]`, `first_name: [Mohamed, M.]`. **Fix**: the old site still had `Einstein`, so your name was never highlighted in the publication list.
  - `exclude`: added `CHANGES.md` so this file isn't published on the site
  - **2026-11-29**: `scholar.first_name` now also includes `M` (no period), so papers that list you as "Debbagh, M" highlight your name too.
- **2026-11-29**: talks URLs set back to the old site's, so existing links and search results keep working.
  - `permalink: /lectures/:year/:title/` (was `/blog/...`)
  - `jekyll-archives` posts year/tag/category archives now live under `/lectures/...`
  - `display_tags`: `simulation, computer-vision, robotics, electronics, perspectives, 5-minutes-or-less`, and `display_categories`: `talks, seminar, course-lecture, full-course`. All lowercase now, to match the posts. The old site mixed `Talks`/`talks` and `Course-lecture`/`course-lecture`, so some category links didn't match their posts. Removed `conference-presentation`, which no post used.
  - **Not ported yet** (waiting on decisions): the `datasets`/`robotfleet` collections, `imagemagick.input_directories: assets/certificates/`, and the old `exclude` entries for hidden pages.

## Navigation and pages (`_pages/`)

These are starter example pages that have been changed. On an upstream update, keep your versions. Only pull in upstream changes to a page's body if you want new features.

- **2026-11-29**: simplified the nav bar to **about · publications · talks · works ▾ (projects / datasets / robots) · awards & recognitions**.
  - `publications.md`: `nav_order: 1` (was 2)
  - `blog.md`: renamed to the **talks** page: `title: talks`, `permalink: /talks/`, `nav_order: 2`. The filename is still `blog.md`. Post URLs and tag/category/year archive links still use `/blog/...` (set by `permalink` and `jekyll-archives` in `_config.yml`). Change them together later if wanted.
  - **2026-11-29**: `blog.md` (talks page): the tag, category and year links in the page body now point to `/lectures/...` instead of `/blog/...`, to match the permalink change.
  - `dropdown.md`: became the **works** menu: `title: works`, `nav_order: 3`, children projects (`/projects/`), datasets (`/datasets/`), robots (`/robots/`), separated by dividers.
  - `projects.md`: `nav: false` (now only reachable through the works menu)
  - `datasets.md`: **new** placeholder page at `/datasets/`, `nav: false`
  - `robots.md`: **new** placeholder page at `/robots/`, `nav: false`
  - `recognitions.md`: **new** placeholder page **awards & recognitions** at `/awards/`, `nav: true`, `nav_order: 4`. It uses the same filename and URL as the old site, so old links keep working.
  - Hidden from the nav (`nav: false`), files kept for now: `cv.md`, `profiles.md` (people), `repositories.md`, `teaching.md`. `books.md` and `plugins.md` were already hidden.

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

## Local overrides of gem-owned files

_None yet._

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
- **Font Awesome Pro kit** (`kit.fontawesome.com/32bbae1131.js`): loaded from a `<script>` at the top of the page content instead of overriding `head.liquid`, so no gem-owned file is overridden. Only the about page uses Pro icons.
- **Front matter options kept from the old site**: `selected_papers: true`, `social: true`, `announcements.enabled: true` (limit 5), `latest_posts.enabled: false`. The news and selected papers sections show **al-folio demo content until `_news/` and `papers.bib` are migrated**.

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

### Assets

- `assets/img/pro_pic.jpg`: profile photo, copied from the old site.
- `assets/img/slideshow/`: gallery media. **GIFs converted to MP4** (H.264, CRF 26, max width 1280) with ffmpeg: `011`, `014`, `016`, `017`, `018`. That took them from about 160 MB to about 13 MB. JPGs `001`–`010` copied as is. Unused old files (`012.gif`, `012.jpg`, `015.gif`) were not copied.
- `assets/img/slideshow/thumbs/`: new 240px-tall JPG thumbnails, taken from a middle frame for videos.
- **2026-11-29**: `018.mp4` replaced with a new clip (`farm.mp4`, uploaded; 32 s, 6-plant reconstruction view). The upload used the MPEG-4 Part 2 codec, which Chrome and Firefox can't play, so it was re-encoded to H.264 1280×720 (17 MB down to 2.4 MB). `thumbs/018.jpg` was regenerated from the 16 s mark.

## Pending / to do

- [x] Simplify the nav bar (about, publications, talks, works ▾, awards & recognitions)
- [ ] Decide how to organize projects / datasets / robots content (separate collections, or categories within `_projects`)
- [x] About page
- [x] Publications
- [x] Talks
- [x] Hide the 33 al-folio demo posts in `_posts/` (`published: false`)
- [ ] Delete those 33 stub files when convenient
- [x] News
- [ ] Migrate content (projects, awards)
- [x] Port the remaining `_config.yml` settings from the old site (structural ones still pending, see above)
- [ ] Copy assets (images, certificates, papers, talks)
- [ ] Remove al-folio demo content
- [ ] Test locally with `docker compose up`
- [ ] Rename repos: old site to `mohas95.github.io-old`, this repo to `mohas95.github.io`, and clear `baseurl`
