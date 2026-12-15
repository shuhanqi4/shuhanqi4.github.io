---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 1
description: Curriculum vitae
---

<div class="cv">
<div class="card mt-3 p-3">
<h3 class="card-title font-weight-medium">Education</h3>
<div markdown="1">

**Integrated Master’s in Experimental Psychology**  
Pembroke College, University of Oxford · 2023–2027  
Predicted First Class

Relevant courses: Cognition, Computational Neuroscience, Neuronetworks, Behavioural Neuroscience, Neuroanatomy, Linguistic Relativity, Social Psychology, Experimental Methods and Statistics.

</div>
</div>
<div class="card mt-3 p-3">
<h3 class="card-title font-weight-medium">Honours & Awards</h3>
<div markdown="1">

- [Best Library Dissertation in Final Honour School of Experimental Psychology]({{ '/projects/' | relative_url }}#culture-theory-of-mind) (2026)
- Pembroke College Academic Scholar (2024, 2025, 2026)
- Rokos Internship Award (2026)
- Pembroke Art Travel Fund (2025)

</div>
</div>
{% assign categories = "Independent Research|Research Experience" | split: "|" %}
{% for category in categories %}
<div class="card mt-3 p-3">
<h3 class="card-title font-weight-medium">{{ category }}</h3>
<ul class="card-text font-weight-light list-group list-group-flush">
{% assign items = site.data.research | where: "category", category %}
{% for item in items %}
<li class="list-group-item px-0">
<div class="row">
<div class="col-md-3 mb-2"><span class="badge font-weight-bold danger-color-dark" style="background:var(--global-theme-color);color:var(--global-card-bg-color);white-space:normal">{{ item.date }}</span></div>
<div class="col-md-9">
<h6 class="title font-weight-bold"><a href="{{ '/projects/' | relative_url }}#{{ item.url | remove_first: '/projects/' | remove: '/'  }}">{{ item.title }}</a></h6>
<h6 class="font-italic">{{ item.role }}</h6>
<h6>{{ item.lab }}</h6>
{% if item.supervisor != empty %}<p class="small mb-1">Supervisor: {{ item.supervisor }}</p>{% endif %}
<p class="mb-1">{{ item.summary }}</p>
</div></div></li>
{% endfor %}
</ul></div>
{% endfor %}
<div class="card mt-3 p-3">
<h3 class="card-title font-weight-medium">Leadership & Activities</h3>
<div markdown="1">

- **Conference Chair, UK Undergraduate Psychology Association** (Sep 2025 – Apr 2026): Organised a two-day online conference with speakers across 15 UK institutions, five keynote talks, two workshops and over 25 student presentations.
- **Vice-Chancellor’s Colloquium on AI** (Jan – Mar 2026): Built an AI-powered app interface to increase engagement in university-wide events.
- **Panel Director, Oxford China Forum** (Jan 2024 – Feb 2025): Co-directed panels on AI, psychology and mental health, and on new energy and autonomous driving.
- **Freshers’ President, Pembroke College JCR** (Jun 2024 – Jun 2025): Led an eight-day programme for 120 freshers.
- **Religious and Ethnic Minorities Representative, Pembroke College JCR** (Jun 2024 – Jun 2025): Organised cultural events and represented students in meetings with the college board.

</div>
</div>
<div class="card mt-3 p-3">
<h3 class="card-title font-weight-medium">Technical Skills</h3>
<div markdown="1">

- **Data analysis and modelling:** Python, R, NVivo, PDP Tool
- **Experimental programming:** jsPsych, PCIbex
- **Neuroimaging:** Basic MRI, fMRI and DTI

</div>
</div>
<div class="card mt-3 p-3">
<h3 class="card-title font-weight-medium">Languages</h3>
<div markdown="1">

English and Chinese (bilingual); Spanish (beginner).

</div>
</div>
<div class="card mt-3 p-3">
<h3 class="card-title font-weight-medium">Interests</h3>
<div markdown="1">

Pembroke College W4 rowing team;
President, Ocarina and drums with the Oxford Chinese Orchestra;
Photography: https://www.instagram.com/shuhans_cam/ 

</div>
</div>
</div>
