---
layout: default
title: "Accueil"
---

{% assign p = site.data.profile %}

<section class="hero">
  <div class="hero-copy">
    <p class="eyebrow">{{ p.eyebrow }}</p>
    <h1>
      <span>Rasoloarimanana</span>
      Hoby Nirina
    </h1>
    <p class="hero-role">{{ p.role }}<br>{{ p.affiliation }}</p>
    <p class="hero-summary">{{ p.summary }}</p>
    <div class="badges">
      {% for area in p.areas %}<span>{{ area }}</span>{% endfor %}
    </div>
    <div class="hero-actions">
      <a class="button" href="{{ '/research/' | relative_url }}">Découvrir les recherches</a>
      <a class="button button-ghost" href="{{ '/contact/' | relative_url }}">Prendre contact</a>
    </div>
  </div>
  <div class="hero-panel">
    <div class="botanical-mark">✦</div>
    <div class="stats">
      {% for stat in p.stats %}
      <div class="stat">
        <strong>{{ stat.value }}</strong>
        <span>{{ stat.label }}</span>
      </div>
      {% endfor %}
    </div>
  </div>
</section>

<section class="section light">
  <div class="container two-columns">
    <div>
      <p class="section-kicker">Profil</p>
      <h2>Une expertise scientifique ancrée dans le terrain</h2>
    </div>
    <div>
      <p class="lead">{{ p.summary }}</p>
      <a class="text-link" href="{{ '/about/' | relative_url }}">Lire la biographie →</a>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <p class="section-kicker">Axes de recherche</p>
    <h2>Conservation, financement et gouvernance environnementale</h2>
    <div class="cards">
      <article class="card">
        <span>01</span><h3>Aires protégées</h3>
        <p>Gouvernance, performance écologique et soutenabilité du financement.</p>
      </article>
      <article class="card">
        <span>02</span><h3>Sauvegardes environnementales</h3>
        <p>Prévention, atténuation et suivi des risques liés aux projets de développement.</p>
      </article>
      <article class="card">
        <span>03</span><h3>Biodiversité malgache</h3>
        <p>Conservation fondée sur les données, l’expertise territoriale et les communautés.</p>
      </article>
    </div>
  </div>
</section>

<section class="section green-section">
  <div class="container">
    <p class="section-kicker">Production scientifique</p>
    <h2>Travaux récents</h2>
    <div class="publication-list">
      {% assign pubs = site.publications | sort: "year" | reverse %}
      {% for pub in pubs limit: 3 %}
      <article>
        <span>{{ pub.year }}</span>
        <div><h3><a href="{{ pub.url | relative_url }}">{{ pub.title }}</a></h3>
        <p>{{ pub.status }}</p></div>
      </article>
      {% endfor %}
    </div>
    <a class="button button-light" href="{{ '/publications/' | relative_url }}">Toutes les publications</a>
  </div>
</section>
