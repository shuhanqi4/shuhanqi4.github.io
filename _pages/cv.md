---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 1
description: Curriculum vitae
---

## Education

**Integrated Master’s in Experimental Psychology**  
Pembroke College, University of Oxford · 2023–2027  
Predicted First Class

Relevant courses: Cognition, Computational Neuroscience, Neuronetworks, Behavioural Neuroscience, Neuroanatomy, Linguistic Relativity, Social Psychology, Experimental Methods and Statistics.

## Honours & Awards

- [Best Library Dissertation]({{ '/projects/culture-theory-of-mind/' | relative_url }}) (2026)
- Pembroke College Academic Scholar (2024, 2025, 2026)
- Rokos Internship Award (2026)
- Pembroke Art Travel Fund (2025)

{% assign categories = "Independent Research|Research Experience" | split: "|" %}
{% for category in categories %}
<h2 class="mt-4">{{ category }}</h2>
{% assign items = site.data.research | where: "category", category %}
{% for item in items %}
<div class="row mb-4 mt-3">
<div class="col-md-3"><small>{{ item.date }}</small></div>
<div class="col-md-9">
<h5><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h5>
<strong>{{ item.role }}</strong><br>
{{ item.lab }}<br>
{% if item.supervisor != empty %}<small>Supervisor: {{ item.supervisor }}</small><br>{% endif %}
<p class="mt-2">{{ item.summary }}</p>
</div></div>
{% endfor %}
{% endfor %}

## Leadership & Activities

- **Conference Chair, UK Undergraduate Psychology Association** (Sep 2025 – Apr 2026): Organised a two-day online conference with speakers across 15 UK institutions, five keynote talks, two workshops and over 25 student presentations.
- **Vice-Chancellor’s Colloquium on AI** (Jan – Mar 2026): Built an AI-powered app interface to increase engagement in university-wide events.
- **Panel Director, Oxford China Forum** (Jan 2024 – Feb 2025): Co-directed panels on AI, psychology and mental health, and on new energy and autonomous driving.
- **Freshers’ President, Pembroke College JCR** (Jun 2024 – Jun 2025): Led an eight-day programme for 120 freshers.
- **Religious and Ethnic Minorities Representative, Pembroke College JCR** (Jun 2024 – Jun 2025): Organised cultural events and represented students in meetings with the college board.

## Technical Skills

- **Data analysis and modelling:** Python, R, NVivo, PDP Tool
- **Experimental programming:** jsPsych, PCIbex
- **Neuroimaging:** Basic MRI, fMRI and DTI

## Languages

English and Chinese (bilingual); Spanish (beginner).

## Interests

Pembroke College W4 rowing; ocarina and drums with the Oxford Chinese Orchestra.
