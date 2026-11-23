---
layout: page
title: Research
stitle: Research
permalink: /research/
description: Learning for Cyber-Physical-Human Systems 
nav: true
nav_order: 1
---

{% assign r = site.data.research %}

<div class="lcps-research">

<div class="lcps-mission">
  <p>We develop mathematical tools and computational algorithms to analyze the process of adaptation and learning in complex and dynamic Cyber-Physical-Human Systems, enabling <strong>safe, robust, efficient, adaptive and interpretable autonomy</strong>.</p>
  <div class="lcps-loop" aria-hidden="true">
    <span>Dynamical Systems</span>
    <i class="fa-solid fa-arrows-rotate"></i>
    <span>Recursive Algorithms</span>
  </div>
</div>

<section class="lcps-glance" id="glance">
  <h2 class="lcps-section">At a Glance</h2>
  <p class="lcps-lead">From foundational problems to real-life applications in cyber-physical-human systems. </p>
  <div class="lcps-glance-grid">
    <figure class="lcps-figure">
      <img src="{{ '/assets/img/learnCPS-landscape.png' | relative_url }}" alt="The LearnCPS research landscape: disciplines, foundations, research directions and applications" loading="lazy" data-zoomable>
      <figcaption>Disciplines, foundations, research directions, applications.</figcaption>
    </figure>
    <figure class="lcps-figure">
      <img src="{{ '/assets/img/learnCPS-network.png' | relative_url }}" alt="LearnCPS as a layered network: disciplines, foundations, research directions and applications" loading="lazy" data-zoomable>
      <figcaption>Interconnection as a graph.</figcaption>
    </figure>
  </div>
</section>

<div class="lcps-more-actions">
  <button type="button" class="lcps-btn lcps-btn-primary lcps-more-toggle" aria-expanded="true" aria-controls="program">
    <span class="lcps-more-open">Read the full description</span>
    <span class="lcps-more-close">Show less</span>
    <i class="fa-solid fa-chevron-down"></i>
  </button>
  <a class="lcps-btn lcps-btn-outline" href="{{ '/assets/pdf/lab/LearnCPS-description.pdf' | relative_url }}" target="_blank" rel="noopener">
    <i class="fa-solid fa-file-pdf"></i> Download (PDF)
  </a>
</div>

<div id="program" class="lcps-program">

<nav class="lcps-toc" aria-label="On this page">
  <a href="#disciplines">Disciplines</a>
  <a href="#foundations">Foundations</a>
  <a href="#directions">Research Directions</a>
  <a href="#applications">Applications</a>
</nav>

<h2 id="disciplines" class="lcps-section">Disciplines</h2>
<div class="lcps-grid lcps-grid-3">
  {% for d in r.disciplines %}
  <div class="lcps-card" style="--c: {{ d.color }}">
    <h4><i class="fa-solid {{ d.icon }}"></i>{{ d.title }}</h4>
    <p>{{ d.text }}</p>
  </div>
  {% endfor %}
</div>

<h2 id="foundations" class="lcps-section">Foundations</h2>
<p class="lcps-lead">Our research directions rest on eight foundational problems in optimization and learning theory, grouped by the class of systems they address and each approached from the dynamical-systems viewpoint.</p>
{% for g in r.foundations %}
<h3 class="lcps-group" style="--c: {{ g.color }}">{{ g.group }}</h3>
<div class="lcps-grid lcps-grid-2">
  {% for it in g.items %}
  <div class="lcps-card" style="--c: {{ g.color }}">
    <h4><i class="fa-solid {{ it.icon }}"></i>{{ it.title }}</h4>
    <p>{{ it.text }}</p>
  </div>
  {% endfor %}
</div>
{% endfor %}

<h2 id="directions" class="lcps-section">Research Directions</h2>
<p class="lcps-lead">We organize our research by the question it addresses: how systems <em>learn from interaction</em>, which <em>models</em> they learn, which <em>guarantees</em> learning must provide, and how learning operates <em>across scales</em>, from embedded devices to networks and swarms.</p>
{% for g in r.directions %}
<h3 class="lcps-group" style="--c: {{ g.color }}">{{ g.group }}</h3>
<div class="lcps-grid {% if g.items.size == 3 %}lcps-grid-3{% else %}lcps-grid-2{% endif %}">
  {% for it in g.items %}
  <div class="lcps-card" style="--c: {{ g.color }}">
    <h4><i class="fa-solid {{ it.icon }}"></i>{{ it.title }}</h4>
    <p>{{ it.text }}</p>
    {% if it.tags %}<div class="lcps-tags">{% for t in it.tags %}<span>{{ t }}</span>{% endfor %}</div>{% endif %}
  </div>
  {% endfor %}
</div>
{% endfor %}

<h2 id="applications" class="lcps-section">Applications</h2>
<p class="lcps-lead">Our methods target cyber-physical-human systems in four domains.</p>
<div class="lcps-grid lcps-grid-2">
  {% for a in r.applications %}
  <div class="lcps-card lcps-card-app" style="--c: #C47A1E">
    <h4><i class="fa-solid {{ a.icon }}"></i>{{ a.title }}</h4>
    <p>{{ a.text }}</p>
  </div>
  {% endfor %}
</div>

</div>

<script>
  // Collapse the detailed research program; it opens from the button, or
  // directly when the address points to one of its sections (e.g. #foundations).
  (function () {
    var program = document.getElementById("program");
    var button = document.querySelector(".lcps-more-toggle");
    if (!program || !button) return;
    function set(open) {
      program.classList.toggle("is-collapsed", !open);
      button.setAttribute("aria-expanded", open ? "true" : "false");
    }
    function hashTarget() {
      var id = decodeURIComponent(location.hash.slice(1));
      var target = id && document.getElementById(id);
      return target && program.contains(target) ? target : null;
    }
    // On load, stay open for a link like /research/#foundations and let the
    // browser jump there itself; otherwise start collapsed.
    set(!!hashTarget());
    // In-page link to a section inside the collapsed block: open, then scroll.
    window.addEventListener("hashchange", function () {
      var target = hashTarget();
      if (target) {
        set(true);
        target.scrollIntoView();
      }
    });
    button.addEventListener("click", function () {
      var open = program.classList.contains("is-collapsed");
      set(open);
      if (open) program.scrollIntoView({ behavior: "smooth", block: "start" });
    });
  })();
</script>

<!-- <div class="lcps-cta">
  <div>
    <strong>Join us &amp; collaborate</strong>
    <span>We are looking for students and researchers who want to work at the intersection of control, optimization and learning.</span>
  </div>
  <a class="lcps-btn lcps-btn-light" href="{{ '/join/' | relative_url }}">Open positions <i class="fa-solid fa-arrow-right"></i></a>
</div> -->

</div>
