---
layout: page
title: Talks & Conferences
permalink: /talks/
description: Research talks, conference presentations, posters and workshops.
nav: true
nav_order: 4
---

<div class="academic-page-intro">
  <p class="academic-eyebrow">Academic presentations</p>
  <h1>Talks, conferences and posters</h1>
  <p class="academic-lede">A record of research presentations, poster contributions and workshops. Presentation PDFs are collected automatically from the upload folder below.</p>
</div>

<section class="academic-content-section">
  <div class="academic-timeline">
    <article class="academic-timeline-item">
      <span class="academic-timeline-date">July 2025</span>
      <div>
        <h2>A Quantum of Noncommutativity</h2>
        <p class="academic-muted">Ambleside, United Kingdom</p>
        <p>Presented research and results on noncommutative Morse theory.</p>
      </div>
    </article>
    <article class="academic-timeline-item">
      <span class="academic-timeline-date">November 2019</span>
      <div>
        <h2>Physics of the Standard Model and Beyond</h2>
        <p class="academic-muted">Student-organised seminars · Osmania University</p>
        <p>Presentation on the physics of the Standard Model and physics beyond it.</p>
      </div>
    </article>
    <article class="academic-timeline-item">
      <span class="academic-timeline-date">September 2019</span>
      <div>
        <h2>International Conference in Physics</h2>
        <p class="academic-muted">Birla Science Centre · Hyderabad</p>
        <p>Poster presentation. The poster title was not specified in the CV used to prepare this page.</p>
      </div>
    </article>
    <article class="academic-timeline-item">
      <span class="academic-timeline-date">February 2019</span>
      <div>
        <h2>Negative Mass and its Characteristics</h2>
        <p class="academic-muted">Physics Department · Osmania University</p>
        <p>Poster presentation.</p>
      </div>
    </article>
  </div>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">Workshops and technical events</p>
  <h2>Workshops attended</h2>
  <div class="academic-event-list">
    <article><span>April 2019</span><div><h3>Workshop on Materials Characterization</h3><p>Training in the characterisation of novel materials using X-ray diffraction (XRD) and a P–E loop tracer to study hysteresis behaviour.</p></div></article>
    <article><span>April 2021</span><div><h3>RAD@home RGB maker image analysis</h3><p>Image-analysis activity using Giant Metrewave Radio Telescope (GMRT) data.</p></div></article>
  </div>
</section>

<section class="academic-content-section academic-content-section--last">
  <p class="academic-eyebrow">Slides and posters</p>
  <h2>Presentation PDF library</h2>
  <p>Upload talk slides, conference presentations and posters as PDF files into <code>assets/pdf/talks/</code>. Every PDF in that folder will appear here automatically.</p>
  {% assign presentation_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains 'assets/pdf/talks/'" | sort: "path" %}
  {% if presentation_files.size > 0 %}
    <div class="academic-resource-list">
      {% for file in presentation_files %}
        <a href="{{ file.path | relative_url }}"><span>PDF</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
      {% endfor %}
    </div>
  {% else %}
    <div class="academic-upload-panel">
      <span class="academic-upload-panel__icon">＋</span>
      <div>
        <strong>No presentation PDFs uploaded yet</strong>
        <code>assets/pdf/talks/</code>
        <p>Upload the corresponding talk or poster PDF to this folder. The list above will update after deployment.</p>
      </div>
    </div>
  {% endif %}
</section>
