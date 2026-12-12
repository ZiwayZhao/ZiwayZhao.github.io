---
layout: page
title: projects
permalink: /projects/
description: Research prototypes and open-source systems. Select a project for my role, design decisions and code.
nav: true
nav_order: 3
---

<style>
  .project-index { display: grid; grid-template-columns: repeat(auto-fit,minmax(min(100%, 320px),1fr)); gap: 1.2rem; }
  .project-index a { display: flex; flex-direction: column; padding: 1.5rem; border: 1px solid var(--global-divider-color); border-top: 3px solid var(--global-theme-color); border-radius: .6rem; color: var(--global-text-color); }
  .project-index a:hover, .project-index a:focus-visible { text-decoration: none; border-color: var(--global-theme-color); background: color-mix(in srgb, var(--global-theme-color) 6%, transparent); }
  .project-index h2 { font: bold 1.7rem Georgia,serif; margin: .8rem 0; }
  .project-index p { font-size: 1.03rem; line-height: 1.6; }
  .project-index small { font: .78rem/1.5 monospace; color: var(--global-theme-color); }
  .project-index span { margin-top:auto; font-size: .88rem; font-weight:500; color: var(--global-theme-color); }
</style>

<div class="project-index">
{% assign case_studies = site.projects | sort: "importance" %}
{% for item in case_studies %}
<a href="{{ item.url | relative_url }}"><small>{{ item.category | upcase }} / 0{{ forloop.index }}</small><h2>{{ item.title }}</h2><p>{{ item.summary }}</p><span>{{ item.description }} ↗</span></a>
{% endfor %}
</div>

[Browse repositories and individual contributions](/repositories/)
