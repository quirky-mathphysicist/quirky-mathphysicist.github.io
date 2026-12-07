---
layout: about
title: Home
permalink: /
subtitle: Noncommutative Geometry · Mathematical Physics · Theoretical Physics
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<section class="academic-hero">
  <div class="academic-hero__topline">
    <span class="academic-kicker">Mathematical structures · Physical dynamics</span>
    <span class="academic-location">Swansea · Wales, UK</span>
  </div>
  <div class="academic-hero__grid">
    <div class="academic-hero__main">
      <p class="academic-eyebrow">Academic profile</p>
      <h1>Manab <span>Mukherjee</span></h1>
      <p class="academic-lede">I work at the interface of mathematics and theoretical physics, exploring how geometric and dynamical ideas can be recast in noncommutative and finite-dimensional settings.</p>
      <p class="academic-intro">My MSc by Research developed a mathematical framework for Morse-type dynamics beyond ordinary spaces. It brings together finite-group geometry, differential calculi, operator and matrix methods, and the geometry of quantum states. I am particularly interested in what the spectrum of an evolution equation can tell us about the behaviour of a state.</p>
      <div class="academic-actions">
        <a class="academic-button academic-button--primary" href="{{ '/research/' | relative_url }}">Explore research</a>
        <a class="academic-button academic-button--secondary" href="{{ '/assets/pdf/Academic_CV.pdf' | relative_url }}">Download CV <span aria-hidden="true">↗</span></a>
      </div>
    </div>
    <aside class="academic-hero__aside academic-hero__aside--physics" aria-label="Quantum-state geometry">
      <span class="academic-aside-label">A mathematical view of state space</span>
      <div class="physics-hero-figure">
        <svg viewBox="0 0 440 330" role="img" aria-labelledby="bloch-title bloch-desc">
          <title id="bloch-title">Schematic Bloch-ball state space</title>
          <desc id="bloch-desc">A unit ball with axes, an interior trajectory and marked limiting states, representing the density-matrix geometry studied for two by two complex matrices.</desc>
          <defs>
            <radialGradient id="blochSurface" cx="34%" cy="28%" r="72%">
              <stop offset="0%" stop-color="#9bd8d0" stop-opacity="0.36"/>
              <stop offset="100%" stop-color="#3d8390" stop-opacity="0.08"/>
            </radialGradient>
            <linearGradient id="blochTrace" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#f2c58d"/>
              <stop offset="100%" stop-color="#78c9c1"/>
            </linearGradient>
            <marker id="blochArrow" markerWidth="7" markerHeight="7" refX="5" refY="3" orient="auto">
              <path d="M0,0 L6,3 L0,6" fill="none" stroke="#dcece7" stroke-width="1"/>
            </marker>
          </defs>
          <g fill="none" stroke-linecap="round">
            <circle cx="215" cy="157" r="112" fill="url(#blochSurface)" stroke="#9bcac2" stroke-opacity=".74" stroke-width="1.5"/>
            <ellipse cx="215" cy="157" rx="110" ry="31" stroke="#9bcac2" stroke-opacity=".65" stroke-dasharray="4 6"/>
            <path d="M105 157 A110 31 0 0 0 325 157" stroke="#9bcac2" stroke-opacity=".8" stroke-width="1.1"/>
            <path d="M215 45 C155 83 155 231 215 269" stroke="#9bcac2" stroke-opacity=".42"/>
            <path d="M215 45 C275 83 275 231 215 269" stroke="#9bcac2" stroke-opacity=".42"/>
            <path d="M215 157 L346 157" stroke="#dcece7" stroke-opacity=".78" marker-end="url(#blochArrow)"/>
            <path d="M215 157 L160 65" stroke="#dcece7" stroke-opacity=".62" marker-end="url(#blochArrow)"/>
            <path d="M215 157 L215 25" stroke="#dcece7" stroke-opacity=".78" marker-end="url(#blochArrow)"/>
            <path d="M134 208 C150 120 242 82 282 132 S276 216 229 198 S175 125 199 107" stroke="url(#blochTrace)" stroke-width="3.5"/>
          </g>
          <g fill="#f2c58d" stroke="#102b37" stroke-width="2">
            <circle cx="134" cy="208" r="5.5"/>
            <circle cx="199" cy="107" r="5.5"/>
          </g>
          <circle cx="215" cy="157" r="4" fill="#e5f1ec"/>
          <g fill="#e5f1ec" font-family="DM Mono, monospace" font-size="12">
            <text x="352" y="160">rₓ</text>
            <text x="145" y="55">rᵧ</text>
            <text x="223" y="24">r𝓏</text>
            <text x="223" y="174" fill="#a9c4c1">I / 2</text>
            <text x="88" y="231" fill="#f2c58d">ρ₋</text>
            <text x="204" y="93" fill="#f2c58d">ρ₊</text>
            <text x="279" y="286" fill="#a9c4c1">Tr ρ = 1</text>
          </g>
        </svg>
        <div class="physics-hero-figure__caption">Schematic state-space geometry · M₂(ℂ)</div>
      </div>
      <h2>From matrices to quantum-state geometry</h2>
      <p>Trace-normalised density matrices turn matrix evolution into trajectories inside the Bloch ball, where spectral and Jordan structure has a geometric interpretation.</p>
      <div class="academic-aside-rule"></div>
      <span class="academic-aside-foot">Algebra <span>×</span> Dynamics <span>×</span> Geometry</span>
    </aside>
  </div>
  <div class="academic-hero__footer">
    <span>Finite groups: ℤ₆ and S₃</span>
    <span>Matrix algebra: M₂(ℂ)</span>
    <span>State space: Bloch ball</span>
  </div>
</section>

<section class="academic-section">
  <div class="academic-section__heading">
    <p class="academic-eyebrow">Research directions</p>
    <h2>Four connected mathematical themes</h2>
    <p class="academic-muted">The emphasis is on explicit finite-dimensional models: making abstract geometric ideas concrete enough to calculate, visualise and compare with familiar physical structures.</p>
  </div>
  <div class="academic-card-grid">
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">01 · GEOMETRY</span>
      <h3>Finite noncommutative spaces</h3>
      <p>Function algebras on finite groups, left-covariant differential calculi and Cayley graphs provide discrete models in which differential forms, vector fields and metrics can be constructed algebraically.</p>
      <a href="{{ '/research/' | relative_url }}">Research details <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">02 · DYNAMICS</span>
      <h3>Gradient flows and spectra</h3>
      <p>Unitary and non-unitary Morse-type flows lead to different dynamical behaviour. Matrix exponentials, eigenvalues and Jordan blocks help explain oscillation, growth and asymptotic states.</p>
      <a href="{{ '/research/' | relative_url }}">Research details <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">03 · QUANTUM STRUCTURE</span>
      <h3>Density matrices and the Bloch ball</h3>
      <p>The matrix algebra M₂(ℂ) gives a simple setting for studying normalised positive states, mixed-state geometry and von Neumann entropy under a non-unitary evolution.</p>
      <a href="{{ '/thesis/' | relative_url }}">Thesis overview <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">04 · DIFFERENTIAL STRUCTURE</span>
      <h3>Critical states and Hessians</h3>
      <p>GNS Hilbert spaces provide state-dependent tangent and cotangent constructions. At a critical state, the resulting Hessian has useful connection-independence and symmetry properties.</p>
      <a href="{{ '/thesis/' | relative_url }}">Thesis overview <span aria-hidden="true">→</span></a>
    </article>
  </div>
</section>

<section class="academic-equation-band">
  <div>
    <p class="academic-eyebrow">A recurring mathematical picture</p>
    <h2>Linear evolution, nonlinear state geometry</h2>
    <p>A finite-dimensional flow can be solved at the level of amplitudes and then interpreted geometrically after normalisation.</p>
  </div>
  <div class="academic-equation-band__formula" aria-label="rho of t equals e of t e dagger of t divided by the trace of e of t e dagger of t">
    ρ(t) = ee† / Tr(ee†)
    <span>positive · trace one · state space</span>
  </div>
</section>

<section class="academic-section academic-section--split">
  <div>
    <p class="academic-eyebrow">Beyond research</p>
    <h2>Teaching and academic community</h2>
  </div>
  <div>
    <p>I teach and support students across mathematics, mathematical physics and engineering-related subjects. I also contribute to mathematics outreach in Wales and to postgraduate academic life.</p>
    <div class="academic-link-list">
      <a href="{{ '/teaching/' | relative_url }}">Teaching and modules <span>↗</span></a>
      <a href="{{ '/talks/' | relative_url }}">Research talks <span>↗</span></a>
      <a href="{{ '/outreach/' | relative_url }}">Outreach and academic service <span>↗</span></a>
    </div>
  </div>
</section>

<section class="academic-contact-band">
  <div>
    <p class="academic-eyebrow">Get in touch</p>
    <h2>For research, teaching or academic enquiries</h2>
    <p>I'm happy to hear from researchers, students and colleagues working in related areas.</p>
  </div>
  <a class="academic-button academic-button--light" href="mailto:manab.mukherjee@swansea.ac.uk">Email me <span aria-hidden="true">↗</span></a>
</section>
