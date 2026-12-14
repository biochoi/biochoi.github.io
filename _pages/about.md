---
layout: about
title: Home
permalink: /
subtitle: 

profile: false

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<style>
  /* BioMolE Lab | Gallery */
  .bm-lead {
    display: grid;
    grid-template-columns: minmax(0, 1fr) min(30%, 267px);
    column-gap: 1rem;
    align-items: start;
  }
  .bm-intro { min-width: 0; }
  .bm-spot {
    --bm-navy: var(--joinus-accent, #1a3a6b);
    box-sizing: border-box;
    width: 100%;
    max-width: 267px;
    min-width: 0;
    margin: 7.5rem 0 0;
    justify-self: end;
    font-family: inherit;
    color: var(--bm-navy);
  }
  .bm-stage {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    touch-action: pan-y pinch-zoom;
  }
  .bm-spot .bm-paper,
  .bm-spot .bm-paper:visited {
    min-width: 0;
    grid-area: 1 / 1;
    display: block;
    text-align: center;
    text-decoration: none;
    color: inherit;
    opacity: 0;
    pointer-events: none;
    transition: opacity .75s ease;
  }
  .bm-spot .bm-paper[aria-hidden="false"] {
    pointer-events: auto;
    opacity: 1;
    z-index: 1;
  }
  .bm-shot {
    display: block;
    position: relative;
    box-sizing: border-box;
    width: 100%;
    aspect-ratio: 1;
    overflow: hidden;
    background: #fff;
    border-radius: 4px;
    box-shadow: 0 0 0 1px rgba(36, 55, 76, .12);
  }
  .bm-shot img {
    position: absolute;
    display: block;
    width: 100%;
    max-width: none;
    height: 100%;
    inset: 0;
    margin: 0;
    padding: 0;
    object-fit: contain;
    pointer-events: none;
    user-select: none;
  }
  .bm-shot.bm-tyr img {
    width: 92%;
    height: 92%;
    inset: 4%;
    clip-path: polygon(10% 0, 100% 0, 100% 100%, 0 100%, 0 6%, 10% 6%);
  }
  /* 연구실 원본 도판의 오른쪽 생물반응기를 정사각형 안에 표시 */
  .bm-shot.bm-fluid img {
    inset: auto;
    width: calc(1400 / 439 * 100%);
    height: auto;
    left: calc(-622 / 439 * 100%);
    top: calc(-241 / 439 * 100%);
  }
  .bm-label, .bm-cite { display: block; }
  .bm-label {
    font-size: 1rem;
    line-height: 1.35;
    font-weight: 700;
    letter-spacing: -.015em;
    margin-top: .68rem;
  }
  .bm-cite {
    font-size: .875rem;
    line-height: 1.4;
    color: var(--global-text-color, #24354b);
    opacity: .82;
    margin-top: .18rem;
  }
  .bm-spot .bm-paper:hover, .bm-spot .bm-paper:focus-visible { text-decoration: none; }
  .bm-spot .bm-paper:hover .bm-label, .bm-spot .bm-paper:focus-visible .bm-label {
    text-decoration: underline;
    text-underline-offset: .18em;
  }
  .bm-controls {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-top: .25rem;
  }
  .bm-pager { display: flex; align-items: center; }
  .bm-pager::after {
    content: "";
    height: .8rem;
    width: 1px;
    background: currentColor;
    opacity: .21;
    margin: 0 .32rem;
  }
  .bm-spot button {
    box-sizing: border-box;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-width: 32px;
    min-height: 32px;
    margin: 0;
    padding: 0;
    color: inherit;
    background: none;
    border: 0;
    cursor: pointer;
    touch-action: manipulation;
  }
  .bm-spot button:focus-visible, .bm-spot a:focus-visible {
    outline: 2px solid var(--bm-navy);
    outline-offset: 2px;
  }
  .bm-pager button::before {
    content: "";
    width: 7px;
    height: 7px;
    border-radius: 5px;
    background: currentColor;
    opacity: .33;
    transition: width .3s ease;
  }
  .bm-pager button:hover::before { opacity: .7; }
  .bm-pager button[aria-current="true"]::before { width: 19px; opacity: 1; }
  .bm-spot .bm-switch { opacity: .68; }
  .bm-spot .bm-switch:hover, .bm-spot .bm-switch:focus-visible { opacity: 1; }
  .bm-switch::before {
    content: "";
    box-sizing: border-box;
    width: 8px;
    height: 10px;
    border-left: 2.5px solid currentColor;
    border-right: 2.5px solid currentColor;
  }
  .bm-switch[data-paused="true"]::before {
    width: 0;
    height: 0;
    border: 6px solid transparent;
    border-right: 0;
    border-left: 10px solid currentColor;
  }
  @media (min-width: 768px) {
    .home-brand { display: flex; flex-wrap: wrap; align-items: center; gap: 1.5rem; }
    .home-brand > div { margin-top: 0; }
  }
  @media (max-width: 767.98px) {
    .bm-lead { display: flex; flex-direction: column; }
    .bm-intro { display: contents; }
    .bm-branding { order: 1; width: 100%; }
    .bm-spot { order: 2; margin: 0 auto 1.5rem; align-self: center; }
    .bm-text { order: 3; width: 100%; }
    .bm-spot button { min-width: 38px; min-height: 38px; }
  }
  @media (prefers-reduced-motion: reduce) {
    .bm-spot .bm-paper, .bm-spot .bm-pager button::before { transition: none; }
  }

  /* ══════════════════════════════════════════════════════════
   * 섹션 제목 — 학술지 목차의 괘선 조판
   *
   *   .home-head          → 본문에 직접 작성한 Research 제목
   *   .post article > h2  → 테마가 생성하는 News /
   *                          Selected publications 제목
   *
   * 두 선택자가 같은 선언을 공유하므로 세 제목이 동일하게 보입니다.
   * ══════════════════════════════════════════════════════════ */

  .home-head,
  .post article > h2 {
    clear: both;
    max-width: none;
    margin: 3.5rem 0 0;
    padding-bottom: 0.7rem;
    border-bottom: 2px solid var(--joinus-accent, #1a3a6b);
    color: var(--joinus-accent, #1a3a6b);
    font-size: 1.6rem;
    font-weight: 700;
    letter-spacing: -0.01em;
    line-height: 1.25;
    text-align: left;
  }

  /* 테마가 만든 제목은 소문자로 출력됩니다. */
  .post article > h2 {
    text-transform: capitalize;
  }

  .post article > h2 > a {
    text-decoration: none;
  }

  /* 국문 부제 — 영문 제목과 같은 줄에 나란히 */
  .home-head-ko,
  .post article > h2 > a::after {
    margin-left: 0.65rem;
    color: var(--global-text-color-light);
    font-size: 0.95rem;
    font-weight: 400;
    letter-spacing: 0;
    text-transform: none;
    white-space: nowrap;
  }

  .post article > h2 > a[href$="/news/"]::after {
    content: "소식";
  }

  .post article > h2 > a[href$="/publications/"]::after {
    content: "대표 논문";
  }

  /* ══════════════════════════════════════════════════════════
   * Research — 가로 띠 조판
   * ══════════════════════════════════════════════════════════ */

  .home-research {
    clear: both;
    width: 100%;
    margin: 3.5rem 0 0;
  }

  .home-research .home-head {
    margin-top: 0;
  }

  .home-areas {
    width: 100%;
    border-bottom: 1px solid var(--global-divider-color, #e0e0e0);
  }

  .home-area,
  .home-area:visited {
    display: grid;
    grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr);
    gap: 0.6rem 2.5rem;
    align-items: start;
    box-sizing: border-box;
    padding: 1.35rem 0;
    border-top: 1px solid var(--global-divider-color, #e0e0e0);
    color: inherit;
    text-decoration: none;
  }

  .home-area:first-child {
    padding-top: 1.6rem;
    border-top: none;
  }

  .home-area-title {
    margin: 0;
    color: var(--joinus-accent, #1a3a6b);
    font-size: 1.02rem;
    font-weight: 700;
    line-height: 1.45;
  }

  .home-area-desc {
    margin: 0;
    color: var(--global-text-color-light);
    font-size: 0.92rem;
    line-height: 1.7;
  }

  .home-area:hover,
  .home-area:focus-visible {
    color: inherit;
    text-decoration: none;
  }

  .home-area:hover .home-area-title,
  .home-area:focus-visible .home-area-title {
    text-decoration: underline;
    text-underline-offset: 4px;
  }

  .home-area:focus-visible {
    outline: 2px solid var(--global-theme-color, #1a4d3e);
    outline-offset: 2px;
  }

  .home-research-more {
    margin: 1.6rem 0 0;
    font-size: 0.92rem;
  }

  .home-research-more a {
    color: var(--global-theme-color, #1a4d3e);
    font-weight: 600;
    text-decoration: none;
  }

  .home-research-more a:hover {
    text-decoration: underline;
    text-underline-offset: 4px;
  }

  /* ══════════════════════════════════════════════════════════
   * News / Selected publications 본문 여백
   * ══════════════════════════════════════════════════════════ */

  .post article > h2 + * {
    margin-top: 1.5rem;
  }

  /* ══════════════════════════════════════════════════════════
   * Join Us — 상자가 아닌 괘선 밴드
   * ══════════════════════════════════════════════════════════ */

  .home-joinus {
    clear: both;
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    align-items: center;
    gap: 1.2rem 2.5rem;
    width: 100%;
    box-sizing: border-box;
    margin: 3.5rem 0 0rem;
    padding: 1.7rem 0;
    border-top: 1px solid var(--global-divider-color, #e0e0e0);
    border-bottom: 1px solid var(--global-divider-color, #e0e0e0);
  }

  .home-joinus-title {
    margin: 0 0 0.45rem;
    color: var(--joinus-accent, #1a3a6b);
    font-size: 1.08rem;
    font-weight: 700;
    line-height: 1.45;
  }

  .home-joinus-text {
    margin: 0;
    color: var(--global-text-color-light);
    font-size: 0.93rem;
    line-height: 1.6;
  }

  .home-joinus-button,
  .home-joinus-button:visited {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 44px;
    padding: 0.75rem 1.4rem;
    border: 2px solid var(--global-theme-color, #1a4d3e);
    border-radius: 8px;
    color: var(--global-theme-color, #1a4d3e);
    font-size: 0.92rem;
    font-weight: 600;
    line-height: 1.2;
    text-decoration: none;
    white-space: nowrap;
    transition:
      background-color 0.2s ease,
      color 0.2s ease;
  }

  .home-joinus-button:hover,
  .home-joinus-button:focus-visible {
    background-color: var(--global-theme-color, #1a4d3e);
    color: var(--global-hover-text-color, #ffffff);
    text-decoration: none;
  }

  .home-joinus-button:focus-visible {
    outline: 2px solid var(--global-theme-color, #1a4d3e);
    outline-offset: 3px;
  }

  /* ══════════════════════════════════════════════════════════
   * 반응형
   * ══════════════════════════════════════════════════════════ */

  @media (max-width: 850px) {
    .home-area {
      grid-template-columns: 1fr;
      gap: 0.5rem;
      padding: 1.3rem 0;
    }

    .home-area:first-child {
      padding-top: 1.4rem;
    }

    .home-joinus {
      grid-template-columns: 1fr;
    }

    .home-joinus-button {
      justify-self: start;
    }
  }

  @media (max-width: 520px) {
    .home-head,
    .post article > h2 {
      font-size: 1.4rem;
    }

    .home-head-ko,
    .post article > h2 > a::after {
      font-size: 0.88rem;
    }

    .home-joinus-button {
      width: 100%;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .home-joinus-button {
      transition: none;
    }
  }

  @media (max-width: 767.98px) {
    .home-brand > img {
      color-scheme: only light;
      background: #fff linear-gradient(#fff, #fff) !important;
    }
  }
</style>

<div markdown="0" class="bm-lead">
  <div class="bm-intro">
    <div class="bm-branding">
<div class="home-brand" style="margin-bottom: 2rem;">
  <img
    src="/assets/img/Logo.png"
    alt="BioMolE Lab Logo"
    style="display: block; width: 100%; max-width: 230px; height: auto; background: #ffffff; padding: 0.6rem; border-radius: 6px;"
  >
  <div style="font-size: 1.05rem; color: var(--global-text-color-light); line-height: 1.5; margin-top: 0.9rem;">
    Dept. of Chem. Eng. &amp; Appl. Chem.<br>
    Chungnam National University
  </div>
</div>

<div style="font-size: 1.55rem; font-weight: 700; line-height: 1.3; color: var(--joinus-accent, #1a3a6b); margin-bottom: 0.5rem;">
  Designing Biomolecules. Engineering Biosystems.
</div>

<div style="font-size: 1.15rem; font-weight: 400; color: var(--global-text-color-light); line-height: 1.5; margin-bottom: 2rem;">
  From molecular interactions and biomolecular organization to catalysis, transport, and bioprocesses.
</div>
    </div>
    <div class="bm-text">
<p>At the <strong>BioMolE Lab</strong>, we study how protein sequences and the resulting molecular interactions influence protein function, biomolecular condensate formation, and interfacial reorganization. We also examine how the resulting microenvironments affect molecular organization and enzyme activity.</p>
<p>Based on this understanding, we develop functional biomaterials and engineer enzymes for biocatalysis and bioprocess applications.</p>
<p
  lang="ko"
  style="
    margin: 1.35rem 0 0;
    color: var(--global-text-color);
    font-size: 0.96rem;
    line-height: 1.8;
    word-break: keep-all;
  "
>
  충남대학교 생체분자공학연구실은 단백질 서열과 이에 따른 분자 간 상호작용이 단백질 기능, 생체분자 응축, 계면 재구성에 미치는 영향을 연구합니다.
  이를 바탕으로 기능성 생체소재와 생촉매를 개발하고, 생물공정 분야로 응용을 확장하고 있습니다.
</p>
    </div>
  </div>
  <section class="bm-spot" id="bm-highlights" data-interval="7000" aria-label="Featured research" aria-roledescription="carousel">
    <div class="bm-stage">
      <a class="bm-paper" aria-hidden="false" href="https://doi.org/10.1016/j.colsurfb.2026.116156" target="_blank" rel="noopener noreferrer" title="GG1234/bhBMP-2 condensates · Han et al. · 논문 열기">
        <span class="bm-shot">
          <img src="{{ '/assets/img/bm-droplets.webp' | relative_url }}" width="420" height="410" alt="GG1234/bhBMP-2 condensates under bright-field and dual-color fluorescence microscopy" loading="eager">
        </span>
        <span class="bm-label">Biomolecular Condensates</span>
        <span class="bm-cite">Han et al. · <i>Colloids Surf. B</i></span>
      </a>
      <a class="bm-paper" aria-hidden="true" tabindex="-1" href="https://doi.org/10.1016/j.ijbiomac.2025.144669" target="_blank" rel="noopener noreferrer" title="Tyr-CNK · Lee et al. · 논문 열기">
        <span class="bm-shot bm-tyr">
          <img src="{{ '/assets/img/bm-tyrcnk.png' | relative_url }}" width="605" height="605" alt="Crystal structure of the archaeal tyrosinase Tyr-CNK" loading="eager">
        </span>
        <span class="bm-label">Enzyme Engineering</span>
        <span class="bm-cite">Lee et al. · <i>Int. J. Biol. Macromol.</i></span>
      </a>
      <a class="bm-paper" aria-hidden="true" tabindex="-1" href="https://doi.org/10.1186/s13036-026-00761-7" target="_blank" rel="noopener noreferrer" title="Bionanofluids for methane bioconversion · Kang et al. · 논문 열기">
        <span class="bm-shot bm-fluid">
          <img src="{{ '/assets/img/bm-nanofluid.jpg' | relative_url }}" width="1400" height="1920" alt="Lab illustration of bionanofluid-assisted gas–liquid mass transfer in a bioreactor" loading="eager">
        </span>
        <span class="bm-label">Bioprocess Engineering</span>
        <span class="bm-cite">Kang et al. · <i>J. Biol. Eng.</i></span>
      </a>
    </div>
    <div class="bm-controls">
      <div class="bm-pager" role="group" aria-label="Select a research highlight">
        <button type="button" aria-label="1. Biomolecular Condensates" title="Biomolecular Condensates" aria-current="true"></button>
        <button type="button" aria-label="2. Enzyme Engineering" title="Enzyme Engineering" aria-current="false"></button>
        <button type="button" aria-label="3. Bioprocess Engineering" title="Bioprocess Engineering" aria-current="false"></button>
      </div>
      <button type="button" class="bm-switch" aria-label="Pause slideshow" title="일시정지" data-paused="false"></button>
    </div>
  </section>
</div>

<script>
(function () {
  const root = document.getElementById('bm-highlights');
  if (!root) return;
  const stage = root.querySelector('.bm-stage');
  const slides = Array.from(root.querySelectorAll('.bm-paper'));
  const dots = Array.from(root.querySelectorAll('.bm-pager button'));
  const toggle = root.querySelector('.bm-switch');
  const motion = window.matchMedia('(prefers-reduced-motion: reduce)');
  const delay = Number(root.dataset.interval) || 7000;
  let index = 0, timer, touch;
  let paused = motion.matches, hovering = false, visible = true;
  function schedule() {
    clearTimeout(timer);
    if (!paused && !hovering && visible && !document.hidden && !stage.contains(document.activeElement)) {
      timer = setTimeout(function () { show(index + 1); }, delay);
    }
  }
  function show(n) {
    index = (n + slides.length) % slides.length;
    slides.forEach(function (link, i) {
      link.tabIndex = i === index ? 0 : -1;
      link.setAttribute('aria-hidden', String(i !== index));
      dots[i].setAttribute('aria-current', String(i === index));
    });
    schedule();
  }
  function pause(value) {
    paused = value;
    toggle.dataset.paused = String(paused);
    toggle.title = paused ? '자동 재생' : '일시정지';
    toggle.setAttribute('aria-label', paused ? 'Start slideshow' : 'Pause slideshow');
    schedule();
  }
  toggle.addEventListener('click', function () { pause(!paused); });
  dots.forEach(function (dot, i) {
    dot.addEventListener('click', function () { show(i); });
  });
  root.addEventListener('keydown', function (e) {
    if (e.key !== 'ArrowRight' && e.key !== 'ArrowLeft') return;
    e.preventDefault();
    const next = (index + (e.key === 'ArrowRight' ? 1 : -1) + slides.length) % slides.length;
    dots[next].focus({preventScroll: true});
    show(next);
  });
  stage.addEventListener('pointerenter', function (e) {
    if (e.pointerType === 'mouse') { hovering = true; schedule(); }
  });
  stage.addEventListener('pointerleave', function () { hovering = false; schedule(); });
  stage.addEventListener('focusin', schedule);
  stage.addEventListener('focusout', function () { requestAnimationFrame(schedule); });
  stage.addEventListener('touchstart', function (e) {
    touch = e.touches.length === 1 ? e.touches[0] : null;
    clearTimeout(timer);
  }, {passive: true});
  stage.addEventListener('touchend', function (e) {
    if (touch) {
      const dx = e.changedTouches[0].clientX - touch.clientX;
      const dy = e.changedTouches[0].clientY - touch.clientY;
      if (Math.abs(dx) > 42 && Math.abs(dx) > 1.5 * Math.abs(dy)) {
        if (e.cancelable) e.preventDefault();
        show(index + (dx < 0 ? 1 : -1));
      }
    }
    touch = null;
    schedule();
  }, {passive: false});
  stage.addEventListener('touchcancel', function () { touch = null; schedule(); });
  document.addEventListener('visibilitychange', schedule);
  if (motion.addEventListener) motion.addEventListener('change', function (e) { pause(e.matches); });
  if ('IntersectionObserver' in window) {
    new IntersectionObserver(function (entries) {
      visible = entries[0].isIntersecting;
      schedule();
    }).observe(root);
  }
  pause(paused);
})();
</script>

<section markdown="0" class="home-research" aria-labelledby="home-research-title">
  <h2 class="home-head" id="home-research-title">
    Research<span class="home-head-ko" lang="ko">연구 분야</span>
  </h2>

  <div class="home-areas">
    <a class="home-area" href="{{ '/research/' | relative_url }}#condensates-biomaterials">
      <h3 class="home-area-title">
        Biomolecular Condensates &amp; Functional Biomaterials
      </h3>
      <p class="home-area-desc">
        How protein sequence and molecular interactions control coacervation,
        compartment formation, and interfacial organization.
      </p>
    </a>

    <a class="home-area" href="{{ '/research/' | relative_url }}#enzyme-engineering">
      <h3 class="home-area-title">
        Enzyme Discovery &amp; Engineering
      </h3>
      <p class="home-area-desc">
        Discovering and engineering enzymes for selective biocatalysis and
        compartmentalized reaction systems.
      </p>
    </a>

    <a class="home-area" href="{{ '/research/' | relative_url }}#biointerfaces-bioprocesses">
      <h3 class="home-area-title">
        Biointerfaces, Mass Transfer &amp; Bioprocess Engineering
      </h3>
      <p class="home-area-desc">
        Understanding transport limitations and engineering biological
        processes for improved performance.
      </p>
    </a>
  </div>

  <p class="home-research-more">
    <a href="{{ '/research/' | relative_url }}">All research areas</a>
  </p>
</section>

<section markdown="0" class="home-joinus" aria-labelledby="home-joinus-title">
  <div>
    <h2 class="home-joinus-title" id="home-joinus-title">
      We welcome prospective graduate and undergraduate researchers.
    </h2>

    <p class="home-joinus-text">
      Research topics, training, and application procedures are described on the Join&nbsp;Us page.<br>
      <span lang="ko">대학원생 및 학부연구생을 모집합니다.</span>
    </p>
  </div>

  <a class="home-joinus-button" href="{{ '/joinus/' | relative_url }}">
    Join Us
  </a>
</section>
