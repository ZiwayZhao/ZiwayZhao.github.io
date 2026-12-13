---
layout: page
title: HeartBridge
description: Technical lead · Third prize, Baidu Global Hackathon · Oct. 2025 to Jan. 2026
summary: Personalized multimodal modeling for autism care.
importance: 2
category: research systems
---

<style>
.post { --hb:#086a63; --hb-muted:#52646a; --hb-paper:#eef6f3; --hb-warm:#98431d; --hb-line:#c8dcd7; }
html[data-theme="dark"] .post { --hb:#91e1ce; --hb-muted:#c0cfcd; --hb-paper:#172f30; --hb-warm:#ffc095; --hb-line:#42615b; }
.post .post-title {font: bold clamp(2.7rem,6.6vw,4.6rem)/1.08 Georgia,serif;letter-spacing:-.045em;margin-bottom:.6rem}
.post .post-description {color:var(--hb-muted);font-size:1rem}
.hb {font-size:1.04rem;line-height:1.65;padding-bottom:2rem}
.hb a {color:var(--hb);font-weight:550;text-decoration:underline;text-underline-offset:.2em;text-decoration-thickness:1px}
.hb a:hover,.hb a:focus-visible {text-decoration-thickness:2px}
.hb .hb-label {font:600 .76rem/1.5 monospace;letter-spacing:.09em;text-transform:uppercase;color:var(--hb-warm);margin:0 0 .75rem}
.hb .hb-lead {font:1.33rem/1.5 Georgia,serif;max-width:42rem;margin:0 0 1.65rem}
.hb .hb-press {position:relative;overflow:hidden;padding:clamp(1.15rem,4vw,2.1rem);background:var(--hb-paper);border-top:3px solid var(--hb);border-radius:0 0 .6rem .6rem}
.hb .hb-press svg {position:absolute;width:29%;right:0;bottom:0;color:var(--hb);opacity:.62}
.hb .hb-press p:not(.hb-label) {font:normal clamp(1.4rem,3.2vw,2rem)/1.32 Georgia,serif;max-width:79%;letter-spacing:-.02em;margin:0 0 1.1rem}
.hb .hb-source {display:flex;flex-wrap:wrap;gap:.45rem 1rem;align-items:baseline;color:var(--hb-muted);font-size:.92rem;padding:1rem 0;border-bottom:1px solid var(--hb-line)}
.hb h2 {font:bold clamp(1.65rem,3.4vw,2.1rem)/1.22 Georgia,serif;letter-spacing:-.03em;margin:0 0 .65rem}
.hb .hb-role {margin:2.1rem 0 1.3rem}
.hb .hb-method {display:grid;grid-template-columns:1fr 1fr;gap:2rem}
.hb .hb-method section {border-top:1px solid var(--hb-line);padding-top:1rem}
.hb h3 {font:bold 1.22rem/1.3 Georgia,serif;margin:0 0 .6rem}
.hb .hb-method p {margin:0}
@media(max-width:640px){.hb .hb-method{grid-template-columns:1fr;gap:1.1rem}.hb .hb-press svg{display:none}.hb .hb-press p:not(.hb-label){max-width:100%}.hb .hb-lead{font-size:1.17rem}}

.hb .hb-record {margin:1rem 0 2rem;border-top:3px solid var(--hb);padding-top:1.3rem}
.hb .hb-record h2 {max-width:39rem;font-size:clamp(1.48rem,3.3vw,2rem)}
.hb .hb-credit {margin:1rem 0;font-size:1.08rem;line-height:1.65}
.hb .hb-credit span,.hb .hb-note {color:var(--hb-muted);font-size:.94rem}
.hb .hb-credit strong {color:var(--hb)}
.hb .hb-note {margin:0 0 .95rem}
.hb .hb-record details {border-top:1px solid var(--hb-line);padding:0}
.hb .hb-record summary {cursor:pointer;color:var(--hb);padding:.9rem 0;font-weight:600;line-height:1.5}
.hb .hb-record summary:focus-visible {outline:2px solid currentColor;outline-offset:3px}
.hb .hb-record h3 {margin:1rem 0 .6rem}
.hb .hb-record img {display:block;width:100%;height:auto;margin:0 auto}
.hb .hb-original {max-width:34rem;margin:0 auto 1rem}
.hb .hb-original img:first-child {margin-bottom:.75rem}
.hb .hb-record .hb-source {border-top:1px solid var(--hb-line);border-bottom:0;padding-bottom:0}
.hb .hb-press {border-top:0}
</style>

<div class="hb">
<p class="hb-lead">HeartBridge helps families of autistic children track changes in behavior over time using short home videos and caregiver observations.</p>
<section class="hb-record" id="baidu" aria-label="Baidu PaddlePaddle coverage">
<p class="hb-label">Baidu PaddlePaddle &nbsp; / &nbsp; December 22, 2025</p>
<p class="hb-note">ERNIE Hackathon · Multimodal Track &nbsp; / &nbsp; Unofficial English translation of the HeartBridge entry</p>
<h2>Third prize · HeartBridge</h2>
<p>An AI platform for home-based autism intervention powered by ERNIE-4.5-VL</p>
<p class="hb-credit">X. Yang, <strong>Ziwei Zhao <span lang="zh-Hans">(赵子维)</span></strong>, X. Liu<br><span>University of Pennsylvania and Technical University of Munich</span></p>
<details open>
<summary>Project overview</summary>
<p>Traditional approaches to autism spectrum disorder (ASD) diagnosis and intervention rely on lengthy, costly in-person assessments in settings that can differ markedly from everyday life. They depend heavily on parents’ recollections and can miss how children behave in familiar surroundings over time.</p>
<p>HeartBridge aims to bring assessment and support into the home. Parents record short videos of everyday interactions. The platform uses multimodal AI to analyze behavior automatically and frequently, update a digital profile for each child and suggest activities tailored to the family. This shifts the focus from isolated assessments to ongoing support for the child’s development.</p>
</details>
<details>
<summary>Technology and results reported in December 2025</summary>
<p>Three principles guide the platform’s design. It aims to interpret behavior accurately, adapt over time and put privacy first. At its core, a multimodal fusion model based on ERNIE-4.5-VL identifies behavioral indicators in home videos. These include facial expressions of emotion, visual attention and physical behaviors such as hand tapping, rocking and gaze avoidance. The model achieved an F1 score of 0.88 across five emotion categories and 0.85 across six behavioral categories. These measures provide a basis for quantitative assessment.</p>
<p>The platform’s most distinctive feature is its “self-evolving AI system.” It maintains a separate profile for each child. Through incremental learning and few-shot fine-tuning, the system uses new daily observations to refine a model for that child, personalizing its interpretations and predictions.</p>
<p>The platform combines on-device and cloud computing with security built into the design. It de-identifies data on the device, including by blurring faces, and encrypts data in transit and at rest to protect sensitive family information.</p>
<p>The platform has moved beyond the prototype stage. It has 128 monthly active families, a weekly retention rate of 42% and partnerships with three pilot clinics. Data from regular use now inform continued improvements to the service.</p>
</details>
<details>
<summary>Original Chinese screenshots · 中文原文</summary>
<p class="hb-note">Bridging the Perception Gap: How Developers Worldwide Use ERNIE 4.5 to Help AI “See” the World</p>
<p class="hb-note" lang="zh-Hans">飞桨PaddlePaddle《跨越感知鸿沟：全球开发者如何用文心4.5，让AI“看懂”世界》<br>2025 年 12 月 22 日 · 文章标题及 HeartBridge 相关段落</p>
<div class="hb-original">
<img src="/assets/heartbridge/article.png" loading="lazy" alt="PaddlePaddle article title and publication date, December 22, 2025">
<img src="/assets/heartbridge/team.png" loading="lazy" alt="Third prize for HeartBridge. The team listing includes Ziwei Zhao (赵子维).">
<img src="/assets/heartbridge/overview.png" loading="lazy" alt="Original project overview in Chinese">
<img src="/assets/heartbridge/technology.png" loading="lazy" alt="Original technical description and reported figures in Chinese">
</div>
</details>
<div class="hb-source"><a href="https://mp.weixin.qq.com/s?__biz=Mzg2OTEzODA5MA==&amp;mid=2247667315&amp;idx=1&amp;sn=282511d56ba02eaa85e4992ba4bf4730">Original article on WeChat ↗</a><span>飞桨PaddlePaddle</span></div>
</section>
<section class="hb-press" aria-label="Press coverage" id="coverage">
<p class="hb-label">Penn GSE &nbsp; / &nbsp; January 22, 2026</p>
<p>“HeartBridge earned third prize in the hackathon and $3,000 in funding.”</p>
<a href="https://www.gse.upenn.edu/news/penn-gse-smart-students-turn-research-real-world-innovation">Read the Penn GSE interview ↗</a>
<svg viewBox="0 0 240 160" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.5">
<path d="M5 160 Q112 -100 240 130 M8 160 Q110 -65 240 141 M12 160 Q108 -30 240 152 M16 160 Q105 5 240 163 M20 160 Q102 40 240 174"/>
<path d="M0 130 Q100 40 240 64 M0 142 Q100 52 240 76 M0 154 Q100 64 240 88" opacity=".55"/>
<circle cx="115" cy="59" r="5" fill="currentColor" stroke="none"/>
</svg>
</section>
<div class="hb-role">
<p class="hb-label">Ziwei Zhao &nbsp; / &nbsp; Technical lead</p>
<h2>What counts as a change for one child?</h2>
<p>A behavior that is unusual for one child may be routine for another. I designed the analysis around each child’s own history.</p>
</div>
<div class="hb-method">
<section><h3>From video to a timeline</h3><p>I built a pipeline that samples frames from home videos and uses a vision-language model to describe observable behavior. I combined these observations with caregiver reports to record when each episode occurred and what was happening around it.</p></section>
<section><h3>A personal baseline</h3><p>I designed a study comparing individual and population models for next-day changes in mood and risk of aggression. The proposed model compares sleep continuity, heart rate variability and skin temperature with the child’s previous seven nights.</p></section>
</div>
</div>
