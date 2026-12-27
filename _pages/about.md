---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="about">
  <p>I’m a PhD student in the Department of Mathematics at <a href="https://www.math.hkust.edu.hk/">HKUST</a>, advised by <a href="https://sites.google.com/site/eeyangc/">Prof.&nbsp;Can&nbsp;Yang</a>.</p>
  <p>I study how robots can turn predictions about the world into actions. My work focuses on efficient inference for world action models and vision-language-action models in robotic manipulation.</p>
  <p>I also use flow matching and optimal transport to study how cell populations evolve.</p>

  <h2>Selected Research</h2>
  {% assign featured = site.publications | where_exp: "paper", "paper.featured_order" | sort: "featured_order" %}
  {% for paper in featured %}
    <div class="feature">
      <a class="feature-title" href="{{ paper.redirect_to | escape }}">{{ paper.title | split: ": " | first | escape }}</a>
      <small>{{ paper.highlight | escape }}<i>{{ paper.venue | escape }}{% if paper.status %} · {{ paper.status | escape }}{% endif %}</i></small>
    </div>
  {% endfor %}
  <a class="all-publications" href="{{ '/publications/' | relative_url }}">All publications&nbsp;→</a>

  <h2>Writing</h2>
  <div class="feature">
    <a class="feature-title" href="{{ '/year-archive/' | relative_url }}">Flow Matching × Single-Cell Dynamics</a>
    <small>Five reading notes in Chinese · <a href="{% post_url 2025-10-07-blog-post-15 %}">Read Part 1&nbsp;→</a></small>
  </div>
</div>
