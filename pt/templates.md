---
layout: default
lang: pt
title: "Templates"
description: "Scripts, modelos, documentos e recursos técnicos reutilizáveis."
translation_en: "/en/templates.md"
---
<section class="content-page">
  <p class="eyebrow">CONHECIMENTO & RECURSOS</p>
  <h1>Templates</h1>
  <p class="lead">Scripts, modelos, documentos e recursos técnicos reutilizáveis.</p>
  <div class="prose">
    <h2>Explore a coleção</h2>
    <ul>
      {% assign items = site.templates | sort: "date" | reverse %}
      {% for item in items %}
        {% if item.lang == "pt" %}
          <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% if item.summary %} — {{ item.summary }}{% endif %}</li>
        {% endif %}
      {% endfor %}
    </ul>
    <p>Novos itens adicionados a esta coleção aparecerão aqui automaticamente.</p>
  </div>
</section>
