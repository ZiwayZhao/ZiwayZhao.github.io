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
</style>

<div class="hb">
<p class="hb-lead">HeartBridge helps families of autistic children track changes in behavior over time using short home videos and caregiver observations.</p>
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
<div class="hb-source"><a href="https://mp.weixin.qq.com/s?__biz=Mzg2OTEzODA5MA==&amp;mid=2247667315&amp;idx=1&amp;sn=282511d56ba02eaa85e4992ba4bf4730">Baidu’s hackathon coverage ↗</a><span>In Chinese. WeChat may ask for verification.</span></div>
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
