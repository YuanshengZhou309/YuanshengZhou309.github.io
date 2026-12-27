---
title: "Curriculum vitae"
permalink: /cv/
excerpt: "Yuansheng Zhou’s education, research, engineering projects, technical skills, publications and awards. One-page CV available as a PDF."
redirect_from:
  - /resume
---

<p class="cv-line"><strong>Yuansheng Zhou</strong> · {{ site.author.location }} · <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a></p>
<div class="actions">
  <a class="primary" href="{{ '/files/yuansheng-zhou-cv.pdf' | relative_url }}" download>Download CV <span>PDF · 1 page</span></a>
  <a href="{{ '/files/yuansheng-zhou-cv.pdf' | relative_url }}">View PDF</a>
  <a href="{{ '/files/yuansheng-zhou-cv.tex' | relative_url }}" download>Extended CV (LaTeX)</a>
</div>

## Education

{% include education.md %}

At DTU, I studied linear control, networked embedded systems and robot safety. My exchange at EPFL focused on biomedical signals and medical image processing. I graduated from Zhejiang Normal University with an average of 88/100, placing in the top three of my cohort.

## Selected research and engineering projects

{% assign projects = site.portfolio | sort: 'order' %}
{% for project in projects %}
<div class="cv-entry">
  <h3><a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a></h3>
  <p class="meta">{{ project.context | escape }} <span>·</span> {{ project.period }}</p>
  <p>{{ project.summary | default: project.excerpt }}</p>
</div>
{% endfor %}

## Publication

{% for publication in site.publications %}
{% include publication-citation.html publication=publication %}
{% endfor %}

## Technical skills

- **Programming and data analysis** — Python, C/C++, scikit-learn, classification, regression and experimental design
- **Signal processing** — acoustic features, time-frequency analysis, EEG and EMG processing, sensor fusion
- **Automation** — Siemens TIA Portal, PLC ladder logic, HMI development, SICK machine vision, UR3e, FANUC, Mitsubishi GX Works2 and servo control
- **Mechanical design** — SolidWorks, AutoCAD, Siemens NX, ANSYS and 3D printing

## Honors

- President’s Special Award, Zhejiang Normal University (2023)
- Scholarship for Outstanding Students (2020 and 2022)
- Second Prize, Metallographic Skills Competition, Zhejiang Normal University (2021)

## Languages

Mandarin (native), English (both degrees taught in English) and Danish (Danskuddannelse 3, Module 2).
