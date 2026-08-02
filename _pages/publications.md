---
layout: page
title: "Publications"
permalink: /publications/
eyebrow: "Production scientifique"
description: "Articles, communications, rapports et travaux en cours."
---

<div class="publication-list publication-list-page">
{% assign pubs = site.publications | sort: "year" | reverse %}
{% for pub in pubs %}
<article>
  <span>{{ pub.year }}</span>
  <div>
    <h3><a href="{{ pub.url | relative_url }}">{{ pub.title }}</a></h3>
    <p>{{ pub.status }}{% if pub.venue %} · {{ pub.venue }}{% endif %}</p>
  </div>
</article>
{% endfor %}
</div>
