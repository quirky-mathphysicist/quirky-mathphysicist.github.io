---
layout: about
title: Home
permalink: /
subtitle: Mathematical physics · Noncommutative geometry · Quantum dynamics
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<section class="academic-hero academic-hero--research">
  <div class="research-hero-top">
    <span>Mathematical and theoretical physics</span>
    <span>Swansea, Wales</span>
  </div>
  <div class="research-hero-grid">
    <div class="research-hero-copy">
      <h1>Manab <span>Mukherjee</span></h1>
      <p class="research-hero-lede">My interests lie in the mathematical structures of quantum theory: noncommutative geometry, quantum dynamics and quantum information.</p>
      <p>I completed my MSc by Research in Mathematics at Swansea University, supervised by Tomasz Brzeziński and Edwin Beggs. My thesis, <em>Noncommutative Morse Theory</em>, studies algebraic gradient dynamics and the geometry of quantum states.</p>
      <p>My current work explores quantum flows on Hopf algebras and the role of Hilbert modules and connections associated with completely positive maps.</p>
      <div class="research-hero-links">
        <a class="research-hero-primary" href="{{ '/research/' | relative_url }}">Research</a>
        <a href="{{ '/assets/pdf/Academic_CV%20(2).pdf' | relative_url }}">CV (PDF)</a>
        <a href="mailto:manab.mukherjee@swansea.ac.uk">Email</a>
      </div>
    </div>
    <figure class="research-hero-figure">
      <div class="research-hero-figure-title">Matrix evolution and state geometry</div>
      <img src="{{ '/assets/img/research/bloch-trajectory.svg' | relative_url }}" alt="Exact illustrative Bloch-ball trajectory approaching the maximally mixed state at both infinite-time limits and reaching a pure state at zero" width="520" height="425" decoding="async">
      <div class="research-hero-math">
        \[
        \rho(t)=\frac{e(t)e(t)^\dagger}{\operatorname{Tr}(e(t)e(t)^\dagger)}
        \]
      </div>
      <figcaption>Example with \(e(t)=\left(\begin{smallmatrix}t&1\\0&t\end{smallmatrix}\right)\). The plotted curve follows from the formula, rather than reproducing a particular thesis calculation.</figcaption>
    </figure>
  </div>
</section>

<section class="academic-section home-research-directions">
  <div class="home-section-heading">
    <h2>Research</h2>
    <a href="{{ '/research/' | relative_url }}">Research overview &rarr;</a>
  </div>
  <div class="home-research-grid">
    <article class="home-research-card">
      <div class="home-research-visual">
        <img src="{{ '/assets/img/research/cayley-z6.svg' | relative_url }}" alt="Directed Cayley graph of Z6 with generators plus and minus one" width="460" height="350" loading="lazy" decoding="async">
      </div>
      <p class="academic-eyebrow">MSc by Research · 2026</p>
      <h3><a href="{{ '/thesis/' | relative_url }}">Noncommutative Morse theory</a></h3>
      <p>Finite-group differential calculi, algebraic gradient flows, spectral and Jordan structure, GNS geometry and the noncommutative Hessian.</p>
      <a class="home-research-link" href="{{ '/thesis/' | relative_url }}">Thesis and full PDF &rarr;</a>
    </article>
    <article class="home-research-card">
      <div class="home-research-visual home-research-formula">
        \[
        \begin{aligned}
        \Delta &: H\to H\otimes H\\
        X &:\Omega^1(H)\to H
        \end{aligned}
        \]
        <span>Hopf structure and vector fields</span>
      </div>
      <p class="academic-eyebrow">Developing work</p>
      <h3><a href="{{ '/research/#hopf-flows' | relative_url }}">Quantum flows on Hopf algebras</a></h3>
      <p>Vector-field-generated flows on Hopf algebras with left-covariant differential calculi, including the gradient case connected to Morse-type dynamics.</p>
      <a class="home-research-link" href="{{ '/research/#hopf-flows' | relative_url }}">Research direction &rarr;</a>
    </article>
    <article class="home-research-card">
      <div class="home-research-visual home-research-formula">
        \[
        \begin{aligned}
        &\Phi:A\to B\\
        &A\odot B\longrightarrow E_\Phi
        \end{aligned}
        \]
        <span>CP map and Hilbert-module construction</span>
      </div>
      <p class="academic-eyebrow">Developing work</p>
      <h3><a href="{{ '/research/#ksgns' | relative_url }}">Completely positive maps and KSGNS modules</a></h3>
      <p>Exploring moving states, the associated Hilbert modules and the possibility of formulating evolution through suitable bimodule connections.</p>
      <a class="home-research-link" href="{{ '/research/#ksgns' | relative_url }}">Research direction &rarr;</a>
    </article>
  </div>
</section>

<section class="academic-section home-outlook">
  <div>
    <h2>Wider interests</h2>
    <p>Alongside my current work, I am interested in quantum information, quantum-state geometry, and geometric approaches to gravity and spacetime. I am also drawn to complex geometry, including twistor approaches, and the possible connections between these subjects and algebraic differential geometry.</p>
    <a href="{{ '/research/#wider-interests' | relative_url }}">Wider research interests &rarr;</a>
  </div>
  <div>
    <h2>Teaching and academic activities</h2>
    <p>At Swansea University I have supported mathematics and engineering teaching and worked as a Mathematics and Statistics Advisor.</p>
    <div class="academic-inline-links">
      <a href="{{ '/teaching/' | relative_url }}">Teaching</a>
      <a href="{{ '/talks/' | relative_url }}">Talks</a>
      <a href="{{ '/outreach/' | relative_url }}">Outreach and service</a>
    </div>
  </div>
</section>
