---
layout: page
title: Posters
permalink: /posters/
description: Research and academic posters with descriptions and full PDF documents.
nav: true
nav_order: 4.5
---

<div class="academic-page-intro academic-page-intro--physics">
  <p class="academic-eyebrow">Research presentations</p>
  <h1>Posters</h1>
  <p class="academic-lede">Research and academic posters, with accompanying descriptions and full PDF versions.</p>
</div>

{% assign poster_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains '/assets/pdf/posters/'" | sort: "path" %}
{% if poster_files.size > 0 %}
  {% for file in poster_files %}
    {% assign poster = site.data.posters.entries[file.name] %}
    {% assign fallback_title = file.name | remove_first: '.pdf' | replace: '_', ' ' | replace: '-', ' ' %}
    {% assign poster_title = poster.title | default: fallback_title %}
    <section class="academic-content-section">
      <article>
        {% if poster.date %}
          <p class="academic-eyebrow">{{ poster.date | escape }}</p>
        {% endif %}
        <h2>{{ poster_title | escape }}</h2>
        {% if poster.authors %}
          <p class="academic-muted">{{ poster.authors | escape }}</p>
        {% endif %}
        {% if poster.event or poster.venue %}
          <p class="academic-muted">
            {% if poster.event %}{{ poster.event | escape }}{% endif %}
            {% if poster.event and poster.venue %} · {% endif %}
            {% if poster.venue %}{{ poster.venue | escape }}{% endif %}
          </p>
        {% endif %}
        {% if poster.description %}
          <p>{{ poster.description | escape }}</p>
        {% endif %}
        <div class="academic-actions">
          <a class="academic-button academic-button--primary" href="{{ file.path | relative_url }}">Open poster (PDF)</a>
          <a class="academic-button academic-button--secondary" href="{{ file.path | relative_url }}" download>Download PDF</a>
        </div>
        <details>
          <summary>Preview poster on this page</summary>
          <div class="academic-document-frame">
            <iframe src="{{ file.path | relative_url }}" title="{{ poster_title | escape }} — poster PDF" loading="lazy"></iframe>
          </div>
        </details>
      </article>
    </section>
  {% endfor %}
{% else %}
  <section class="academic-content-section academic-content-section--last">
    <p class="academic-muted">Posters will be listed here when available.</p>
  </section>
{% endif %}
