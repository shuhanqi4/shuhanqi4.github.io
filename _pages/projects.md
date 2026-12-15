---
layout: page
title: Projects
permalink: /projects/
description: Independent research and research experience.
nav: true
nav_order: 2
---

{% assign categories = "Independent Research|Research Experience" | split: "|" %}
{% for category in categories %}
<h2 class="mt-4 mb-3">{{ category }}</h2>
<div class="row row-cols-1 row-cols-md-2">
{% assign items = site.projects | where: "category", category | sort: "importance" %}
{% for project in items %}
<div class="col mb-3">
<a href="{{ project.url | relative_url }}" class="text-decoration-none">
<div class="card h-100 hoverable"><div class="card-body">
<h3 class="card-title">{{ project.title }}</h3>
<p class="card-text">{{ project.description }}</p>
</div></div></a></div>
{% endfor %}
</div>
{% endfor %}
