---
layout: page
title: Teaching
permalink: /teaching/
description: Teaching experience, university modules and teaching resources.
nav: true
nav_order: 3
---

<div class="academic-page-intro">
  <p class="academic-eyebrow">Teaching profile</p>
  <h1>Teaching, modules and learning resources</h1>
  <p class="academic-lede">I support students in mathematics, mathematical physics and engineering-related subjects through problem-solving classes, assignment support, mathematical explanation and computational demonstrations.</p>
</div>

<section class="academic-content-section">
  <p class="academic-eyebrow">Swansea University · 2025–present</p>
  <h2>Learning Demonstrator / Teaching Assistant</h2>
  <p>Modules supported are listed below. Each module has its own resource folder. Upload PDF module outlines, handouts, tutorial sheets, worked examples or teaching material into the matching folder; the website will list PDFs in that folder automatically after the next deployment.</p>

  <div class="academic-module-grid">
    {% assign module_list = site.data.teaching.modules %}
    {% for module in module_list %}
      {% assign module_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains module.resource_folder" | sort: "path" %}
      <article class="academic-module-card">
        <div class="academic-module-card__top">
          <span class="academic-module-code">{{ module.code }}</span>
          <span class="academic-module-kind">{{ module.kind }}</span>
        </div>
        <h3>{{ module.title }}</h3>
        <p>{{ module.description }}</p>
        {% if module_files.size > 0 %}
          <div class="academic-resource-list">
            <p class="academic-resource-label">Available PDFs</p>
            {% for file in module_files %}
              <a href="{{ file.path | relative_url }}"><span>PDF</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
            {% endfor %}
          </div>
        {% else %}
          <div class="academic-upload-note">
            <strong>Resource folder ready</strong>
            <code>{{ module.resource_folder }}</code>
            <span>Upload one or more PDFs here.</span>
          </div>
        {% endif %}
      </article>
    {% endfor %}
  </div>
  <p class="academic-muted">Teaching contributions have included leading problem-solving classes, marking and supporting assignments, explaining mathematical methods, and helping students with analytical derivations and proofs. Topics supported include Fourier and Laplace transforms, root-locus analysis, complex analysis in aerospace applications, and problem-solving with MATLAB and Mathematica.</p>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">Swansea University · 2026–present</p>
  <h2>Mathematics and Statistics Advisor</h2>
  <p>Leading problem-solving classes and supporting students from across the university in mathematics, mathematical physics and statistics.</p>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">Osmania University · 2019</p>
  <h2>Student-organised special classes</h2>
  <p>Delivered special classes in General Solid-State Physics for first-semester MSc students.</p>
</section>

<section class="academic-content-section academic-content-section--last">
  <div class="academic-project-heading">
    <span class="academic-project-index">SALT</span>
    <div>
      <p class="academic-eyebrow">Teaching talk · Swansea · 2026</p>
      <h2>SALT Swansea 2026</h2>
    </div>
  </div>
  <p>This section is reserved for the PDF from your SALT Swansea 2026 teaching talk. Upload the slides or talk handout into the folder below. The site will automatically display the file link and an embedded preview.</p>
  {% assign salt_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains 'assets/pdf/teaching-talks/SALT-Swansea-2026/'" | sort: "path" %}
  {% if salt_files.size > 0 %}
    <div class="academic-resource-list">
      {% for file in salt_files %}
        <a href="{{ file.path | relative_url }}"><span>PDF</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
      {% endfor %}
    </div>
    <div class="academic-document-frame">
      <iframe src="{{ salt_files.first.path | relative_url }}" title="SALT Swansea 2026 teaching talk PDF" loading="lazy"></iframe>
    </div>
  {% else %}
    <div class="academic-upload-panel">
      <span class="academic-upload-panel__icon">＋</span>
      <div>
        <strong>Upload the SALT Swansea 2026 PDF</strong>
        <code>assets/pdf/teaching-talks/SALT-Swansea-2026/</code>
        <p>Open this folder in GitHub, choose <em>Add file → Upload files</em>, and commit your PDF. No page editing is needed.</p>
      </div>
    </div>
  {% endif %}
</section>
