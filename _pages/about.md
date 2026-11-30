---
layout: about
title: about
permalink: /
subtitle: Ph.D. Candidate @ McGill University

profile:
  align: right
  image: pro_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <div class="about-sidebar">
      <p class="about-location"><i class="fa-solid fa-location-dot"></i> Montréal, Québec, Canada</p>
      <p class="about-group">Research affiliations</p>
      <ul class="about-affiliations">
        <li><i class="fa-sharp-duotone fa-light fa-leafy-green"></i> <a href="https://www.mcgill.ca/bioeng/faculty-and-staff/academic-staff/mark-lefsrud">Biomass Production Lab</a></li>
        <li><i class="fa-sharp-duotone fa-light fa-aperture"></i> <a href="https://shangpenglab.github.io/#/team">Smart Production Systems Lab</a></li>
        <li class="about-past"><i class="fa-duotone fa-light fa-wave-square"></i> <a href="https://adamchukpa.mcgill.ca/">Precision Ag. and Sensor Systems Lab</a> <span>(past)</span></li>
      </ul>
      <p class="about-group">Industry affiliations</p>
      <ul class="about-affiliations">
        <li><i class="fa-duotone fa-light fa-strawberry"></i> <a href="https://www.fermedhiver.com/">Ferme d'Hiver</a></li>
        <li><i class="fa-duotone fa-light fa-mushroom"></i> <a href="https://www.myconurseries.org/">MycoNurseries</a></li>
        <li><i class="fa-duotone fa-light fa-planet-moon"></i> <a href="https://www.canadensys.com/canadensys-continues-collaborative-international-lunar-agriculture-work/">Canadian Space Agency × Canadensys Aerospace</a></li>
      </ul>
    </div>

# Gallery shown under the bio. Files live in assets/img/slideshow/ (thumbnails in thumbs/).
# Use .mp4 for animations (much smaller than .gif). Captions are optional.
gallery:
  - file: 018.mp4
  - file: 017.mp4
  - file: 016.mp4
  # - file: 001.jpg
  - file: 014.mp4
  - file: 002.jpg
  - file: 003.jpg
  - file: 004.jpg
  - file: 005.jpg
  - file: 006.jpg
  - file: 007.jpg
  - file: 008.jpg
  - file: 009.jpg
  - file: 010.jpg
  - file: 011.mp4

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<!-- Font Awesome Pro kit: needed for the duotone/light affiliation icons -->
<script src="https://kit.fontawesome.com/32bbae1131.js" crossorigin="anonymous"></script>

I'm a researcher and developer with a passion for exploring novel solutions to problems faced in agriculture and global food systems. With projects completed primarily in robotics and precision agriculture, I have extensive experience, in both industry and academia, applying engineering solutions to complex challenges in a variety of food production systems.

Some of my previous projects include optimizing controlled indoor fruit crop production, developing an automated liquid nutrient analyzer for organic fertilizer recipe building, and computer vision for plant health assessment and forecasting.

I am currently a Ph.D. candidate in the Department of Bioresource Engineering at McGill University. My research focuses on applying probabilistic computer vision and sensor fusion techniques to assess plant development and improve crop throughput in controlled environment agriculture.

<h4 class="about-heading">Research interests</h4>

<div class="about-interests">
  <div class="about-interest">
    <h5>Controlled Environment Agriculture</h5>
    <ul>
      <li>Biomass production methods and quality control</li>
      <li>Nutrient pathways &amp; biochemical optimization</li>
      <li>Urban agriculture distribution practices and food equity</li>
    </ul>
  </div>
  <div class="about-interest">
    <h5>Plant Perception</h5>
    <ul>
      <li>Environmental interactions and pattern recognition</li>
      <li>Plant resource management, strategies, and game theory</li>
      <li>Physiological development and morphology</li>
    </ul>
  </div>
  <div class="about-interest">
    <h5>Computer Vision, Sensor Fusion &amp; Robotics</h5>
    <ul>
      <li>Quantitative trait extraction (plant phenotyping)</li>
      <li>Multimodal representation learning</li>
      <li><em>In silico</em> growth simulation and probabilistic modeling</li>
      <li>World models for plant growth and robotic systems</li>
      <li>Control systems and optimization algorithms</li>
    </ul>
  </div>
</div>

{% if page.gallery %}

<h4 class="about-heading ag-heading">Gallery of some of my highlighted works!</h4>

<div class="about-gallery" id="about-gallery">
  <div class="ag-stage">
    {% for item in page.gallery %}
      {% assign src = item.file | prepend: '/assets/img/slideshow/' | relative_url %}
      {% assign ext = item.file | split: '.' | last | downcase %}
      <figure class="ag-slide{% if forloop.first %} is-active{% endif %}" data-index="{{ forloop.index0 }}">
        {% if ext == 'mp4' or ext == 'webm' %}
          <video data-src="{{ src }}" muted playsinline preload="none" aria-label="{{ item.caption | default: 'gallery video' }}"></video>
        {% else %}
          <img data-src="{{ src }}" alt="{{ item.caption | default: 'gallery image' }}">
        {% endif %}
        {% if item.caption %}<figcaption>{{ item.caption }}</figcaption>{% endif %}
      </figure>
    {% endfor %}
    <button class="ag-nav ag-prev" type="button" aria-label="Previous"><i class="fa-solid fa-chevron-left"></i></button>
    <button class="ag-nav ag-next" type="button" aria-label="Next"><i class="fa-solid fa-chevron-right"></i></button>
    <div class="ag-bar">
      <span class="ag-count">1 / {{ page.gallery | size }}</span>
      <button class="ag-play" type="button" aria-label="Pause slideshow"><i class="fa-solid fa-pause"></i></button>
    </div>
  </div>
  <div class="ag-thumbs" role="tablist">
    {% for item in page.gallery %}
      {% assign base = item.file | split: '.' | first %}
      <button class="ag-thumb{% if forloop.first %} is-active{% endif %}" type="button" data-index="{{ forloop.index0 }}" aria-label="Show item {{ forloop.index }}">
        <img src="{{ base | append: '.jpg' | prepend: '/assets/img/slideshow/thumbs/' | relative_url }}" alt="" loading="lazy">
        {% assign ext = item.file | split: '.' | last | downcase %}
        {% if ext == 'mp4' or ext == 'webm' %}<i class="fa-solid fa-play ag-thumb-icon"></i>{% endif %}
      </button>
    {% endfor %}
  </div>
</div>
{% endif %}

<style>
  /* ---- sidebar ---- */
  .about-sidebar { font-family: inherit; font-size: 0.85rem; line-height: 1.5; margin-top: 0.75rem; }
  .about-sidebar p { display: block; margin: 0; }
  .about-sidebar i { width: 1.25em; text-align: center; color: var(--global-theme-color); }
  .about-location { margin-bottom: 0.75rem !important; }
  .about-group { margin-top: 0.6rem !important; font-size: 0.7rem; letter-spacing: 0.06em; text-transform: uppercase; color: var(--global-text-color-light); }
  .about-affiliations { list-style: none; padding: 0; margin: 0.25rem 0 0; }
  .about-affiliations li { margin: 0.2rem 0; }
  .about-past a { opacity: 0.7; }
  .about-past span { font-size: 0.75rem; color: var(--global-text-color-light); }

  /* ---- research interests ---- */
  .about-heading { margin-top: 2rem; }
  .about-heading.ag-heading { clear: both; padding-top: 1rem; }
  .about-interests { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1rem; margin-top: 0.75rem; }
  .about-interest { border-left: 3px solid var(--global-theme-color); padding: 0.25rem 0 0.25rem 0.85rem; }
  .about-interest h5 { font-size: 1rem; font-weight: 500; margin-bottom: 0.4rem; }
  .about-interest ul { margin: 0; padding-left: 1rem; font-size: 0.9rem; }
  .about-interest li { margin: 0.15rem 0; }

  /* ---- gallery ---- */
  .about-gallery { clear: both; margin: 0.75rem 0 2rem; }
  .ag-stage { position: relative; height: min(560px, 65vh); border-radius: 0.5rem; overflow: hidden; background: var(--global-card-bg-color); box-shadow: 0 2px 5px #00000029, 0 2px 10px #0000001f; }
  .ag-slide { position: absolute; inset: 0; margin: 0; display: flex; align-items: center; justify-content: center; opacity: 0; transition: opacity 0.4s ease; pointer-events: none; }
  .ag-slide.is-active { opacity: 1; pointer-events: auto; }
  .ag-slide img, .ag-slide video { max-width: 100%; max-height: 100%; object-fit: contain; display: block; }
  .ag-slide figcaption { position: absolute; bottom: 0; left: 0; right: 0; padding: 0.5rem 1rem; background: #000000a0; color: #fff; font-size: 0.85rem; text-align: center; }
  .ag-nav, .ag-play { border: 0; cursor: pointer; color: #fff; background: #00000066; transition: background 0.2s; }
  .ag-nav:hover, .ag-play:hover { background: #000000b3; }
  .ag-nav { position: absolute; top: 50%; transform: translateY(-50%); width: 2.5rem; height: 2.5rem; border-radius: 50%; }
  .ag-prev { left: 0.75rem; }
  .ag-next { right: 0.75rem; }
  .ag-bar { position: absolute; top: 0.75rem; right: 0.75rem; display: flex; gap: 0.5rem; align-items: center; }
  .ag-count { background: #00000066; color: #fff; font-size: 0.75rem; padding: 0.2rem 0.6rem; border-radius: 1rem; }
  .ag-play { width: 2rem; height: 2rem; border-radius: 50%; font-size: 0.75rem; }
  .ag-thumbs { display: flex; gap: 0.5rem; overflow-x: auto; padding: 0.75rem 0.1rem 0.25rem; scroll-behavior: smooth; }
  .ag-thumb { position: relative; flex: 0 0 auto; padding: 0; border: 2px solid transparent; border-radius: 0.35rem; overflow: hidden; background: none; cursor: pointer; opacity: 0.55; transition: opacity 0.2s, border-color 0.2s; }
  .ag-thumb img { height: 64px; width: auto; display: block; }
  .ag-thumb:hover { opacity: 0.9; }
  .ag-thumb.is-active { opacity: 1; border-color: var(--global-theme-color); }
  .ag-thumb-icon { position: absolute; right: 4px; bottom: 4px; font-size: 0.6rem; color: #fff; background: #00000080; border-radius: 50%; width: 1.1rem; height: 1.1rem; line-height: 1.1rem; text-align: center; }
  @media (max-width: 576px) { .ag-stage { height: 50vh; } .ag-thumb img { height: 48px; } }
</style>

<script>
  (function () {
    const root = document.getElementById("about-gallery");
    if (!root) return;
    const slides = Array.from(root.querySelectorAll(".ag-slide"));
    const thumbs = Array.from(root.querySelectorAll(".ag-thumb"));
    const count = root.querySelector(".ag-count");
    const playBtn = root.querySelector(".ag-play");
    const IMAGE_MS = 6000;
    const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    let index = 0, timer = null, playing = !reduceMotion, hovering = false;

    function load(i) {
      const el = slides[i] && slides[i].querySelector("[data-src]");
      if (el) { el.src = el.dataset.src; el.removeAttribute("data-src"); }
    }
    function media(i) { return slides[i].querySelector("video"); }

    function show(i) {
      const prev = media(index);
      if (prev) prev.pause();
      index = (i + slides.length) % slides.length;
      load(index); load((index + 1) % slides.length);
      slides.forEach((s, k) => s.classList.toggle("is-active", k === index));
      thumbs.forEach((t, k) => t.classList.toggle("is-active", k === index));
      thumbs[index].scrollIntoView({ block: "nearest", inline: "center", behavior: "smooth" });
      count.textContent = (index + 1) + " / " + slides.length;
      schedule();
    }

    function schedule() {
      clearTimeout(timer);
      const v = media(index);
      if (v) {
        v.loop = !playing;
        v.currentTime = 0;
        v.play().catch(() => {});
        return; // videos advance on "ended" while playing
      }
      if (playing && !hovering) timer = setTimeout(() => show(index + 1), IMAGE_MS);
    }

    slides.forEach((s) => {
      const v = s.querySelector("video");
      if (v) v.addEventListener("ended", () => { if (playing) show(index + 1); });
    });

    function setPlaying(p) {
      playing = p;
      playBtn.innerHTML = p ? '<i class="fa-solid fa-pause"></i>' : '<i class="fa-solid fa-play"></i>';
      playBtn.setAttribute("aria-label", p ? "Pause slideshow" : "Play slideshow");
      const v = media(index);
      if (v) v.loop = !p;
      if (!v) schedule();
    }

    root.querySelector(".ag-prev").addEventListener("click", () => show(index - 1));
    root.querySelector(".ag-next").addEventListener("click", () => show(index + 1));
    playBtn.addEventListener("click", () => setPlaying(!playing));
    thumbs.forEach((t) => t.addEventListener("click", () => show(+t.dataset.index)));
    const stage = root.querySelector(".ag-stage");
    stage.addEventListener("mouseenter", () => { hovering = true; if (!media(index)) clearTimeout(timer); });
    stage.addEventListener("mouseleave", () => { hovering = false; if (!media(index)) schedule(); });
    root.addEventListener("keydown", (e) => {
      if (e.key === "ArrowLeft") show(index - 1);
      if (e.key === "ArrowRight") show(index + 1);
    });

    setPlaying(playing);
    show(0);
  })();
</script>
