---
layout: page
title: Talks & Conferences
permalink: /talks/
description: Selected research presentation with a dedicated PDF area.
nav: true
nav_order: 4
---

<div class="academic-page-intro academic-page-intro--physics">
  <p class="academic-eyebrow">Research presentation</p>
  <h1>Talks and conferences</h1>
  <p class="academic-lede">This page lists research presentations for which I intend to make the corresponding slides or handout available. Other activities remain on the full CV.</p>
</div>

<section class="academic-content-section academic-content-section--last">
  <article class="academic-talk-card">
    <div class="academic-talk-card__date">
      <span>May</span>
      <strong>2026</strong>
    </div>
    <div class="academic-talk-card__body">
      <p class="academic-eyebrow">Wales Mathematics Colloquium</p>
      <h2>Noncommutative Morse Theory</h2>
      <p class="academic-muted">Gregynog Hall · Newtown · Wales</p>
      <p>Research presentation on the finite-dimensional noncommutative-geometric framework for Morse-type flows, including algebraic gradient dynamics, finite-group examples and the structure of evolving states.</p>
      {% assign talk_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains 'assets/pdf/talks/noncommutative-morse-theory-wales-mathematics-colloquium-may-2026/'" | sort: "path" %}
      {% if talk_files.size > 0 %}
        <div class="academic-resource-list">
          {% for file in talk_files %}
            <a href="{{ file.path | relative_url }}"><span>PDF</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
          {% endfor %}
        </div>
        <div class="academic-document-frame">
          <iframe src="{{ talk_files.first.path | relative_url }}" title="Noncommutative Morse Theory - Wales Mathematics Colloquium talk PDF" loading="lazy"></iframe>
        </div>
      {% else %}
        <div class="academic-talk-upload">
          <strong>Slides / handout</strong>
          <code>assets/pdf/talks/noncommutative-morse-theory-wales-mathematics-colloquium-may-2026/</code>
          <p>Upload the PDF for this presentation into its own folder. It will appear directly alongside this talk after deployment.</p>
        </div>
      {% endif %}
    </div>
  </article>
</section>
