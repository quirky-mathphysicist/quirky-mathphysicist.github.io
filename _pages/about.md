---
layout: about
title: Home
permalink: /
subtitle: Mathematical Physics · Theoretical Physics · Geometry and Dynamics
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<section class="academic-hero">
  <div class="academic-hero__topline">
    <span class="academic-kicker">Mathematics · Geometry · Physical dynamics</span>
    <span class="academic-location">Swansea · Wales, UK</span>
  </div>
  <div class="academic-hero__grid">
    <div class="academic-hero__main">
      <p class="academic-eyebrow">Academic profile</p>
      <h1>Manab <span>Mukherjee</span></h1>
      <p class="academic-lede">I am interested in mathematical and theoretical physics, particularly in the ways geometry, algebra and dynamical systems can be used to understand quantum and other physical structures.</p>
      <p class="academic-intro">My MSc by Research explored Morse-type dynamics in noncommutative geometry, bringing together differential calculi, operator and matrix methods, and the geometry of quantum states. My current interests extend to quantum flows on Hopf algebras and completely positive maps through the KSGNS construction. I am also keen to develop in related areas of mathematical and theoretical physics.</p>
      <div class="academic-actions">
        <a class="academic-button academic-button--primary" href="{{ '/research/' | relative_url }}">Explore research</a>
        <a class="academic-button academic-button--secondary" href="{{ '/assets/pdf/Academic_CV%20(1).pdf' | relative_url }}">Download CV <span aria-hidden="true">↗</span></a>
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
        <div class="physics-nc-figure__formula">d f = Σ (Rₐ(f) − f)eₐ</div>
        <div class="physics-nc-figure__caption">A finite-group example of a noncommutative differential</div>
      </div>
      <div class="academic-aside-rule"></div>
      <span class="academic-aside-foot">Algebra <span>×</span> Geometry <span>×</span> Dynamics</span>
    </aside>
  </div>
  <div class="academic-hero__footer">
    <span>Mathematical physics</span>
    <span>Quantum structures</span>
    <span>Geometric and algebraic methods</span>
  </div>
</section>

<section class="academic-section">
  <div class="academic-section__heading">
    <p class="academic-eyebrow">Research directions</p>
    <h2>Geometry, algebra and dynamics</h2>
    <p class="academic-muted">My work has grown from explicit noncommutative-geometric models towards broader questions about quantum flows, operator-algebraic structures and the mathematical description of evolving states.</p>
  </div>
  <div class="academic-card-grid">
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">01 · GEOMETRY</span>
      <h3>Noncommutative differential geometry</h3>
      <p>Differential calculi, bimodules, connections and metrics provide algebraic versions of familiar geometric structures, with finite-dimensional examples that can be analysed explicitly.</p>
      <a href="{{ '/research/' | relative_url }}">Research background <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">02 · QUANTUM DYNAMICS</span>
      <h3>Vector fields and quantum flows</h3>
      <p>I am exploring how flows generated by vector fields extend to Hopf algebras equipped with left-covariant differential calculi, with gradient flows giving a Morse-type special case.</p>
      <a href="{{ '/research/' | relative_url }}">Current directions <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">03 · OPERATOR ALGEBRAS</span>
      <h3>Completely positive maps and KSGNS</h3>
      <p>The KSGNS construction offers a module-based way to study completely positive maps and to generalise the description of time-dependent states.</p>
      <a href="{{ '/research/' | relative_url }}">Current directions <span aria-hidden="true">→</span></a>
    </article>
    <article class="academic-card academic-card--physics">
      <span class="academic-card__number">04 · MATHEMATICAL PHYSICS</span>
      <h3>Quantum states and geometric methods</h3>
      <p>My thesis examined how matrix evolution, spectral properties and Jordan structure are reflected in the geometry and entropy of normalised quantum states.</p>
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
    <p class="academic-eyebrow">Research outlook</p>
    <h2>Open to related questions in mathematical physics</h2>
  </div>
  <div>
    <p>I am interested in doctoral research that brings mathematical structure to physical questions. Alongside noncommutative geometry and quantum dynamics, I am open to related work in differential geometry, operator algebras, quantum theory, mathematical methods for physical systems and other areas where geometry, algebra and dynamics meet.</p>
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
