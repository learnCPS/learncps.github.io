---
layout: about
title: Home
permalink: /

news: false  # the full news list is off here; the home page shows the latest items in its own section below
latest_posts: false  # includes a list of the newest posts
selected_papers: false # includes a list of papers marked as "selected={true}"
social: false  # includes social icons
---

<section class="home-hero">
  <div class="home-hero-inner">
    <p class="home-kicker">TU Wien &middot; Faculty of Informatics</p>
    <h1 class="home-title">Learning for <span class="nowrap">Cyber-Physical</span> Systems</h1>
    <p class="home-subtitle">Led by <a href="{{ '/people/' | relative_url }}">Asst. Prof. Christos Mavridis</a></p>
    <p class="home-mission">
      We develop mathematical tools and computational algorithms to analyze adaptation and learning in complex and dynamic Cyber-Physical-Human Systems towards <strong>safe, robust, efficient, and interpretable autonomy</strong>.
    </p>
    <div class="home-actions">
      <a class="lcps-btn lcps-btn-light" href="{{ '/research/' | relative_url }}">Our research <i class="fa-solid fa-arrow-right"></i></a>
      <a class="lcps-btn lcps-btn-ghost" href="{{ '/join/' | relative_url }}">Join us</a>
    </div>
  </div>
  <aside class="home-hero-card" aria-label="Disciplines">
    <ul class="home-disciplines">
      <li style="--c: #9A6B8E"><i class="fa-solid fa-sliders"></i><span><strong>Control</strong>Dynamics, feedback, stability</span></li>
      <li style="--c: #5B4FC4"><i class="fa-solid fa-bullseye"></i><span><strong>Optimization</strong>Analysis, numerics, probability</span></li>
      <li style="--c: #3B6EA8"><i class="fa-solid fa-brain"></i><span><strong>Learning</strong>Information, statistics, neuroscience</span></li>
    </ul>
    <img class="home-tu" src="{{ '/assets/img/tuwien-informatics-white-transparent.png' | relative_url }}" alt="TU Wien Informatics">
  </aside>
  <div class="home-crumbs">
    <a href="https://informatics.tuwien.ac.at/orgs/e191-01/" target="_blank" rel="noopener">Cyber-Physical Systems Research Unit</a>
    <a href="https://informatics.tuwien.ac.at/orgs/e191/" target="_blank" rel="noopener">Institute of Computer Engineering</a>
    <a href="https://informatics.tuwien.ac.at/" target="_blank" rel="noopener">Faculty of Informatics</a>
    <a href="https://www.tuwien.at/en/" target="_blank" rel="noopener">TU Wien</a>
  </div>
</section>
<!-- 
<figure class="pi-message">
  <blockquote>We bring together learning, optimization, and control theory to study and develop intelligent and interacting Cyber-Physical-Human Systems.</blockquote>
  <figcaption>
    <a href="{{ '/people/' | relative_url }}" class="pi-message-photo">
      <img src="{{ '/assets/img/profile_pic.png' | relative_url }}" alt="Christos Mavridis" class="rounded-circle z-depth-1">
    </a>
    <span class="pi-message-signature">
      <a href="{{ '/people/' | relative_url }}">Asst. Prof. Christos Mavridis</a>
      <span class="pi-message-role">Principal Investigator, <span class="learncps-wordmark"><span class="learn">Learn</span><span class="cps">CPS</span></span> lab</span>
    </span>
  </figcaption>
</figure> -->



<section class="home-news">
  <div class="home-section-head">
    <h2>News</h2>
  </div>
  {% include news_list.liquid visible=5 %}
</section>

<nav class="home-explore" aria-label="Explore LearnCPS">
  <div class="home-explore-links">
    <a href="{{ '/research/' | relative_url }}"><i class="fa-solid fa-diagram-project"></i>Research</a>
    <a href="{{ '/publications/' | relative_url }}"><i class="fa-solid fa-book-open"></i>Publications</a>
    <a href="{{ '/people/' | relative_url }}"><i class="fa-solid fa-users"></i>People</a>
    <a href="{{ '/join/' | relative_url }}"><i class="fa-solid fa-user-plus"></i>Join Us</a>
  </div>
</nav>




