---
layout: page
title: Blog
title_zh: 技术博客
permalink: /blog/
description: Technical essays and series by Xizhe Yin on Generative Software Engineering, AI Coding, Rust memory safety, static analysis, and compiler internals.
---

<h1><span class="lang-zh">技术博客</span><span class="lang-en">Blog</span></h1>

<p class="lang-zh">围绕生成式软件工程、AI 辅助系统构建、Rust 安全抽象健全性、MIR 静态分析与 <code>rustc</code> 编译器内部机制的深度中文技术文章。</p>
<p class="lang-en">In-depth technical essays (written in Chinese) on Generative Software Engineering, AI-assisted systems building, Rust soundness, MIR static analysis, and <code>rustc</code> internals.</p>

<h2><span class="lang-zh">专题连载 · 生成式软件工程与 AI Coding 实践</span><span class="lang-en">Series · Generative Software Engineering &amp; AI Coding Practice</span></h2>

<p class="lang-zh">一套将 <strong>AI Coding 多维风险控制体系</strong>、南京大学蒋炎岩（jyy）老师公开课<a href="https://jyywiki.cn/GSE/2026/">《生成式软件工程》（2026 秋）</a>的核心脉络，与编译器、程序分析及生产级 Rust 量化低延迟系统开发实践融会贯通的六章专题连载：</p>
<p class="lang-en">A six-chapter series (in Chinese) synthesizing a multi-dimensional risk-control framework for AI Coding, Nanjing University’s <a href="https://jyywiki.cn/GSE/2026/"><em>Generative Software Engineering</em> (Fall 2026, Yanyan Jiang)</a> course, and practical lessons from compiler internals, program analysis, and production low-latency Rust systems:</p>

{% assign gse_series = site.posts | where: "series", "生成式软件工程与 AI Coding 实践" | sort: "series_order" %}
<ol class="series-index-list">
  {% for post in gse_series %}
  <li class="series-index-item">
    <div class="blog-index-meta">
      <span class="blog-index-topic"><span class="lang-zh">第 {{ post.series_order }} 章</span><span class="lang-en">Chapter {{ post.series_order }} · ZH</span></span>
      <time class="report-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      {% if post.tags and post.tags.size > 0 %}<span class="blog-index-tags">{{ post.tags | join: " · " }}</span>{% endif %}
    </div>
    <h3 class="blog-index-title">
      <a href="{{ post.url | relative_url }}"><span class="lang-zh">{{ post.series_short | default: post.title | escape }}</span><span class="lang-en">{{ post.title_en | default: post.series_short | default: post.title | escape }}</span></a>
    </h3>
    {% if post.summary %}
    <p class="blog-index-summary"><span class="lang-zh">{{ post.summary | escape }}</span><span class="lang-en">{{ post.summary_en | default: post.summary | escape }}</span></p>
    {% endif %}
  </li>
  {% endfor %}
</ol>

<h2><span class="lang-zh">独立专文 · Rust 编译器与软件安全</span><span class="lang-en">Standalone Essays · Rust Compiler &amp; Software Security</span></h2>

{% assign standalone_posts = site.posts | where_exp: "item", "item.series == nil" %}
<ul class="blog-index-list">
  {% for post in standalone_posts %}
  <li class="blog-index-item">
    <div class="blog-index-meta">
      <time class="report-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      {% if post.topic %}<span class="blog-index-topic"><span class="lang-zh">{{ post.topic_zh | default: post.topic | escape }}</span><span class="lang-en">{{ post.topic | escape }} · ZH</span></span>{% endif %}
    </div>
    <h3 class="blog-index-title">
      <a href="{{ post.url | relative_url }}"><span class="lang-zh">{{ post.title | escape }}</span><span class="lang-en">{{ post.title_en | default: post.title | escape }}</span></a>
    </h3>
    {% if post.summary %}
    <p class="blog-index-summary"><span class="lang-zh">{{ post.summary | escape }}</span><span class="lang-en">{{ post.summary_en | default: post.summary | escape }}</span></p>
    {% else %}
    <p class="blog-index-summary">{{ post.excerpt | strip_html | truncate: 180 }}</p>
    {% endif %}
    {% if post.tags and post.tags.size > 0 %}
    <p class="blog-index-tags">{{ post.tags | join: " · " }}</p>
    {% endif %}
  </li>
  {% endfor %}
</ul>
