---
layout: default
---

<section class="profile-intro" aria-label="Introduction">
  <div class="profile-intro__identity">
    <img class="profile-photo" src="{{ '/assets/profile.jpg' | relative_url }}" alt="Portrait of Tris Ramadhan" width="162" height="162">
    <p class="profile-subtitle">Software Engineer</p>
  </div>

  <div class="profile-intro__description">
    <p class="profile-lead">I build high-performance websites that solve real needs, scale with purpose, stay visible to search and AI, and improve through automation.</p>
    <p>My 15+ years in engineering, architecture, and leadership span Bridestory and Tokopedia, and today I’m bringing AI into DANA to help teams build with greater ease and impact.</p>
  </div>
</section>

<section class="experience-preview" aria-labelledby="experience-heading">
  {% include career-timeline.html %}
</section>

<section class="speaking-section" aria-labelledby="speaking-heading">
  <div class="experience-preview__intro">
    <p class="experience-preview__eyebrow">TALKS &amp; EVENTS</p>
    <h2 id="speaking-heading">Speaking</h2>
  </div>

  <div class="speaking-grid">
    <article class="speaking-card">
      <time class="speaking-card__date" datetime="2025-11-25">November 25, 2025</time>
      <h3>SEO Strategy: Strategy, Code &amp; Content</h3>
      <p class="speaking-card__organizer">DANA</p>
      <p class="speaking-card__description">Online Frontend's sharing session</p>
    </article>

    <article class="speaking-card">
      <time class="speaking-card__date" datetime="2022-12-20">December 20 - 21, 2022</time>
      <h3><a class="speaking-card__link" href="https://www.youtube.com/watch?v=audhg4DSCJ4" target="_blank" rel="noopener noreferrer">Hackathon: Festival Data</a></h3>
      <p class="speaking-card__organizer">Regsosek Bappenas</p>
      <p class="speaking-card__description">Sharing Software Development Lifecycle on day 1. Hackathon's Judge on day 2</p>
    </article>

    <article class="speaking-card">
      <time class="speaking-card__date" datetime="2022-06-24">June 24, 2022</time>
      <h3>Technical SEO Checklist</h3>
      <p class="speaking-card__organizer">Tokopedia</p>
      <p class="speaking-card__description">Tokopedia's Webtalk bi-annual session. Held online due to Covid</p>
    </article>
  </div>
</section>
