---
layout: about
title: About
permalink: /
subtitle: Postdoctoral Associate at <a href='https://mbzuai.ac.ae/'>MBZUAI</a>, Abu Dhabi, UAE

profile:
  align: right
  image: prof_pic.png
  image_circular: false
  more_info:

selected_papers: false
social: true

announcements:
  enabled: false
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
---

<style>
.post article p { text-align: justify; }
.news-small, .news-small table, .news-small td, .news-small th, .news-small a, .news-small p {
  font-size: 0.8rem !important;
  color: gray !important;
}
.news-small td a,
.news-small td a em {
  color: var(--global-theme-color) !important;
}
.post-title { font-size: 2rem !important; }
@media (min-width: 576px) {
  .profile { width: 40% !important; }
}
.social .contact-icons { font-size: 2rem !important; }
.social .contact-icons a img,
.social .contact-icons a svg { width: 1.8rem !important; height: 1.8rem !important; }
</style>

<h3>Bio</h3>
<table style="font-size: 0.95em; border-collapse: collapse;">
  <tr><td style="padding: 4px 16px 4px 0;">2025–now</td><td style="padding: 4px 16px;">Postdoctoral Associate,</td><td style="padding: 4px 0;"><a href="https://mbzuai.ac.ae/">MBZUAI</a>, UAE</td></tr>
  <tr><td style="padding: 4px 16px 4px 0;">2024–25</td><td style="padding: 4px 16px;">Senior AI Engineer,</td><td style="padding: 4px 0;"><a href="https://www.krtrimaiq.ai/">KrtrimaIQ</a>, India</td></tr>
  <tr><td style="padding: 4px 16px 4px 0;">2024</td><td style="padding: 4px 16px;">AI/ML Scientist,</td><td style="padding: 4px 0;"><a href="https://adroitent.ai/">Adroitent, Inc.</a>, India</td></tr>
  <tr><td style="padding: 4px 16px 4px 0;">2018–25</td><td style="padding: 4px 16px;">PhD in CSE,</td><td style="padding: 4px 0;"><a href="https://www.iitp.ac.in/">IIT Patna</a>, India</td></tr>
  <tr><td style="padding: 4px 16px 4px 0;">2015–17</td><td style="padding: 4px 16px;">M.Tech in CSE,</td><td style="padding: 4px 0;"><a href="https://www.nitrkl.ac.in/">NIT Rourkela</a>, India</td></tr>
</table>

<h3 style="margin-top: 1rem;">About</h3>

Hi, I'm Dushyant 👋. I am a Postdoctoral Associate at [MBZUAI](https://mbzuai.ac.ae/) in Abu Dhabi, working with [Dr. Nils Lukas](https://nilslukas.github.io/). I am also leading an applied research collaboration with **Etihad Airways** on the development of a **Multilingual Conversational Chatbot** for flight booking, customer support, and other aviation services. I received my PhD from [IIT Patna](https://www.iitp.ac.in/) under [Prof. Asif Ekbal](https://ekbalasif.github.io/) and [Late Prof. Pushpak Bhattacharyya](https://www.cse.iitb.ac.in/~pb/), focused on multimodal analysis and fusion techniques.

My research focuses on (i) **LLM reasoning**, (ii) **Recursive self-improvement**, (iii) **AI safety & security**, (iv) **Multimodal analysis**, (v) **LLM training & optimization**, (vi) **Interpretable & Explainable AI**, and (vii) **Human-AI Interaction**.

<hr>
<h3>Latest News <a id="news-toggle" href="{{ '/news/' | relative_url }}" style="font-size: 0.9rem;">(see all)</a></h3>
<div class="news-small">
{% include news.liquid limit=true %}
</div>

<script>
  (function () {
    const toggle = document.getElementById("news-toggle");
    const extra = document.querySelectorAll(".news-small .news-extra");
    if (!extra.length) {
      toggle.hidden = true;
      return;
    }
    let expanded = false;
    toggle.addEventListener("click", function (e) {
      e.preventDefault();
      expanded = !expanded;
      extra.forEach((row) => (row.hidden = !expanded));
      toggle.textContent = expanded ? "(show less)" : "(see all)";
    });
  })();
</script>
