---
layout: page
title: Blog
permalink: /blog/
---

<ul class="post-list">
  {% for post in site.posts %}
    <li class="post-item">
      <a href="{{ post.url | relative_url }}">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y &middot; %b %-d" }}</time>
        <span class="post-item-title">{{ post.title }}</span>
      </a>
    </li>
  {% endfor %}
</ul>
