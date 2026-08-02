---
layout: page
title: "Parcours"
permalink: /experience/
eyebrow: "Expérience & formation"
description: "Parcours professionnel et académique."
---

## Expérience professionnelle

<div class="timeline">
{% for item in site.data.experience %}
<article>
  <span>{{ item.period }}</span>
  <div>
    <h3>{{ item.title }}</h3>
    <p><strong>{{ item.organization }}</strong></p>
    <p>{{ item.description }}</p>
  </div>
</article>
{% endfor %}
</div>

## Formation

<div class="timeline">
{% for item in site.data.education %}
<article>
  <span>{{ item.year }}</span>
  <div>
    <h3>{{ item.degree }}</h3>
    <p><strong>{{ item.field }}</strong></p>
    <p>{{ item.institution }}</p>
  </div>
</article>
{% endfor %}
</div>
