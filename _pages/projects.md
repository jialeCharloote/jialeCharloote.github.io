---
layout: page
title: Projects
permalink: /projects/
description: Research, data science, and applied AI in practice.
nav: true
nav_order: 3
---

<div class="project-page-intro">
  <p>My projects span economic and empirical research, machine learning, applied AI tools, and research communication. They show how I frame questions, work with data, test ideas, and explain results. Explore the methods, working applications, and written outputs below.</p>
</div>

<div class="projects">
{% assign categories = "applied-ai,work,concepts" | split: "," %}
{% for category in categories %}
  {% case category %}
    {% when "applied-ai" %}
      <h2 class="category" id="applied-ai">Built projects</h2>
      <p class="category-description">Personal applications, open-source adaptations, and collaborative ML work.</p>
    {% when "work" %}
      <h2 class="category" id="work">Research &amp; analysis</h2>
      <p class="category-description">Academic projects in geospatial data, financial text, and economic research.</p>
    {% when "concepts" %}
      <h2 class="category" id="concepts">Design explorations</h2>
      <p class="category-description">Proposed workflows for public or synthetic data. These are design notes, not implemented demos.</p>
  {% endcase %}
  {% assign sorted_projects = site.projects | where: "category", category | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
  </div>
{% endfor %}
</div>
