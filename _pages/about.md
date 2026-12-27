---
permalink: /
title: "Yuansheng Zhou"
wide: true
excerpt: "Yuansheng Zhou, MSc in Autonomous Systems at DTU. Projects in signal processing, machine learning and industrial automation in Denmark and Switzerland."
redirect_from:
  - /about/
  - /about.html
---

<section class="intro" aria-labelledby="name">
  <img class="portrait" src="{{ '/assets/yuansheng-zhou-720.jpg' | relative_url }}" alt="Yuansheng Zhou at a 3D printer at DTU" width="720" height="710" fetchpriority="high">
  <div class="identity">
    <h1 id="name">Yuansheng Zhou</h1>
    <p class="degree">MSc in Autonomous Systems, DTU <span>·</span> <span class="place">{{ site.author.location }}</span></p>
  </div>
  <div class="bio">
    <p>I work on signal processing, machine learning and industrial automation. For my master’s thesis at the Technical University of Denmark, I used tiny microphones inside earbuds to identify people as they listened to music.</p>
    <p>I also worked on a robotic inspection station for pharmaceutical cartridges and helped a mobile robot navigate a three-gate course at DTU RoboCup.</p>
    <div class="actions">
      <a class="primary" href="{{ '/files/yuansheng-zhou-cv.pdf' | relative_url }}" download>Download CV <span>PDF</span><svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.6" aria-hidden="true"><path d="M8 1v9M4.5 6.5 8 10l3.5-3.5M2 11v3h12v-3"/></svg></a>
      <a href="mailto:{{ site.author.email }}">Email</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}/">LinkedIn</a>
    </div>
  </div>
</section>
<div class="section-top">
  <h2>Selected projects</h2>
  <a href="{{ '/research/' | relative_url }}">All projects <span aria-hidden="true">→</span></a>
</div>
<div class="features">
  {% assign selected = site.portfolio | where: "featured", true | sort: "order" %}
  {% for item in selected %}
  <article>
    <a class="feature" href="{{ item.url | relative_url }}">
      <img src="{{ item.diagram | relative_url }}" width="360" height="174" alt="{{ item.diagram_alt | escape }}">
      <span class="kicker">{{ item.context | escape }}</span>
      <h3>{{ item.title | escape }} <span aria-hidden="true">↗</span></h3>
    </a>
    <p>{{ item.summary }}</p>
  </article>
  {% endfor %}
</div>
<div class="section-top">
  <h2>Recent paper</h2>
  <a href="{{ '/publications/' | relative_url }}">Publications <span aria-hidden="true">→</span></a>
</div>
{% for paper in site.publications limit:1 %}
<div class="paper">
  <p class="kicker">{{ paper.venue }} · {{ paper.year }}</p>
  <h3><a href="{{ paper.url | relative_url }}">{{ paper.title }}</a></h3>
  <p>W. Xu, Y. Zhu, <strong>Y. Zhou</strong> et al. · <a href="{{ paper.doi }}">View article</a></p>
</div>
{% endfor %}
<div class="section-top">
  <h2>Education</h2>
  <a href="{{ '/cv/' | relative_url }}">Full CV <span aria-hidden="true">→</span></a>
</div>

{% include education.md %}
