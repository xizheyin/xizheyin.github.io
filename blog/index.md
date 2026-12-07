---
layout: page
title: Blog
permalink: /blog/
description: Technical essays and series by Xizhe Yin on Generative Software Engineering, AI Coding, Rust memory safety, static analysis, and compiler internals.
---

# Blog

Technical essays in Chinese on Generative Software Engineering, AI-assisted systems building, Rust soundness, MIR static analysis, and `rustc` internals.

## Series · 生成式软件工程与 AI Coding 实践

一套将 **AI Coding 多维风险控制体系**、南京大学蒋炎岩（jyy）老师公开课[《生成式软件工程》（2026 秋）](https://jyywiki.cn/GSE/2026/)的核心脉络，与编译器、程序分析及 20 万行生产级 Rust 低延迟系统开发实践融会贯通的六章专题连载：

{% assign gse_series = site.posts | where: "series", "生成式软件工程与 AI Coding 实践" | sort: "series_order" %}
<ol class="series-index-list">
  {% for post in gse_series %}
  <li class="series-index-item">
    <div class="blog-index-meta">
      <span class="blog-index-topic">第 {{ post.series_order }} 章</span>
      <time class="report-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      {% if post.tags and post.tags.size > 0 %}<span class="blog-index-tags">{{ post.tags | join: " · " }}</span>{% endif %}
    </div>
    <h3 class="blog-index-title">
      <a href="{{ post.url | relative_url }}">{{ post.series_short | default: post.title | escape }}</a>
    </h3>
    {% if post.summary %}
    <p class="blog-index-summary">{{ post.summary | escape }}</p>
    {% endif %}
  </li>
  {% endfor %}
</ol>

## Standalone Essays · Rust 编译器与软件安全

{% assign standalone_posts = site.posts | where_exp: "item", "item.series == nil" %}
<ul class="blog-index-list">
  {% for post in standalone_posts %}
  <li class="blog-index-item">
    <div class="blog-index-meta">
      <time class="report-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      {% if post.topic %}<span class="blog-index-topic">{{ post.topic | escape }}</span>{% endif %}
    </div>
    <h3 class="blog-index-title">
      <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    </h3>
    {% if post.summary %}
    <p class="blog-index-summary">{{ post.summary | escape }}</p>
    {% else %}
    <p class="blog-index-summary">{{ post.excerpt | strip_html | truncate: 180 }}</p>
    {% endif %}
    {% if post.tags and post.tags.size > 0 %}
    <p class="blog-index-tags">{{ post.tags | join: " · " }}</p>
    {% endif %}
  </li>
  {% endfor %}
</ul>
