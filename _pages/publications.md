---
layout: page
permalink: /publications/
title: Publications
stitle: Publications
description: Peer-reviewed journal and conference papers, book chapters and patents.
jyears: [2026,2025,2024,2023]
cyears: [2026,2025,2024,2023,2022,2021,2020,2019,2018]
byears: [2025]
pyears: [2019]
nav: true
nav_order: 2
---

<div class="lcps-research lcps-pubs">

<nav class="lcps-toc" aria-label="On this page">
  <a href="#journals">Journals</a>
  <a href="#conferences">Conferences</a>
  <a href="#books">Book Chapters</a>
  <a href="#patents">Patents</a>
</nav>

<h2 id="journals" class="lcps-section">Journal Publications</h2>
<div class="publications">
{%- for y in page.jyears %}
  {% bibliography -f journals -q @*[year={{y}}]* %}
{% endfor %}
</div>

<h2 id="conferences" class="lcps-section">Conference Publications</h2>
<div class="publications">
{%- for y in page.cyears %}
  {% bibliography -f conferences -q @*[year={{y}}]* %}
{% endfor %}
</div>

<h2 id="books" class="lcps-section">Book Chapters</h2>
<div class="publications">
{%- for y in page.byears %}
  {% bibliography -f books -q @*[year={{y}}]* %}
{% endfor %}
</div>

<h2 id="patents" class="lcps-section">Patents</h2>
<div class="publications">
{%- for y in page.pyears %}
  {% bibliography -f patents -q @*[year={{y}}]* %}
{% endfor %}
</div>

</div>
