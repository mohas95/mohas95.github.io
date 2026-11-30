---
# HOW TO ADD A WORKS ENTRY (project, robot, or dataset)
# 1. Copy this file into _projects/ as short-name.md (files starting with "_" are ignored).
# 2. Pick the category; it decides which works page the card appears on:
#      projects page: research | open-source hardware | software libraries | utility software
#      robots page:   robots
#      datasets page: datasets
# 3. Put the card image in assets/img/ (or assets/img/projects/) and set img below.
# 4. Either write a full page below the front matter, OR set `redirect:` to send the
#    card straight to an external site (e.g. a GitHub repo) and leave the body empty.
layout: page
title: Short name
description: One or two sentences shown on the card.
img: assets/img/your-image.jpg
category: research
importance: 1 # order within its section (1 = first)
# github: https://github.com/mohas95/repo   # adds a GitHub icon to the card
# redirect: https://github.com/mohas95/repo # card links here instead of to a page
# permalink: /robots/short-name/            # optional custom URL (default /projects/short-name/)
# toc:
#   sidebar: left                           # table of contents for long pages
---

## Overview

What it is and why it matters.

<!-- Embeds: YouTube /embed/ links, Google Slides "Publish to web" embeds, or Autodesk viewer links -->
<!-- <iframe src="https://www.youtube.com/embed/VIDEO_ID" style="width:100%; aspect-ratio:16/9; border:0;" loading="lazy" allowfullscreen></iframe> -->
