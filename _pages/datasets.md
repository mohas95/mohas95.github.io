---
layout: page
title: datasets
permalink: /datasets/
description: Datasets I have made available. Please take careful note of the licenses for each dataset.
nav: false
# Lists every file in _projects/ with `category: datasets`, sorted by `importance`.
works_category: datasets
empty_message: Datasets coming soon.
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
