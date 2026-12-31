---
layout: page
title: Live Grows
permalink: /live-grows/
description: Live streams of my plant grows.
nav: false
# To add a stream, copy an entry below and put the newest first.
#   id:      the part of the YouTube link after /live/ or v=
#   live:    true shows the red LIVE badge; set it to false once the stream has ended
#   started: YYYY-MM-DD
#   summary: optional, accepts Markdown
streams:
  - title: Grow at the Phytotron 24/7
    id: wBbaVEnPir4
    live: true
    started: 2026-12-27
    summary: Plants growing in the [HORTIS](/projects/HORTIS/) grow system, streamed with [campi server](https://mohas95.github.io/campi_server/latest/).
---

<style>
  .live-grow { margin-bottom: 3rem; }
  .live-grow iframe { display: block; width: 100%; aspect-ratio: 16/9; border: 0; border-radius: 6px; }
  .live-grow-head { display: flex; flex-wrap: wrap; align-items: center; gap: 0.35rem 0.75rem; margin-bottom: 0.75rem; }
  .live-grow-head h2 { margin: 0; font-size: 1.5rem; }
  .live-grow-badge { display: inline-flex; align-items: center; gap: 0.4rem; padding: 0.15rem 0.55rem; border-radius: 4px; background: #c4001a; color: #fff; font-size: 0.75rem; font-weight: 700; letter-spacing: 0.05em; }
  .live-grow-badge::before { content: ""; width: 0.5rem; height: 0.5rem; border-radius: 50%; background: #fff; animation: live-grow-pulse 1.6s ease-in-out infinite; }
  .live-grow-meta { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 0.25rem 1.5rem; margin-top: 0.75rem; }
  .live-grow-meta p { margin: 0; }
  @keyframes live-grow-pulse { 50% { opacity: 0.25; } }
  @media (prefers-reduced-motion: reduce) { .live-grow-badge::before { animation: none; } }
</style>

{% assign site_link = '](' | append: site.baseurl | append: '/' %}
{% for stream in page.streams %}

<section class="live-grow">
  <div class="live-grow-head">
    <h2>{{ stream.title }}</h2>
    {% if stream.live %}<span class="live-grow-badge">LIVE</span>{% endif %}
  </div>
  <iframe src="https://www.youtube.com/embed/{{ stream.id }}" title="{{ stream.title | escape }}" loading="lazy" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <div class="live-grow-meta">
    <div>{{ stream.summary | replace: '](/', site_link | markdownify }}</div>
    <p>Started {{ stream.started | date: "%B %-d, %Y" }} · <a href="https://www.youtube.com/live/{{ stream.id }}">Watch on YouTube</a></p>
  </div>
</section>
{% endfor %}
