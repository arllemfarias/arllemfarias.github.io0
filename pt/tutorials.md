---
layout: default
lang: pt
title: "Tutoriais"
description: "Guias técnicos, explicações passo a passo e documentação."
translation_en: "/en/tutorials.md"
---
<section class="content-page">
  <p class="eyebrow">CONHECIMENTO & RECURSOS</p>
  <h1>Tutoriais</h1>
  <p class="lead">Guias técnicos, explicações passo a passo e documentação.</p>
  <div class="prose">
    <h2>Explore a coleção</h2>
    <ul>
      {% assign items = site.tutorials | sort: "date" | reverse %}
      {% for item in items %}
        {% if item.lang == "pt" %}
          <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% if item.summary %} — {{ item.summary }}{% endif %}</li>
        {% endif %}
      {% endfor %}
    </ul>
    <p>Novos itens adicionados a esta coleção aparecerão aqui automaticamente.</p>
  </div>
</section>
