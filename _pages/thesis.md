---
layout: page
title: Thesis
permalink: /thesis/
description: Noncommutative Morse Theory - MSc by Research thesis in mathematics and mathematical physics.
nav: true
nav_order: 5
---

<div class="academic-page-intro academic-page-intro--physics">
  <p class="academic-eyebrow">MSc by Research thesis · completed 2026</p>
  <h1>Noncommutative Morse Theory</h1>
  <p class="academic-lede">A finite-dimensional study of Morse-type gradient dynamics in noncommutative geometry, from finite-group calculi to matrix algebras and quantum-state geometry.</p>
</div>

<section class="academic-content-section">
  <div class="academic-fact-grid">
    <div><span>Institution</span><strong>Swansea University</strong></div>
    <div><span>Degree</span><strong>MSc by Research in Mathematics</strong></div>
    <div><span>Supervisors</span><strong>Tomasz Brzeziński · Edwin Beggs</strong></div>
  </div>
  <p class="academic-eyebrow">Research overview</p>
  <h2>What the thesis investigates</h2>
  <p>Classical Morse theory uses a function and a Riemannian metric to generate a negative gradient flow. Its critical points and Hessians encode local geometric information. In noncommutative geometry, the algebra of functions need not commute, and the familiar point-set picture of manifolds, tangent vectors and vector fields must be replaced by algebraic structures.</p>
  <p>The thesis asks how much of the dynamical side of this story can be reconstructed using differential calculi, bimodules, Hermitian metrics, connections and states. It develops explicit finite-dimensional examples, so that the resulting equations can be studied directly rather than only at an abstract level.</p>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">01 · Finite-group geometry</p>
  <h2>Function algebras and discrete differential geometry</h2>
  <p>A central setting is the algebra \(C(G)\) of complex-valued functions on a finite group \(G\), with pointwise multiplication. This function algebra is commutative, even when \(G\) is non-abelian. The differential calculus can nevertheless have noncommutative bimodule relations, such as \(e_a f=R_a(f)e_a\). A left-covariant calculus is encoded by a choice of allowed group directions, visualised through a directed Cayley graph. It supplies analogues of one-forms and vector fields, while a metric on one-forms gives the pairing needed to define a gradient.</p>
  <p>The thesis works through examples based on the cyclic group ℤ₆ and the permutation group S₃. These examples let the differential-geometric construction be expressed in concrete coordinates and finite matrices. The contrast between the two groups also makes it possible to examine how the algebraic structure of the underlying finite space affects the resulting dynamics.</p>
  <div class="academic-tag-list">
    <span>ℤ₆</span><span>S₃</span><span>Cayley graphs</span><span>Differential calculi</span><span>Hermitian metrics</span>
  </div>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">02 · Flow equations and spectral analysis</p>
  <h2>Conservation, oscillation and non-unitary evolution</h2>
  <p>The thesis compares two flow constructions. The inner-product-preserving, or “unitary”, flow retains a conservation property, but the height function is not guaranteed to decrease monotonically. In the finite examples it can exhibit oscillatory behaviour. A related non-unitary flow is obtained by removing the divergence contribution; its norm is generally not conserved, so the evolving vector must be normalised when interpreting it as a state.</p>
  <p>For finite groups the non-unitary equation becomes a linear system:</p>
  <div class="academic-equation-panel academic-equation-panel--display">
    \[
    \begin{aligned}
    \dot{m}(t) &= -A\,m(t),\\
    m(t) &= e^{-At}m(0).
    \end{aligned}
    \]
  </div>
  <p>This makes the spectrum and Jordan form of A central to the dynamics. The ℤ₆ example includes complex-conjugate eigenvalue pairs, which account for oscillatory regimes. In the S₃ example, the characteristic polynomial can be written in terms of real expressions; a repeated zero eigenvalue can still have a non-trivial Jordan block. Such a block contributes polynomial factors in time, so the asymptotics depend on more than the eigenvalues alone.</p>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">03 · State-dependent geometry</p>
  <h2>GNS Hilbert spaces, critical states and the Hessian</h2>
  <p>A state φ on an algebra gives a Hilbert space through the Gelfand–Naimark–Segal (GNS) construction. The thesis uses this representation to define tangent and cotangent spaces at a state. This is the replacement for evaluating vector fields and one-forms at an ordinary point of a manifold.</p>
  <p>A state is critical for a height function when the differential vanishes after restriction to that state. At a critical state, a Hessian can be defined using a connection applied to the differential of the height function. The thesis proves that this Hessian is independent of the chosen left connection at a critical state and is quantum symmetric, in the sense that its antisymmetrisation under the exterior product vanishes.</p>
  <p>This local result also highlights an important difference from classical Riemannian geometry: a metric-compatible, torsion-free connection need not be unique and may not exist in general in the noncommutative setting.</p>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">04 · Mathematical physics</p>
  <h2>M₂(ℂ), density matrices and the Bloch ball</h2>
  <p>The framework is extended from functions on finite groups to the two-by-two matrix algebra M₂(ℂ). In a matrix representation, an evolving non-zero matrix e(t) determines a positive, trace-one density matrix by</p>
  <div class="academic-equation-panel academic-equation-panel--display">
    \[
    \rho(t)=\frac{e(t)e(t)^\dagger}{\operatorname{Tr}\!\left(e(t)e(t)^\dagger\right)}
    \]
  </div>
  <p>Such states can be represented as points in the Bloch ball. The exponential sectors of the matrix flow determine distinguished limiting density matrices in the interior of the ball, under the non-vanishing conditions derived in the thesis. In the Jordan sector studied, the normalised state tends to the maximally mixed state I/2 at both ends of time. The associated von Neumann entropy tends to one bit.</p>
  <p>This gives a geometric interpretation of the spectral and Jordan structure: eigendirections select limiting states, while the nilpotent Jordan contribution can drive the normalised state towards the centre of the Bloch ball. The thesis discusses the formal relationship with trace-normalised non-Hermitian quantum dynamics, while being careful not to identify the construction with general decoherence, thermalisation or a completely positive trace-preserving quantum channel.</p>
</section>

<section class="academic-content-section">
  <p class="academic-eyebrow">05 · Information and entropy</p>
  <h2>Shannon and von Neumann entropy</h2>
  <p>For finite-group flows, squared amplitudes can be normalised to give a probability distribution over the group elements. The thesis studies the corresponding Shannon entropy as a measure of how that distribution spreads across the finite configuration space. For the M₂(ℂ) examples, it uses von Neumann entropy to describe the mixed-state character of the limiting density matrices.</p>
</section>

<section class="academic-content-section academic-content-section--last">
  <p class="academic-eyebrow">Full document</p>
  <h2>Thesis PDF</h2>
  <p>Read the complete <em>Noncommutative Morse Theory</em> MSc by Research thesis below, or open the PDF using the link provided.</p>
  {% assign thesis_files = site.static_files | where_exp: "file", "file.extname == '.pdf' and file.path contains 'assets/pdf/thesis/'" | sort: "path" %}
  {% if thesis_files.size > 0 %}
    <div class="academic-resource-list">
      {% for file in thesis_files %}
        <a href="{{ file.path | relative_url }}"><span>PDF</span>{{ file.name }} <b aria-hidden="true">↓</b></a>
      {% endfor %}
    </div>
    <div class="academic-document-frame">
      <iframe src="{{ thesis_files.first.path | relative_url }}" title="Noncommutative Morse Theory MSc by Research thesis PDF" loading="lazy"></iframe>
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
</section>
