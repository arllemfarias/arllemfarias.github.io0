---
layout: default
lang: pt
title: "Projetos"
description: "Projetos de engenharia, implementações de pesquisa e trabalhos experimentais."
translation_en: "/en/projects.md"
---
<section class="content-page">
  <p class="eyebrow">CONHECIMENTO & RECURSOS</p>
  <h1>Projetos</h1>
  <p class="lead">Projetos de engenharia, implementações de pesquisa e trabalhos experimentais.</p>
  <div class="prose">
    <h2>Explore a coleção</h2>
    <ul>
      {% assign items = site.projects | sort: "date" | reverse %}
      {% for item in items %}
        {% if item.lang == "pt" %}
          <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% if item.summary %} — {{ item.summary }}{% endif %}</li>
        {% endif %}
      {% endfor %}
    </ul>
    <p>Novos itens adicionados a esta coleção aparecerão aqui automaticamente.</p>
  </div>
</section>
