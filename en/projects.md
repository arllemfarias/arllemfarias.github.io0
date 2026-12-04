---
layout: default
lang: en
title: "Projects"
description: "Engineering projects, research implementations and experimental work."
translation_pt: "/pt/projects.md"
---
<section class="content-page">
  <p class="eyebrow">KNOWLEDGE & RESOURCES</p>
  <h1>Projects</h1>
  <p class="lead">Engineering projects, research implementations and experimental work.</p>
  <div class="prose">
    <h2>Browse the collection</h2>
    <ul>
      {% assign items = site.projects | sort: "date" | reverse %}
      {% for item in items %}
        {% if item.lang == "en" %}
          <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% if item.summary %} — {{ item.summary }}{% endif %}</li>
        {% endif %}
      {% endfor %}
    </ul>
    <p>New entries added to this collection will appear here automatically.</p>
  </div>
</section>
