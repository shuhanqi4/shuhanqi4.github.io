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
{% assign items = site.data.research | where: "category", category %}
{% for item in items %}
<article class="card mb-3" id="{{ item.url | remove_first: '/projects/' | remove: '/'  }}" style="scroll-margin-top: 100px;">
<div class="card-body p-3">
<h5 class="card-title mb-1">{{ item.title }}</h5>
<p class="small text-muted mb-2">{{ item.role }} · {{ item.date }}<br>{{ item.lab }}{% if item.supervisor != empty %}<br>Supervisor: {{ item.supervisor }}{% endif %}</p>
<p class="card-text mb-0">{{ item.summary }}</p>
</div></article>
{% endfor %}
{% endfor %}
