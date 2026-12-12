---
layout: research
title: notes
description: Derivations and experiments on optimization and model training.
permalink: /blog/
nav: true
nav_order: 1
research_index: true
lang: en
---

{% assign notes = site.posts | where_exp: "post", "post.categories contains 'research-notes'" | where: 'lang', 'en' | sort: 'series_order' %}
{% for post in notes %}

<article class="note-item">
  <div class="note-meta">
    <span class="note-number">Note 0{{ post.series_order }}</span>
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%Y.%m.%d' }}</time>
    <a href="{{ post.url | replace: '-en/', '/' | relative_url }}" hreflang="zh-CN">Chinese version</a>
    <span>{{ post.reading_minutes }} min read</span>
  </div>
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <p>{{ post.description }}</p>
</article>
{% endfor %}
