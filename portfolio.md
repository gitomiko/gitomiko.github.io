---
layout: page
title: Portfolio
permalink: /portfolio/
---

Selected work — with images, video, and write-ups. Click any project for the full story.

<ul class="work-grid">
  {% assign projects = site.projects | sort: 'date' | reverse %}
  {% for p in projects %}
    <li class="work-card">
      <a href="{{ p.url | relative_url }}">
        {% if p.thumbnail %}<span class="work-thumb"><img src="{{ p.thumbnail | relative_url }}" alt="{{ p.title }}" loading="lazy"></span>{% endif %}
        <span class="work-title">{{ p.title }}</span>
        {% if p.summary %}<span class="work-summary">{{ p.summary }}</span>{% endif %}
      </a>
    </li>
  {% endfor %}
</ul>
