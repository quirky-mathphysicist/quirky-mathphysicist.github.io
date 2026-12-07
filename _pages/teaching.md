---
layout: page
title: Teaching
permalink: /teaching/
description: Teaching experience and module areas across mathematics, mathematical physics and engineering.
nav: true
nav_order: 3
---

<div class="academic-page-intro academic-page-intro--physics">
  <p class="academic-eyebrow">Teaching profile</p>
  <h1>Mathematics in theory, modelling and application</h1>
  <p class="academic-lede">My teaching and student-support work spans foundational mathematics, abstract algebra, mechanics, optimisation and engineering control. I aim to make the structure behind a method clear, connect equations to applications, and help students develop confidence in solving problems independently.</p>
</div>

<section class="academic-content-section">
  <p class="academic-eyebrow">Swansea University · 2025–present</p>
  <h2>Learning Demonstrator / Teaching Assistant</h2>
  <p>I have supported undergraduate teaching across mathematics and engineering-related modules through problem-solving classes, mathematical explanation, assignment support and laboratory teaching. The module summaries below are brief subject guides, not downloadable module handbooks; module codes are retained as recorded in my teaching history.</p>

  <div class="academic-module-grid">
    {% assign module_list = site.data.teaching.modules %}
    {% for module in module_list %}
      <article class="academic-module-card academic-module-card--teaching">
        <div class="academic-module-card__top">
          <span class="academic-module-code">{{ module.code }}</span>
          <span class="academic-module-kind">{{ module.kind }}</span>
        </div>
        <h3>{{ module.title }}</h3>
        <p>{{ module.description }}</p>
      </article>
    {% endfor %}
  </div>
  <p class="academic-muted">Teaching contributions have included leading problem-solving classes, marking and supporting assignments, explaining mathematical methods, and helping students with analytical derivations and proofs. Topics supported include Fourier and Laplace transforms, root-locus analysis, complex analysis in aerospace applications, and problem-solving with MATLAB and Mathematica.</p>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">Swansea University · 2026–present</p>
  <h2>Mathematics and Statistics Advisor</h2>
  <p>Leading problem-solving classes and supporting students from across the university in mathematics, mathematical physics and statistics. The role involves helping students connect abstract methods to worked examples, interpret problems carefully and build effective independent study habits.</p>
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
      <p class="academic-eyebrow">SALT Final 2026 · Teaching presentation</p>
      <h2>Student Engagement through Active Learning and Teaching</h2>
    </div>
  </div>
  <p><strong>Presentation:</strong> <em>Demystifying the “Scariest Subject”: Collaborative Strategies for Cross-Disciplinary Mathematics</em>.</p>
  <p>The presentation explores ways to reduce mathematics anxiety and make abstract material more approachable through collaborative problem-solving, visual explanation, familiar contexts and an inclusive classroom culture. Examples connect mathematics with physical systems and applications across engineering, biology, arts and local settings, showing how active learning can make mathematical ideas more relevant to students from different disciplines.</p>
  {% assign salt_pdfs = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains 'assets/pdf/teaching-talks/SALT-Swansea-2026/'" | sort: "path" %}
  {% assign salt_pptx = site.static_files | where_exp: "file", "file.extname == '.pptx' and file.path contains 'assets/pdf/teaching-talks/SALT-Swansea-2026/'" | sort: "path" %}
  {% assign salt_files = salt_pdfs | concat: salt_pptx | sort: "path" %}
  {% if salt_files.size > 0 %}
    <div class="academic-resource-list">
      {% for file in salt_files %}
        <a href="{{ file.path | relative_url }}"><span>{{ file.extname | remove_first: '.' | upcase }}</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
      {% endfor %}
    </div>
    {% if salt_pdfs.size > 0 %}
      <div class="academic-document-frame">
        <iframe src="{{ salt_pdfs.first.path | relative_url }}" title="SALT Final 2026 presentation PDF" loading="lazy"></iframe>
      </div>
    {% endif %}
  {% else %}
    <div class="academic-upload-panel">
      <span class="academic-upload-panel__icon">＋</span>
      <div>
        <strong>Presentation files</strong>
        <code>assets/pdf/teaching-talks/SALT-Swansea-2026/</code>
        <p>Upload the PowerPoint and/or a PDF export here. The page will list the files and embed the PDF preview when one is available.</p>
      </div>
    </div>
  {% endif %}
</section>
