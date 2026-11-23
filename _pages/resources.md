---
layout: page
permalink: /resources/
title: Resources
stitle: Resources
description: Tools, software and reading material from LearnCPS.
nav: true
nav_order: 7
---

{% assign tabs = site.data.resources %}

<div class="lcps-research lcps-resources">

<nav class="res-tabs" role="tablist" aria-label="Resource categories">
  {% for t in tabs %}
  <a href="#{{ t.id }}" class="res-tab{% if forloop.first %} active{% endif %}" role="tab" data-tab="{{ t.id }}" aria-selected="{% if forloop.first %}true{% else %}false{% endif %}"><i class="fa-solid {{ t.icon }}"></i>{{ t.title }}</a>
  {% endfor %}
</nav>

{% for t in tabs %}
<section id="{{ t.id }}" class="res-panel" role="tabpanel" data-panel="{{ t.id }}">
  <h2 class="res-panel-title">{{ t.title }}</h2>
  {% if t.groups.size == 0 %}
    <p class="openings-empty"><i class="fa-regular fa-clock"></i> {{ t.empty }}</p>
  {% endif %}
  {% for g in t.groups %}
    <h3 class="res-group">{{ g.title }}</h3>
    <div class="res-list">
      {% for it in g.items %}
        {% if it.url contains '://' %}{% assign res_url = it.url %}{% assign res_ext = true %}{% else %}{% assign res_url = it.url | relative_url %}{% assign res_ext = false %}{% endif %}
        <article class="res-card">
          <i class="fa-solid {{ it.icon | default: 'fa-link' }} res-icon"></i>
          <div class="res-body">
            {% assign res_pdf = false %}{% if it.url contains '.pdf' %}{% assign res_pdf = true %}{% endif %}
            <h4 class="res-title">
              <a href="{{ res_url }}"{% if res_ext or res_pdf %} target="_blank" rel="noopener"{% endif %}>{{ it.title }}</a>
              {% if res_pdf %}<i class="fa-solid fa-file-pdf res-ext"></i>{% elsif res_ext %}<i class="fa-solid fa-arrow-up-right-from-square res-ext"></i>{% endif %}
            </h4>
            {% if it.by %}<p class="res-by">By {{ it.by }}</p>{% endif %}
            {% if it.description %}<p class="res-desc">{{ it.description }}</p>{% endif %}
            {% if it.code or it.links %}
              <div class="res-extra">
                {% if it.code %}<code class="res-code">{{ it.code }}</code>{% endif %}
                {% for l in it.links %}<a class="opening-link" href="{{ l.url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-lines"></i> {{ l.label }}</a>{% endfor %}
              </div>
            {% endif %}
          </div>
        </article>
      {% endfor %}
    </div>
  {% endfor %}
  {% if t.id == 'misc' %}
  <p class="site-credits">
    Built with <a href="https://jekyllrb.com/" target="_blank" rel="noopener">Jekyll</a>
    and <a href="https://github.com/alshedivat/al-folio" target="_blank" rel="noopener">al-folio</a>
    &middot; Hosted by <a href="https://pages.github.com/" target="_blank" rel="noopener">GitHub Pages</a>
    &middot; Last updated {{ 'now' | date: '%B %-d, %Y' }}
  </p>
  {% endif %}
</section>
{% endfor %}

</div>

<script>
  // Resource tabs: show one category at a time; the address (#tools, #software, #misc)
  // selects the tab, so tabs can be linked to. Without JavaScript all categories show.
  (function () {
    var tabs = document.querySelectorAll(".res-tab");
    var panels = document.querySelectorAll(".res-panel");
    if (!tabs.length) return;
    document.querySelector(".lcps-resources").classList.add("res-js");
    function show(id) {
      var found = false;
      tabs.forEach(function (t) {
        var on = t.dataset.tab === id;
        found = found || on;
        t.classList.toggle("active", on);
        t.setAttribute("aria-selected", on ? "true" : "false");
      });
      if (!found) return show(tabs[0].dataset.tab);
      panels.forEach(function (p) {
        p.hidden = p.dataset.panel !== id;
      });
    }
    tabs.forEach(function (t) {
      t.addEventListener("click", function (e) {
        e.preventDefault();
        show(t.dataset.tab);
        history.replaceState(null, "", "#" + t.dataset.tab);
      });
    });
    show(location.hash.slice(1));
    window.addEventListener("hashchange", function () {
      show(location.hash.slice(1));
    });
  })();
</script>
