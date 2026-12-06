---
layout: page
title: Thesis
permalink: /thesis/
description: MSc by Research thesis in mathematics and noncommutative geometry.
nav: true
nav_order: 5
---

<div class="academic-page-intro">
  <p class="academic-eyebrow">Research thesis</p>
  <h1>MSc by Research in Mathematics</h1>
  <p class="academic-lede">Swansea University · Noncommutative geometry and algebraic flows on finite noncommutative spaces.</p>
</div>

<section class="academic-content-section">
  <div class="academic-fact-grid">
    <div><span>Institution</span><strong>Swansea University</strong></div>
    <div><span>Research period</span><strong>2024–present</strong></div>
    <div><span>Supervisors</span><strong>Edwin Beggs · Tomasz Brzeziński</strong></div>
  </div>
  <h2>Overview</h2>
  <p>The thesis investigates how ideas associated with classical differential geometry and gradient-based methods can be developed in finite-dimensional noncommutative settings. It constructs and studies explicit models using finite-group function algebras and matrix algebras, drawing on noncommutative differential calculi, module connections and operator-algebraic methods.</p>
  <p>The work examines state-dependent geometric structures, algebraic flow equations and their spectral behaviour. It also studies critical states and a Hessian-type construction, while identifying important differences between the classical and noncommutative settings. In particular, the results do not establish a complete general noncommutative version of classical Morse theory.</p>
</section>

<section class="academic-content-section academic-content-section--last">
  <p class="academic-eyebrow">Full document</p>
  <h2>Thesis PDF</h2>
  <p>Upload the final thesis PDF into <code>assets/pdf/thesis/</code>. All PDFs in that folder will be listed here, and the first PDF will be shown in the embedded viewer.</p>
  {% assign thesis_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains 'assets/pdf/thesis/'" | sort: "path" %}
  {% if thesis_files.size > 0 %}
    <div class="academic-resource-list">
      {% for file in thesis_files %}
        <a href="{{ file.path | relative_url }}"><span>PDF</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
      {% endfor %}
    </div>
    <div class="academic-document-frame">
      <iframe src="{{ thesis_files.first.path | relative_url }}" title="MSc by Research thesis PDF" loading="lazy"></iframe>
    </div>
  {% else %}
    <div class="academic-upload-panel">
      <span class="academic-upload-panel__icon">＋</span>
      <div>
        <strong>Thesis folder ready for your PDF</strong>
        <code>assets/pdf/thesis/</code>
        <p>Use GitHub's <em>Add file → Upload files</em> option. The page will display the document after the next successful deployment.</p>
      </div>
    </div>
  {% endif %}
  <p class="academic-muted">Before uploading, check Swansea University's thesis access, embargo and copyright requirements.</p>
</section>
