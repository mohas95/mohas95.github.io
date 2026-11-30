---
layout: page
title: robots
permalink: /robots/
description: A roster of robots I have developed.
nav: false
# Lists every file in _projects/ with `category: robots`, sorted by `importance`.
works_category: robots
empty_message: Robots coming soon.
---

{%- assign items = site.projects | where: "category", page.works_category | sort: "importance" -%}
{% if items.size > 0 %}
<div class="projects">
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in items %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
{% else %}
<p><em>{{ page.empty_message }}</em></p>
{% endif %}
