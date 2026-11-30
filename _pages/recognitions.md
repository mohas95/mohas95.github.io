---
layout: page
permalink: /awards/
title: awards & recognitions
description: Awards, fellowships, and grants, along with certificates and professional memberships.
nav: true
nav_order: 4

# ===========================================================================
# Edit the lists below to update the page. Newest first.
# icon: any free Font Awesome solid icon name (https://fontawesome.com/search?ic=free)
# links: optional; each one becomes a small button.
# ===========================================================================
awards:
  - title: Research Fellowship, BLUE Program
    org: Building 21, McGill University
    year: 2024, 2026
    icon: fa-graduation-cap
    links:
      - { label: Profile, url: "https://www.building21.ca/scholars/mohamed-debbagh-2" }
  - title: Mitacs Accelerate
    org: "Mitacs · industry partners: Gardyn, Canadensys Aerospace × Canadian Space Agency, Ferme d'Hiver"
    year: 2022–2026
    icon: fa-handshake
    links:
      - { label: Program, url: "https://www.mitacs.ca/our-programs/accelerate/" }
  - title: Student Experience Enhancement Fund (SEEF)
    org: McGill University
    year: 2024
    icon: fa-award
    links:
      - { label: Award page, url: "https://www.mcgill.ca/osas/internshipawards" }
  - title: Douglas and Doreen Jose Student Experience Enhancement Award
    org: McGill University
    year: 2023
    icon: fa-award
    links:
      - { label: Award page, url: "https://www.mcgill.ca/osas/internshipawards" }
      - { label: Report, url: "https://www.mcgill.ca/osas/files/osas/mohammed_debaugh_et_al._seef_2023_deepbloom_open_source_sensor_platform.pdf" }
  - title: Controlled Environment Agriculture Farming Challenge, grant recipient
    org: Innovative Solutions Canada (AAFC)
    year: 2022
    icon: fa-seedling
    links:
      - { label: Grant page, url: "https://ised-isde.canada.ca/site/innovative-solutions-canada/en/enhancing-automation-controlled-environment-agriculture-farming" }
  - title: MAIS Hackathon 2020, 3rd Place Overall Hack
    org: McGill Artificial Intelligence Society
    year: 2020
    icon: fa-trophy
    links:
      - { label: Hackathon, url: "https://mais-hacks-2020.devpost.com/" }
      - { label: Devpost, url: "https://devpost.com/software/plant-disease-identifier" }
  - title: "Dobson Cup: Food and Agribusiness Convergent Innovation Prize"
    org: McGill Dobson Centre for Entrepreneurship (Observe Agriculture)
    year: 2019
    icon: fa-trophy
    links:
      - { label: Award page, url: "https://www.mcgill.ca/dobson/article/dobson-winners/winners-mcgill-dobson-cup-2019-powered-national-bank" }
  - title: Robert S. Broughton Student Internship Award in Agricultural Engineering
    org: McGill University
    year: 2015
    icon: fa-award
    links:
      - { label: Award page, url: "https://www.mcgill.ca/osas/internships/studentinfo" }

# Files live in assets/certificates/ (PDF) and assets/certificates/preview/ (JPG, same name).
certificates:
  - title: Building 21 2025 BLUE Fellowship
    org: Building 21 × Mila
    date: January 23, 2026
    file: 2026-b21-blue-fellowship
  - title: Interdisciplinary Workshop for Young Scientists from Canada and Ukraine
    org: McGill University
    date: February 27, 2023
    file: 2023-canada-ukraine-young-scientists-workshop
  - title: Hazardous Waste Management for Laboratory
    org: McGill Environmental Health and Safety
    date: September 14, 2022
    file: 2022-hazardous-waste-management
  - title: WHMIS 2015 Online Course & Exam
    org: McGill Environmental Health and Safety
    date: September 14, 2022
    file: 2022-whmis-2015
  - title: 6th IVADO/Mila Deep Learning School
    org: IVADO & Mila
    date: April 29, 2021
    file: 2021-ivado-mila-deep-learning-school

memberships:
  - title: IEEE Computer Society
    org: Graduate Student Member
    date: December 2024
    file: 2024-ieee-computer-society
---

<div class="rec-awards">
  {% for a in page.awards %}
    <div class="rec-award">
      <div class="rec-icon"><i class="fa-solid {{ a.icon | default: 'fa-award' }}"></i></div>
      <div class="rec-body">
        <div class="rec-title">{{ a.title }}</div>
        <div class="rec-meta">{{ a.org }}</div>
        {% if a.links %}
          <div class="rec-links">
            {% for l in a.links %}
              <a class="rec-link" href="{{ l.url }}" target="_blank" rel="noopener">{{ l.label }} <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
            {% endfor %}
          </div>
        {% endif %}
      </div>
      <div class="rec-year">{{ a.year }}</div>
    </div>
  {% endfor %}
</div>

<h2 class="rec-heading">Certificates</h2>

<div class="rec-grid">
  {% for c in page.certificates %}
    {% assign pdf = c.file | prepend: '/assets/certificates/' | append: '.pdf' | relative_url %}
    {% assign img = c.file | prepend: '/assets/certificates/preview/' | append: '.jpg' | relative_url %}
    <a class="rec-card" href="{{ pdf }}" target="_blank" rel="noopener">
      <div class="rec-thumb"><img src="{{ img }}" alt="{{ c.title }} certificate" loading="lazy"></div>
      <div class="rec-card-body">
        <div class="rec-title">{{ c.title }}</div>
        <div class="rec-meta">{{ c.org }} · {{ c.date }}</div>
      </div>
    </a>
  {% endfor %}
</div>

<h2 class="rec-heading">Professional memberships</h2>

<div class="rec-grid">
  {% for c in page.memberships %}
    {% assign pdf = c.file | prepend: '/assets/certificates/' | append: '.pdf' | relative_url %}
    {% assign img = c.file | prepend: '/assets/certificates/preview/' | append: '.jpg' | relative_url %}
    <a class="rec-card" href="{{ pdf }}" target="_blank" rel="noopener">
      <div class="rec-thumb"><img src="{{ img }}" alt="{{ c.title }} membership certificate" loading="lazy"></div>
      <div class="rec-card-body">
        <div class="rec-title">{{ c.title }}</div>
        <div class="rec-meta">{{ c.org }} · {{ c.date }}</div>
      </div>
    </a>
  {% endfor %}
</div>

<style>
  /* ---- awards list ---- */
  .rec-awards { display: flex; flex-direction: column; gap: 0.25rem; margin-bottom: 2.5rem; }
  .rec-award { display: grid; grid-template-columns: 2.75rem 1fr auto; gap: 1rem; align-items: start; padding: 0.9rem 0; border-bottom: 1px solid var(--global-divider-color); }
  .rec-award:last-child { border-bottom: 0; }
  .rec-icon { width: 2.5rem; height: 2.5rem; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: var(--global-theme-color); background: color-mix(in srgb, var(--global-theme-color) 12%, transparent); }
  .rec-title { font-weight: 500; line-height: 1.35; }
  .rec-meta { font-size: 0.875rem; color: var(--global-text-color-light); margin-top: 0.15rem; }
  .rec-year { font-size: 0.85rem; font-weight: 500; white-space: nowrap; color: var(--global-text-color-light); padding-top: 0.1rem; }
  .rec-links { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 0.5rem; }
  .rec-link { font-size: 0.75rem; padding: 0.15rem 0.6rem; border: 1px solid var(--global-theme-color); border-radius: 1rem; color: var(--global-theme-color); text-decoration: none !important; transition: background 0.2s, color 0.2s; }
  .rec-link i { font-size: 0.6rem; margin-left: 0.15rem; }
  .rec-link:hover { background: var(--global-theme-color); color: var(--global-hover-text-color); }

  /* ---- certificate cards ---- */
  .rec-heading { margin-top: 1rem; margin-bottom: 1rem; }
  .rec-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 1.25rem; margin-bottom: 2.5rem; }
  .rec-card { display: flex; flex-direction: column; border-radius: 0.5rem; overflow: hidden; background: var(--global-card-bg-color); box-shadow: 0 2px 5px #00000029, 0 2px 10px #0000001f; color: var(--global-text-color) !important; text-decoration: none !important; transition: transform 0.2s, box-shadow 0.2s; }
  .rec-card:hover { transform: translateY(-3px); box-shadow: 0 6px 16px #00000033; }
  .rec-thumb { aspect-ratio: 4 / 3; background: #fff; display: flex; align-items: center; justify-content: center; border-bottom: 1px solid var(--global-divider-color); }
  .rec-thumb img { width: 100%; height: 100%; object-fit: contain; }
  .rec-card-body { padding: 0.75rem 0.9rem 0.9rem; }
  .rec-card .rec-title { font-size: 0.95rem; }
  .rec-card .rec-meta { font-size: 0.8rem; }

  @media (max-width: 576px) {
    .rec-award { grid-template-columns: 2.25rem 1fr; }
    .rec-year { grid-column: 2; padding-top: 0; }
    .rec-icon { width: 2.1rem; height: 2.1rem; font-size: 0.85rem; }
  }
</style>
