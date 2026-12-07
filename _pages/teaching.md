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
        {% if module.source_url %}
          <a class="academic-module-source" href="{{ module.source_url }}" target="_blank" rel="noopener">Swansea course information <span aria-hidden="true">↗</span></a>
        {% endif %}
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
      <p class="academic-eyebrow">Teaching presentation · Swansea University · 2026</p>
      <h2>Swansea Academy of Learning and Teaching</h2>
    </div>
  </div>
  <p>The Swansea Academy of Learning and Teaching (SALT) supports the enhancement of learning and teaching across the University through resources, professional development and opportunities to share effective practice. Its annual learning and teaching conference brings colleagues together to present ideas, discuss student learning and exchange approaches to teaching.</p>
  <p>My 2026 contribution is recorded here as a teaching presentation. I have not added a title or abstract that has not been supplied. You can read more about <a href="https://www.swansea.ac.uk/teaching-excellence/a-pinch-of-salt/podcast-38/" target="_blank" rel="noopener">contributing to the SALT conference</a> and the University's <a href="https://www.swansea.ac.uk/teaching-excellence/learning-and-teaching-conference-2024/" target="_blank" rel="noopener">annual learning and teaching conference</a>.</p>
  {% assign salt_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains 'assets/pdf/teaching-talks/SALT-Swansea-2026/'" | sort: "path" %}
  {% if salt_files.size > 0 %}
    <div class="academic-resource-list">
      {% for file in salt_files %}
        <a href="{{ file.path | relative_url }}"><span>PDF</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
      {% endfor %}
    </div>
    <div class="academic-document-frame">
      <iframe src="{{ salt_files.first.path | relative_url }}" title="SALT Swansea 2026 teaching presentation PDF" loading="lazy"></iframe>
    </div>
  {% else %}
    <div class="academic-upload-panel">
      <span class="academic-upload-panel__icon">＋</span>
      <div>
        <strong>PDF upload area for the 2026 SALT presentation</strong>
        <code>assets/pdf/teaching-talks/SALT-Swansea-2026/</code>
        <p>Upload the slides or handout as a PDF in this folder. The file link and embedded preview will appear here after the next deployment.</p>
      </div>
    </div>
  {% endif %}
</section>
