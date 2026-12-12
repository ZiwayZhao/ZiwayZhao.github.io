---
layout: about
title: about
permalink: /
subtitle: B.Sc. in Information Engineering · <a href='https://www.tum.de/en/'>Technical University of Munich</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Munich, Germany</p>

selected_papers: false
social: true
announcements:
  enabled: true
  scrollable: false
  limit: 5
latest_posts:
  enabled: false
---

<style>
  :root { --ink-accent: #086a63; --ink-warm: #9c451f; }
  html[data-theme="dark"] { --ink-accent: #87ddcd; --ink-warm: #ffba89; }
  .post { --global-theme-color: var(--ink-accent); }
  .post .post-title, .post article h2 { font-family: Georgia, serif; letter-spacing: -.035em; }
  .post .post-title { font-size: clamp(2.5rem, 6vw, 4rem); line-height: 1.12; }
  .post .post-title:before { content: ""; display: block; width: 3.2rem; height: 4px; background: var(--ink-accent); margin-bottom: 1.1rem; }
  .post .profile.float-right { width: 26% !important; margin: -7rem 0 1rem 2.4rem !important; }
  .post .profile figure { margin-bottom: .6rem; }
  .post .profile img { width: 100%; border-radius: .7rem !important; box-shadow: none !important; }
  .post .profile .more-info p { text-align: center; font: .83rem/1.5 monospace; }
  .intro { font-size: 1.04rem; line-height: 1.62; }
  .intro a, .work a { color: var(--ink-accent); font-weight: 500; }
  .contact-links { display: flex; flex-wrap: wrap; gap: .45rem 1.25rem; }
  .contact-links a { border-bottom: 1px solid; }
  .work { clear: both; padding: 2rem 0 1.6rem; }
  .work .section-top { display: flex; align-items: baseline; justify-content: space-between; gap: .5rem; flex-wrap: wrap; }
  .work .section-top h2 { margin: 0 0 .75rem; }
  .feature { display: grid; grid-template-columns: 29% 1fr; gap: 1rem; border-top: 1px solid var(--global-divider-color); padding: 1.3rem 0; }
  .feature h3 { font: bold 1.24rem/1.3 Georgia, serif; margin: 0 0 .35rem; }
  .feature small { display: block; font: .79rem/1.55 monospace; color: var(--ink-warm); }
  .feature p { margin: 0; line-height: 1.6; }
  @media(max-width: 760px) {
    .post .profile.float-right { float: right !important; width: 25% !important; margin: 0 0 .6rem 1rem !important; }
    .profile .more-info { display: none; }
    .feature { grid-template-columns: 1fr; gap: .5rem; }
  }
  .post article > h2 a[href="/news/"] { text-transform: capitalize; }
  .post .news table { width:100%; table-layout:fixed; }
  .post .news tr { border-top: 1px solid var(--global-divider-color); }
  .post .news th, .post .news td { padding: 1.1rem 0; line-height:1.6; vertical-align:top; }
  .post .news th { width:calc(29% + 1rem) !important; color:var(--ink-warm); font: .85rem/1.9 monospace; }
  .post .news a { color:var(--ink-accent); font-weight:500; }
  @media(max-width: 760px) {
    .post .news tr, .post .news th, .post .news td { display:block; width:100% !important; }
    .post .news th { padding:.85rem 0 0; }
    .post .news td { padding:.25rem 0 .85rem; }
  }
</style>

<div class="intro">
<p><strong>When does a good score hide a failure?</strong> I study how we evaluate language models. A model can identify who a rule applies to and still endorse its misuse. After fine-tuning, a change in answer format can look like forgotten knowledge.</p>
<p>For my bachelor's thesis at <strong>MPI-IS and ELLIS Institute Tübingen</strong>, I work with <a href="https://shiweiliuiiiiiii.github.io/">Dr. Shiwei Liu</a> and <a href="https://wyliu.com/">Dr. Weiyang Liu</a>. I compare LoRA and orthogonal fine-tuning at matched task gains and test how much apparent forgetting depends on the way we ask a question.</p>
<p>From August 2025 to August 2026, I was a visiting research assistant at the <a href="http://ai.ruc.edu.cn/english/index.htm">Gaoling School of Artificial Intelligence at Renmin University of China</a>, where I worked with <a href="https://scholar.google.com/citations?user=j05wwXcAAAAJ&amp;hl=en">Yanbiao Ma</a> and <a href="https://jarviswang94.github.io/">Wenxuan Wang</a>.</p>
<p>I'm applying for Fall 2027 PhD programs and welcome research collaborations.</p>
<div class="contact-links"><a href="mailto:ziwei.zhao@tum.de">Email</a><a href="https://scholar.google.com/citations?user=GjoPAQgAAAAJ&amp;hl=en">Google Scholar</a><a href="https://github.com/ZiwayZhao">GitHub</a><a href="/cv/">CV</a><a href="/blog/">Research notes</a></div>
</div>

<div class="work">
<div class="section-top"><h2>Selected research</h2><a href="/publications/">All publications ↗</a></div>
<div class="feature">
<div><h3><a href="https://aclanthology.org/2026.emnlp-main.1224/">ScopeBench</a></h3><small>EMNLP 2026 Main<br>Co-first author</small></div>
<p>I helped build a benchmark of 3,323 norms from 49 countries and design tasks for 21 language models. Six models scored at least 97% on scope classification yet gave harmful replies in 40–42% of cases involving misapplied norms.</p>
</div>
<div class="feature">
<div><h3><a href="/projects/1_project/">Skill-as-API</a></h3><small>KDD 2026 Workshop<br>Co-first author</small></div>
<p>How can agents share a skill while keeping its implementation private? I led the threat modeling, protocol design and SDK implementation. In our demo, three agents reviewed a pull request while keeping their analysis prompts local. <a href="https://github.com/ZiwayZhao/agent-coworker">Python SDK ↗</a></p>
</div>
<div class="feature">
<div><h3><a href="https://arxiv.org/abs/2609.02369">Information Density Imbalance</a></h3><small>Pattern Recognition<br>Under review · First author</small></div>
<p>Class frequency alone can miss how much examples vary within a category. I used feature covariance to guide training. On LVIS, this reduced the variance of per-class average precision by up to 45.89% relative to EFL.</p>
</div>
<div class="section-top" style="margin-top:1.75rem"><h2>Systems in practice</h2><a href="/projects/">Explore projects ↗</a></div>
<div class="feature"><div><h3><a href="/projects/laya/">Laya</a> &amp; <a href="/projects/rayon/">Rayon</a></h3><small>Open source · Contributor</small></div><p>I work on inference reliability across MLX and Core ML, and on Swift tools for monitoring remote machines. In Rayon, I cut the number of remote calls per monitor refresh from nine to two. <a href="/repositories/">Code and pull requests ↗</a></p></div>
<div class="feature"><div><h3><a href="/projects/2_project/">HeartBridge</a></h3><small>Baidu Global Hackathon<br>Third prize · Technical lead</small></div><p>I led the development of a prototype that turns short home videos into a sequence of observations for families of children with autism.</p></div>
</div>
