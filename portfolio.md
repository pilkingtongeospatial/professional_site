---
layout: default
title: Portfolio
permalink: /portfolio/
---

## Recent Projects

<ul class="portfolio-grid">
  <li class="portfolio-card portfolio-card--featured">
    <a class="card-preview" href="{{ '/portfolio/voter-map/' | relative_url }}" aria-label="Voter Map project">
      <img src="{{ '/assets/images/voter-map-preview.jpg' | relative_url }}" alt="Screenshot of the Voter Map showing US states colored by 2024 presidential result" loading="lazy">
    </a>
    <div class="card-body">
    <h3><a href="{{ '/portfolio/voter-map/' | relative_url }}">Voter Map</a></h3>
    <p>An interactive map linking each state and congressional district to voter registration and representative contacts, with the design doc behind it.</p>
    </div>
  </li>
</ul>

## Projects Archive

<p class="section-note">These are the projects I worked on when I first got started. I keep them here as a reminder of how far I have come.</p>

<ul class="portfolio-grid">
{% for item in site.portfolio %}
  <li class="portfolio-card">
    <h3><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h3>
    <p>{{ item.summary }}</p>
  </li>
{% endfor %}
</ul>
