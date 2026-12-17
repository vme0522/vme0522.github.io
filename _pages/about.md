---
layout: about
title: about
permalink: /
subtitle:

profile: false

selected_papers: false
social: false

announcements:
  enabled: false
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
  scrollable: false
  limit: 3
---

<style>
  :root {
    --global-theme-color: #111111;
    --global-hover-color: #555555;
    --global-hover-text-color: #ffffff;
  }

  html {
    scroll-behavior: smooth;
  }

  body > header,
  .post > .post-header {
    display: none;
  }

  body.fixed-top-nav {
    padding-top: 76px;
  }

  .home-header {
    position: fixed;
    z-index: 1030;
    top: 0;
    right: 0;
    left: 0;
    border-bottom: 1px solid #dedede;
    background: rgba(255, 255, 255, 0.96);
    backdrop-filter: blur(10px);
  }

  .home-header__inner {
    display: flex;
    width: min(930px, 100%);
    min-height: 64px;
    align-items: center;
    justify-content: space-between;
    gap: 2rem;
    margin: 0 auto;
    padding: 0 1rem;
  }

  .home-title,
  .home-nav a {
    color: #111111;
    text-decoration: none;
  }

  .home-title {
    flex: 0 0 auto;
    font-size: 1.05rem;
    font-weight: 650;
    letter-spacing: -0.01em;
  }

  .home-nav {
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 1.35rem;
    font-size: 0.92rem;
  }

  .home-nav a:hover,
  .home-nav a:focus-visible,
  .home-title:hover,
  .home-title:focus-visible {
    color: #666666;
  }

  .home-section {
    padding: 3rem 0;
    border-bottom: 1px solid #e5e5e5;
    scroll-margin-top: 82px;
  }

  .home-section:first-of-type {
    padding-top: 1.25rem;
  }

  .home-section:last-of-type {
    border-bottom: 0;
  }

  .home-section h2 {
    margin: 0 0 1.4rem;
    color: #111111;
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: -0.02em;
  }

  .home-section p:last-child {
    margin-bottom: 0;
  }

  .about-social {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    margin-top: 1rem;
  }

  .about-social a {
    display: inline-flex;
    align-items: center;
    font-size: 1.15rem;
    line-height: 1;
    text-decoration: none;
  }

  .about-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 22.4%;
    align-items: start;
    gap: 2rem;
  }

  .about-copy p {
    text-align: justify;
    text-justify: inter-word;
  }

  .about-avatar-frame {
    aspect-ratio: 8 / 9;
    width: 100%;
    overflow: hidden;
    border-radius: 0.35rem;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.12);
  }

  .about-avatar {
    display: block;
    width: 200%;
    max-width: none;
    height: 100%;
    transform: translateX(-50%);
  }

  .home-section a {
    color: #111111;
    text-decoration-color: #aaaaaa;
    text-underline-offset: 0.18em;
  }

  .home-section a:hover,
  .home-section a:focus-visible {
    color: #555555;
  }

  .home-section .btn {
    border-color: #b8b8b8;
    color: #222222;
  }

  .publications .author em {
    font-style: normal;
    font-weight: 700;
  }

  .pub-spotlight {
    color: #c62828;
    font-weight: 700;
  }

  .experience-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1.25rem;
  }

  .experience-card {
    display: grid;
    grid-template-columns: 7rem minmax(0, 1fr);
    align-items: center;
    gap: 1.35rem;
    min-height: 172px;
    padding: 1.4rem;
    border: 1px solid #dddddd;
    border-radius: 0.65rem;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
  }

  .experience-logo-link {
    display: flex;
    min-height: 92px;
    align-items: center;
    justify-content: center;
    padding-right: 1.35rem;
    border-right: 1px solid #eeeeee;
    text-decoration: none;
  }

  .experience-logo {
    display: block;
    width: 100%;
    max-height: 78px;
    object-fit: contain;
  }

  .experience-card h3 {
    margin: 0 0 0.8rem;
    font-size: 1.08rem;
    font-weight: 650;
    line-height: 1.4;
  }

  .experience-card p {
    margin: 0.35rem 0 0;
    color: #555555;
    line-height: 1.45;
  }

  @media (min-width: 576px) {
    .publications .row > .col-sm-2 {
      flex: 0 0 32%;
      max-width: 32%;
      padding-right: 1.5rem;
    }

    .publications .row > .col-sm-8 {
      flex: 0 0 68%;
      max-width: 68%;
    }

    .publications .abbr figure,
    .publications .abbr img.preview {
      width: 100%;
    }
  }

  .section-placeholder {
    color: #777777;
  }

  .honors-columns {
    width: 100%;
  }

  .honors-group + .honors-group {
    margin-top: 1.75rem;
  }

  .honors-group h3 {
    margin: 0 0 0.65rem;
    font-size: 1.05rem;
    font-weight: 600;
  }

  .honors-list {
    display: grid;
    gap: 0.75rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .honors-list li {
    display: grid;
    grid-template-columns: 6.5rem minmax(0, 1fr);
    align-items: baseline;
    gap: 1rem;
    width: 100%;
    padding: 0.65rem 0;
    border-bottom: 1px solid #eeeeee;
  }

  .honors-list li:last-child {
    border-bottom: 0;
  }

  .honors-list time {
    white-space: nowrap;
  }

  .academic-list li,
  .competition-list li {
    grid-template-columns: 6.5rem 17rem minmax(0, 1fr);
    column-gap: 3rem;
  }

  .academic-list li {
    row-gap: 0.2rem;
  }

  .academic-note {
    grid-column: 2 / -1;
    font-size: 0.85rem;
    color: #777777;
  }

  .academic-title,
  .competition-result {
    font-weight: 700;
  }

  .competition-champion {
    color: #c62828;
  }

  .academic-title,
  .academic-institution,
  .competition-result,
  .competition-name {
    white-space: nowrap;
  }

  @media (max-width: 900px) {
    .academic-list li,
    .competition-list li {
      grid-template-columns: 5.7rem minmax(0, 1fr);
      gap: 0.2rem 0.8rem;
    }

    .academic-institution,
    .competition-name {
      grid-column: 2;
    }

    .academic-title,
    .academic-institution,
    .competition-result,
    .competition-name {
      white-space: normal;
    }
  }

  @media (max-width: 640px) {
    body.fixed-top-nav {
      padding-top: 104px;
    }

    .home-header__inner {
      min-height: 92px;
      align-content: center;
      align-items: flex-start;
      flex-direction: column;
      gap: 0.45rem;
      justify-content: center;
    }

    .home-nav {
      justify-content: flex-start;
      gap: 0.5rem 1rem;
      font-size: 0.86rem;
    }

    .home-section {
      padding: 2.25rem 0;
      scroll-margin-top: 112px;
    }

    .publications .row > .abbr,
    .publications .row > .col-sm-8 {
      flex: 0 0 100%;
      max-width: 100%;
    }

    .publications .abbr {
      margin-bottom: 1rem;
    }

    .about-layout {
      grid-template-columns: 1fr;
    }

    .about-avatar-frame {
      width: min(56%, 200px);
    }

    .honors-columns {
      width: 100%;
    }
  }

  @media (max-width: 760px) {
    .experience-grid {
      grid-template-columns: 1fr;
    }
  }
</style>

<header class="home-header">
  <div class="home-header__inner">
    <a class="home-title" href="#about">Feixiang Ruan</a>
    <nav class="home-nav" aria-label="Homepage sections">
      <a href="#about">About</a>
      <a href="#news">News</a>
      <a href="#publications">Publications</a>
      <a href="#internships">Internships</a>
      <a href="#awards">Awards &amp; Honors</a>
    </nav>
  </div>
</header>

<section id="about" class="home-section">
  <h2>About</h2>
  <div class="about-layout">
    <div class="about-copy">
      <p>
        I am <strong>Feixiang Ruan</strong>, an undergraduate student majoring in Automation at the College of Electronic and
        Information Engineering, Tongji University. I will continue my studies at
        <a href="https://english.pkusz.edu.cn/"><strong>Shenzhen Graduate School, Peking University</strong></a>, advised by
        <a href="https://zhoudaquan.github.io/homepage.io/index.html">Prof. Daquan Zhou</a>. My research interests include dexterous
        manipulation and robot evaluation.
      </p>
      <p>
        I spent a rewarding year as a research assistant at the
        <strong>Institute for Interdisciplinary Information Sciences, Tsinghua University</strong>, working with
        <a href="https://gcfy63821.github.io/">Ruoqu Chen</a> and <a href="https://www.mengdixu.me/">Prof. Mengdi Xu</a>. I also conducted
        research as an Algorithm Engineer in <strong>SHARPA</strong>'s <strong>Academia Group</strong>, under the mentorship of
        Kaifeng Zhang.
      </p>
      <div class="about-social">
        <a href="mailto:vme0522@gmail.com" aria-label="Email Feixiang Ruan" title="vme0522@gmail.com">
          <i class="fa-solid fa-envelope fa-2x" aria-hidden="true"></i>
        </a>
        <a href="https://scholar.google.com/citations?user=Yq6XCyIAAAAJ" aria-label="Google Scholar" title="Google Scholar">
          <i class="ai ai-google-scholar ai-2x" aria-hidden="true"></i>
        </a>
      </div>
    </div>
    <div class="about-avatar-frame">
      <img class="about-avatar" src="{{ '/assets/img/profile-art-right.jpg' | relative_url }}" alt="Feixiang Ruan profile artwork">
    </div>
  </div>
</section>

<section id="news" class="home-section">
  <h2>News</h2>
  <p>
    <time datetime="2026-12"><strong>2026-12</strong></time> —
    Awarded the <strong>Academic Star Model</strong> of Tongji University, one of only
    <strong class="pub-spotlight">6</strong> recipients university-wide.
  </p>
  <p>
    <time datetime="2026-11"><strong>2026-11</strong></time> —
    <a href="https://vme0522.github.io/PyRUA-Dex/"><strong>PyRUA-Dex</strong></a> achieves
    <strong class="pub-spotlight">SOTA</strong> on the
    <a href="https://bench2dex.github.io/Bench2Dex-Leaderboard/">Bench2Dex leaderboard</a>.
  </p>
  <p>
    <time datetime="2026-10"><strong>2026-10</strong></time> —
    <a href="https://dagroup-pku.github.io/PyRUA-Lean/"><strong>PyRUA-Lean</strong></a> achieves the
    <strong class="pub-spotlight">TOP</strong> overall ranking on the
    <a href="https://robodojo-benchmark.com/LeaderBoard">RoboDojo-Sim leaderboard</a>.
  </p>
  <p>
    <time datetime="2026-09"><strong>2026-09</strong></time> —
    <a href="https://dexx-code.github.io/dexx-code/"><strong>DEX-X</strong></a> has been accepted to the
    Conference on Robot Learning (<strong style="color: #7b1fa2;"><em>CoRL</em></strong>) 2026.
  </p>
</section>

<section id="publications" class="home-section">
  <h2>Publications</h2>
  <div class="publications">
    {% bibliography --group_by none --query @*[selected=true]* %}
  </div>
</section>

<section id="internships" class="home-section">
  <h2>Internships</h2>
  <div class="experience-grid">
    <article class="experience-card">
      <a class="experience-logo-link" href="https://iiis.tsinghua.edu.cn/en/" aria-label="IIIS, Tsinghua University">
        <img class="experience-logo" src="{{ '/assets/img/iiis-logo.png' | relative_url }}" alt="IIIS logo">
      </a>
      <div class="experience-content">
        <h3>Research Assistant, <a href="https://iiis.tsinghua.edu.cn/en/">IIIS</a>, Tsinghua University</h3>
        <p><strong>Advisor:</strong> <a href="https://www.mengdixu.me/">Mengdi Xu</a></p>
        <p><strong>Collaborator:</strong> <a href="https://gcfy63821.github.io/">Ruoqu Chen</a></p>
      </div>
    </article>
    <article class="experience-card">
      <a class="experience-logo-link" href="https://www.sharpa.com/" aria-label="SHARPA">
        <img class="experience-logo" src="{{ '/assets/img/sharpa-logo.svg' | relative_url }}" alt="SHARPA logo">
      </a>
      <div class="experience-content">
        <h3>Algorithm Engineer, Academia Group, <a href="https://www.sharpa.com/">SHARPA</a></h3>
        <p><time datetime="2025-11">2025.11</time>–<time datetime="2026-10">2026.10</time></p>
        <p><strong>Mentor:</strong> Kaifeng Zhang</p>
      </div>
    </article>
  </div>
</section>

<section id="awards" class="home-section">
  <h2>Awards &amp; Honors</h2>
  <div class="honors-columns">
    <div class="honors-group">
      <h3>Academic Honors</h3>
      <ul class="honors-list academic-list">
        <li>
          <time datetime="2026-12"><strong>2026-12</strong></time>
          <strong class="academic-title">Academic Star Model</strong>
          <span class="academic-institution">Tongji University</span>
          <small class="academic-note">One of only 6 recipients university-wide</small>
        </li>
        <li>
          <time datetime="2026-05"><strong>2026-05</strong></time>
          <strong class="academic-title">Qidi Scholarship</strong>
          <span class="academic-institution">Tongji University</span>
        </li>
        <li>
          <time datetime="2025-12"><strong>2025-12</strong></time>
          <strong class="academic-title">National Scholarship</strong>
          <span class="academic-institution">Tongji University</span>
        </li>
        <li>
          <time datetime="2024-12"><strong>2024-12</strong></time>
          <strong class="academic-title">Undergraduate First-Class Scholarship</strong>
          <span class="academic-institution">Tongji University</span>
        </li>
        <li>
          <time datetime="2023-12"><strong>2023-12</strong></time>
          <strong class="academic-title">National Scholarship</strong>
          <span class="academic-institution">Tongji University</span>
        </li>
        <li>
          <time datetime="2023-12"><strong>2023-12</strong></time>
          <strong class="academic-title">Outstanding Student</strong>
          <span class="academic-institution">Tongji University</span>
        </li>
      </ul>
    </div>
    <div class="honors-group">
      <h3>Competitions</h3>
      <ul class="honors-list competition-list">
        <li>
          <time datetime="2025-08"><strong>2025-08</strong></time>
          <strong class="competition-result">National Second Prize</strong>
          <span class="competition-name">China University Intelligent Robot Creative Competition</span>
        </li>
        <li>
          <time datetime="2025-05"><strong>2025-05</strong></time>
          <strong class="competition-result">5th Place, Robot Skills Challenge</strong>
          <span class="competition-name">VEX Robotics World Championship — VEX U (High Stakes)</span>
        </li>
        <li>
          <time datetime="2024-12"><strong>2024-12</strong></time>
          <strong class="competition-result">National Second Prize</strong>
          <span class="competition-name">China Intelligent Robot Combat &amp; Competition</span>
        </li>
        <li>
          <time datetime="2024-11"><strong>2024-11</strong></time>
          <strong class="competition-result">National First Prize (<span class="competition-champion">Champion</span>)</strong>
          <span class="competition-name">China Robot Competition &amp; RoboCup China Open</span>
        </li>
        <li>
          <time datetime="2024-05"><strong>2024-05</strong></time>
          <strong class="competition-result">4th Place, Robot Skills Challenge</strong>
          <span class="competition-name">VEX Robotics World Championship — VEX U (Over Under)</span>
        </li>
      </ul>
    </div>
  </div>
</section>
