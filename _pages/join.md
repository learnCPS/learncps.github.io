---
layout: page
title: Join Us
stitle: Join Us
permalink: /join/
description: PhD positions and MSc and BSc theses at LearnCPS, TU Wien.
nav: true
nav_order: 5
---

{% assign o = site.data.openings %}

<div class="lcps-research lcps-join">

<div class="lcps-mission">
  <p>We are looking for motivated students and researchers who want to work at the intersection of <strong>control, optimization and learning</strong>, with applications to robotics, physical AI, and cyber-physical-human systems.</p>
</div>

<nav class="lcps-toc" aria-label="On this page">
  <a href="#phd">PhD Openings</a>
  <a href="#msc">MSc Theses</a>
  <a href="#bsc">BSc Theses</a>
  <a href="#contact">Contact</a>
</nav>

<h2 id="phd" class="lcps-section">PhD Openings</h2>
{% include openings_list.liquid items=o.phd empty="No open PhD positions at the moment. Excellent candidates are always welcome to get in touch." %}

<h2 id="msc" class="lcps-section">MSc Theses</h2>
{% include openings_list.liquid items=o.msc empty="No MSc topics listed at the moment. Get in touch to discuss a topic of your own." %}

<h2 id="bsc" class="lcps-section">BSc Theses</h2>
{% include openings_list.liquid items=o.bsc empty="No BSc topics listed at the moment. Get in touch to discuss a topic of your own." %}

<h2 id="contact" class="lcps-section">Contact</h2>
<div class="apply-card">
  <p>Send us an email with the subject <span class="apply-subject">Interest in joining LearnCPS</span> and include:</p>
  <ul class="apply-list">
    <li><i class="fa-solid fa-bullseye"></i><span>the opening or thesis you are interested in (if any)</span></li>
    <li><i class="fa-solid fa-graduation-cap"></i><span>your research background and experience</span></li>
    <li><i class="fa-solid fa-lightbulb"></i><span>your research interests and how they connect to publications from our lab that you liked (see <a href="{{ '/publications/' | relative_url }}">Publications</a>)</span></li>
    <li><i class="fa-solid fa-file-lines"></i><span>your CV, with a complete list of publications (if applicable)</span></li>
  </ul>
  <div class="contact-address">
    <i class="fa-solid fa-location-dot contact-icon"></i>
    <address>
      <strong>LearnCPS</strong> &middot; Cyber-Physical Systems Research Unit<br>
      Institute of Computer Engineering, Faculty of Informatics, TU Wien<br>
      Treitlstraße 3/E191-01, 1040 Vienna, Austria<br>
      <a class="contact-phone" href="tel:+43158801740061"><i class="fa-solid fa-phone"></i> +43 1 58801 740061</a><br>
      <span class="contact-phone"><i class="fa-solid fa-envelope"></i> christos.mavridis [at] tuwien.ac.at</span>
    </address>
  </div>
</div>

</div>
