---
layout: about
title: Home
permalink: /
subtitle: Mathematical Physics · Noncommutative Geometry · Hopf Algebras · Quantum Information · Quantum Dynamics
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<section class="academic-hero">
  <div class="academic-hero__topline">
    <span class="academic-kicker">Mathematical Physics · Noncommutative Geometry · Hopf Algebras · Quantum Information · Quantum Dynamics</span>
    <span class="academic-location">Swansea · Wales, UK</span>
  </div>
  <div class="academic-hero__grid">
    <div class="academic-hero__main">
      <p class="academic-eyebrow">Academic profile</p>
      <h1>Manab <span>Mukherjee</span></h1>
      <p class="academic-lede">My interests lie across mathematical and theoretical physics, particularly quantum dynamics, quantum information and the geometry of quantum states, as well as geometric approaches to spacetime and the interplay between noncommutative and complex geometry.</p>
      <p class="academic-intro">My MSc by Research studied Morse-type dynamics in noncommutative geometry through finite-group differential calculi, bimodules, matrix flows and quantum-state geometry. Building on this background, I am exploring how vector-field-generated quantum flows can be formulated on Hopf algebras equipped with left-covariant differential calculi. A gradient vector field recovers a Morse-type flow as a special case. The thesis work on density matrices, the Bloch ball and entropy also provides a natural connection to quantum information. A second developing direction examines KSGNS modules for completely positive maps and the role of bimodule connections in formulating state evolution.</p>
      <div class="academic-actions">
        <a class="academic-button academic-button--primary" href="{{ '/research/' | relative_url }}">Explore research</a>
        <a class="academic-button academic-button--secondary" href="{{ '/assets/pdf/Academic_CV%20(2).pdf' | relative_url }}">Download CV <span aria-hidden="true">↗</span></a>
      </div>
    </div>
    <aside class="academic-hero__aside academic-hero__aside--physics" aria-label="Mathematical and quantum geometry">
      <span class="academic-aside-label">Geometry of quantum states</span>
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
        <div class="physics-hero-figure__caption">A geometric representation of normalised quantum states</div>
      </div>
      <h2>From algebra to state-space geometry</h2>
      <p>Trace-normalised density matrices turn matrix evolution into trajectories inside the Bloch ball, where spectral and Jordan structure has a geometric interpretation.</p>
      <div class="physics-nc-figure">
        <svg viewBox="0 0 320 104" role="img" aria-label="Schematic directed graph representing algebraic directions in a differential calculus">
          <g fill="none" stroke="#78c9c1" stroke-width="1.5" stroke-linecap="round">
            <path d="M38 52 L87 18 L145 25 L202 52 L145 79 L87 86 Z"/>
            <path d="M38 52 L145 25 M87 18 L145 79 M145 25 L87 86 M87 86 L202 52" stroke-dasharray="3 4"/>
            <path d="M87 18 L145 25 M145 25 L202 52 M202 52 L145 79" stroke="#f2c58d"/>
          </g>
          <g fill="#f2c58d" stroke="#102b37" stroke-width="2">
            <circle cx="38" cy="52" r="5"/>
            <circle cx="87" cy="18" r="5"/>
            <circle cx="145" cy="25" r="5"/>
            <circle cx="202" cy="52" r="5"/>
            <circle cx="145" cy="79" r="5"/>
            <circle cx="87" cy="86" r="5"/>
          </g>
          <g fill="#e5f1ec" font-family="DM Mono, monospace" font-size="10">
            <text x="224" y="37">d f</text>
            <text x="224" y="53">algebraic</text>
            <text x="224" y="67">directions</text>
          </g>
        </svg>
        <div class="physics-nc-figure__formula">\(\displaystyle df = \sum_{a\in\mathcal{C}}\bigl(R_a(f)-f\bigr)e_a\)</div>
        <div class="physics-nc-figure__caption">A finite-group example of a noncommutative differential</div>
      </div>
      <div class="academic-aside-rule"></div>
      <span class="academic-aside-foot">Algebra <span>×</span> Geometry <span>×</span> Dynamics</span>
    </aside>
  </div>
  <div class="academic-hero__footer">
    <span>Mathematical physics</span>
    <span>Quantum information</span>
    <span>Quantum dynamics</span>
  </div>
</section>

<section class="academic-section">
  <div class="academic-section__heading">
    <p class="academic-eyebrow">Research directions</p>
    <h2>Research directions</h2>
    <p class="academic-muted">My research profile includes a completed finite-dimensional thesis on noncommutative Morse-type dynamics and two developing directions: Hopf-algebraic quantum flows and KSGNS modules for completely positive maps.</p>
  </div>
  <div class="academic-card-grid">
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">01 · MSc BY RESEARCH</span>
      <h3>Noncommutative Morse theory</h3>
      <p>The thesis develops explicit examples using finite groups, left-covariant differential calculi, bimodules and Hermitian metrics. It studies algebraic gradient flows, spectral and Jordan structure, GNS geometry, the noncommutative Hessian and quantum-state geometry.</p>
      <a href="{{ '/thesis/' | relative_url }}">Thesis overview <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">02 · DEVELOPING DIRECTION</span>
      <h3>Quantum flows on Hopf algebras</h3>
      <p>I am exploring how the standard flow generated by a vector field can be formulated on Hopf algebras equipped with left-covariant differential calculi. The gradient case connects this direction to the Morse-type dynamics studied in my thesis.</p>
      <a href="{{ '/research/' | relative_url }}">Research details <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">03 · DEVELOPING DIRECTION</span>
      <h3>CP maps and KSGNS modules</h3>
      <p>I am exploring the KSGNS construction for completely positive maps between \(C^*\)-algebras, focusing on associated Hilbert modules and the possibility of formulating evolution through suitable bimodule connections.</p>
      <a href="{{ '/research/' | relative_url }}">Research details <span aria-hidden="true">→</span></a>
    </article>
  </div>
</section>

<section class="academic-equation-band">
  <div>
    <p class="academic-eyebrow">A recurring mathematical picture</p>
    <h2>Linear evolution, nonlinear state geometry</h2>
    <p>A finite-dimensional flow can be solved at the level of amplitudes and then interpreted geometrically after normalisation.</p>
  </div>
  <div class="academic-equation-band__formula" aria-label="rho of t equals e of t times the adjoint of e of t, divided by the trace of that product">
    \[
    \rho(t)=\frac{e(t)e(t)^\dagger}{\operatorname{Tr}\!\left(e(t)e(t)^\dagger\right)}
    \]
    <span>positive · trace one · state space</span>
  </div>
</section>

<section class="academic-section academic-section--split">
  <div>
    <p class="academic-eyebrow">Research outlook</p>
    <h2>Wider interests in mathematical physics</h2>
  </div>
  <div>
    <p>My current work develops from noncommutative geometry into Hopf-algebraic dynamics and the module structures associated with completely positive maps. I am also interested in how differential-geometric and algebraic structures can inform questions about spacetime, curvature and quantum geometry, particularly where classical geometric ideas meet noncommutative or deformed spacetime models. The tools I have worked with—including differential calculi, bimodules, metrics, connections and geometric flows—provide mathematical points of contact with these questions. I am drawn as well to complex-geometric approaches to mathematical physics, including the structures underlying twistor theory, and to the possibility of relating such approaches to noncommutative geometry and Hopf-algebraic symmetry. These are directions I would like to understand and explore alongside my continuing interests in quantum information, quantum-state geometry and quantum dynamics.</p>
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
