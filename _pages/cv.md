---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 4
---

<style>
  .cv-page {
    position: relative;
    margin: 0 auto 1.5rem;
    max-width: 850px;
    background: #fff;
    border-radius: 2px;
    box-shadow: 0 1px 10px rgba(0, 0, 0, 0.25);
  }
  .cv-page img,
  .cv-page svg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }
  .cv-page text {
    fill: transparent;
    white-space: pre;
  }
  .cv-page rect {
    fill: transparent;
  }
  .cv-page a:hover rect {
    fill: rgba(0, 0, 255, 0.08);
  }
  .cv-anchor {
    position: absolute;
    scroll-margin-top: 80px;
  }
  .cv-download {
    max-width: 850px;
    margin: 0 auto 1rem;
  }
  #cv-sections {
    position: fixed;
    top: 50%;
    left: calc(50% + 440px);
    width: 140px;
    transform: translateY(-50%);
    font-size: 0.75rem;
    line-height: 1.25;
  }
  #cv-sections a {
    display: block;
    padding: 0.3rem 0 0.3rem 0.6rem;
    border-left: 2px solid transparent;
    color: var(--global-text-color-light);
    text-decoration: none;
  }
  #cv-sections a:hover,
  #cv-sections a.active {
    color: var(--global-theme-color);
  }
  #cv-sections a.active {
    border-left-color: var(--global-theme-color);
    font-weight: 600;
  }
  @media (max-width: 1179px) {
    #cv-sections {
      display: none;
    }
  }
</style>

<p class="cv-download">
  <a href="{{ '/assets/pdf/Dushyant_Singh_Chauhan_CV.pdf' | relative_url }}" download>
    <i class="fa-solid fa-file-pdf"></i> Download PDF
  </a>
</p>

{% include cv_pages.liquid %}

<script>
  (function () {
    const links = [...document.querySelectorAll("#cv-sections a")];
    const targets = links.map((a) => document.querySelector(a.getAttribute("href")));
    let clicked = null;
    function update() {
      // The last sections cannot reach the top, so the line moves down as the page end nears.
      const left = document.documentElement.scrollHeight - innerHeight - scrollY;
      const line = 140 + (innerHeight - 140) * Math.max(0, 1 - left / innerHeight);
      let current = 0;
      targets.forEach((t, i) => {
        if (t.getBoundingClientRect().top <= line) current = i;
      });
      if (clicked !== null) current = clicked;
      links.forEach((a, i) => a.classList.toggle("active", i === current));
    }
    links.forEach((a, i) =>
      a.addEventListener("click", function (e) {
        e.preventDefault();
        clicked = i;
        targets[i].scrollIntoView({ behavior: "smooth" });
        history.replaceState(null, "", a.getAttribute("href"));
        update();
      })
    );
    ["wheel", "touchmove", "keydown"].forEach((type) =>
      window.addEventListener(
        type,
        () => {
          clicked = null;
        },
        { passive: true }
      )
    );
    window.addEventListener("scroll", update, { passive: true });
    update();
  })();
</script>
