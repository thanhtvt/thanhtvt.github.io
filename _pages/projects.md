---
layout: page
title: Projects
permalink: /projects/
description: Interactive project webpages, papers, and code for my research.
nav: true
nav_order: 2
---

<!-- pages/projects.md -->
<div class="projects project-showcase-list">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  {% for project in sorted_projects %}
    {% include project_showcase.liquid %}
  {% endfor %}
</div>
