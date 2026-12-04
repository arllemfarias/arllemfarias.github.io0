---
layout: default
lang: en
title: "Templates"
description: "Reusable scripts, models, documents and technical resources."
translation_pt: "/pt/templates.md"
---
<section class="content-page">
  <p class="eyebrow">KNOWLEDGE & RESOURCES</p>
  <h1>Templates</h1>
  <p class="lead">Reusable scripts, models, documents and technical resources.</p>
  <div class="prose">
    <h2>Browse the collection</h2>
    <ul>
      {% assign items = site.templates | sort: "date" | reverse %}
      {% for item in items %}
        {% if item.lang == "en" %}
          <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% if item.summary %} — {{ item.summary }}{% endif %}</li>
        {% endif %}
      {% endfor %}
    </ul>
    <p>New entries added to this collection will appear here automatically.</p>
  </div>
</section>
