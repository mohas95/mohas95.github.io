---
# HOW TO ADD A TALK
# 1. Copy this file into _posts/ and name it YYYY-MM-DD-short-name.md
#    (the date in the filename is required; files starting with "_" are ignored by Jekyll).
# 2. Fill in the fields below, write the body, and delete these comment lines.
# 3. Put any PDFs/images in assets/talks/<short-name>/ and link them with relative_url (see below).
layout: post
title: (Host / Event) Title of the talk
date: 2026-01-01 12:00:00
description: One-sentence summary shown in the talks list.
tags: simulation computer-vision # space-separated, lowercase; see display_tags in _config.yml
categories: talks # one of: talks, seminar, course-lecture, full-course, conference-presentation
featured: false # true = pinned as a card at the top of the talks page
citation: true # adds a "cite this page" BibTeX box at the bottom
# images:
#   spotlight: true # enable click-to-enlarge photo galleries (class="spotlight")
---

**Abstract** — A short paragraph about the talk.

### Presentation:

<!-- YouTube: use the /embed/ URL (Share > Embed). Google Slides: File > Share > Publish to web > Embed. -->
<iframe src="https://www.youtube.com/embed/VIDEO_ID" style="width:100%; aspect-ratio:16/9; border:0;" loading="lazy" allowfullscreen></iframe>

### Slides (PDF):

<iframe src="{{ '/assets/talks/short-name/slides.pdf' | relative_url }}" style="width:100%; height:80vh; border:0;" loading="lazy"></iframe>

[Download PDF]({{ '/assets/talks/short-name/slides.pdf' | relative_url }})
