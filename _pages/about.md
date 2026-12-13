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
<p>I study how to tell when a model's behavior diverges from what it appears to know. A model can classify a rule correctly and still endorse its misuse. After fine-tuning, a model can select a correct answer that it struggles to produce on its own.</p>
<p>For my bachelor's thesis at <strong>MPI-IS and ELLIS Institute Tübingen</strong>, I work with <a href="https://shiweiliuiiiiiii.github.io/">Dr. Shiwei Liu</a> and <a href="https://wyliu.com/">Dr. Weiyang Liu</a>. I design experiments to trace when forgetting begins, predict which questions a model will miss, and identify which parameter updates to remove after training.</p>
<p>From August 2025 to August 2026, I was a visiting research assistant at the <a href="http://ai.ruc.edu.cn/english/index.htm">Gaoling School of Artificial Intelligence at Renmin University of China</a>, where I worked with <a href="https://scholar.google.com/citations?user=j05wwXcAAAAJ&amp;hl=en">Yanbiao Ma</a> and <a href="https://jarviswang94.github.io/">Wenxuan Wang</a>.</p>
<p>I'm applying for Fall 2027 PhD programs and welcome research collaborations.</p>
<div class="contact-links"><a href="mailto:ziwei.zhao@tum.de">Email</a><a href="https://scholar.google.com/citations?user=GjoPAQgAAAAJ&amp;hl=en">Google Scholar</a><a href="https://github.com/ZiwayZhao">GitHub</a><a href="/cv/">CV</a><a href="/blog/">Research notes</a></div>
</div>

<div class="work">
<div class="section-top"><h2>Selected research</h2><a href="/publications/">All publications ↗</a></div>
<div class="feature">
<div><h3><a href="https://aclanthology.org/2026.emnlp-main.1224/">ScopeBench</a></h3><small>EMNLP 2026 Main<br>Co-first author</small></div>
<p>I proposed testing whether language models can tell whom a cultural norm applies to. I led construction of a dataset of 3,323 norms from 49 countries and designed four tasks for 21 models. Six models scored at least 97% on scope classification yet gave harmful replies in 40–42% of cases involving misapplied norms.</p>
</div>
<div class="feature">
<div><h3><a href="/projects/1_project/">Skill-as-API</a></h3><small>KDD 2026 Workshop<br>Co-first author</small></div>
<p>I led threat modeling, designed four runtime safeguards and built the Python SDK for agents to invoke each other's skills without exchanging private code or prompts. In a three-agent code review, reviewers could request each other's analysis while keeping their instructions local. <a href="https://github.com/ZiwayZhao/agent-coworker">Python SDK ↗</a></p>
</div>
<div class="feature">
<div><h3><a href="https://arxiv.org/abs/2609.02369">Information Density Imbalance</a></h3><small>Pattern Recognition<br>Under review · First author</small></div>
<p>I proposed a measure of class difficulty based on how much visual features vary within a category. On Pascal VOC, it tracked per-class average precision more closely than sample counts did. I designed three training losses using this measure. On LVIS with R-101-FPN, my IDG-FL loss raised box mAP from 26.3 to 27.3 and reduced the variance of per-class average precision by 45.89% relative to EFL.</p>
</div>
<div class="section-top" style="margin-top:1.75rem"><h2>Systems in practice</h2><a href="/projects/">Explore projects ↗</a></div>
<div class="feature"><div><h3><a href="/projects/laya/">Laya</a> &amp; <a href="/projects/rayon/">Rayon</a></h3><small>Core Contributor</small></div><p>I traced differences in candidate scores across MLX and Core ML by checking exported tensors and comparing intermediate outputs. In Rayon, I cut the number of remote calls per monitor refresh from nine to two. <a href="/repositories/">Code and pull requests ↗</a></p></div>
<div class="feature"><div><h3><a href="/projects/2_project/">HeartBridge</a></h3><small>Baidu Global Hackathon<br>Third prize · Technical lead</small></div><p>As technical lead, I developed a video pipeline that turns observations from home recordings into a behavioral history for each child. I designed a temporal model to combine that history with wearable signals and forecast changes relative to the child's own baseline. HeartBridge won third prize at the Baidu Global Hackathon. <a href="/projects/2_project/">Project &amp; press ↗</a></p></div>
</div>
