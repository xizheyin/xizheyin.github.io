---
layout: page
title: About
description: Xizhe Yin is a Ph.D. candidate at Nanjing University, a Rust compiler contributor, and a builder of low-latency quantitative systems in Rust.
---

# Xizhe Yin <span lang="zh-CN">尹熙喆</span>

I am a Ph.D. candidate in Software Engineering at Nanjing University, advised by Prof. Baowen Xu and Assoc. Prof. Yang Feng, where I also earned my B.S. in Computer Science. My research focuses on program analysis, memory-safety soundness, and compiler reliability in the Rust ecosystem—building `rustc` MIR static analyzers and ecosystem-guided fuzzers to uncover soundness violations in `unsafe` abstractions, library-interaction bugs, and compiler defects, with work published at **ISSTA** and **OOPSLA** and findings documented in multiple [RustSec advisories]({{ '/vulnerabilities/' | relative_url }}).

In industry, I build production quantitative low-latency trading systems in Rust across market-data ingestion, order-book maintenance, feature and model execution, and alpha pipelines. I focus on explicit ownership boundaries, zero-allocation and low-jitter hot paths, deterministic event-by-event replay validation, and task-specific verification harnesses for agent-assisted systems engineering.

In the Rust open-source community, I contribute to the official Rust compiler (`rustc`) and standard library—including diagnostic infrastructure fixes and `unsafe` precondition checks shipped in Rust 1.90—and serve on the **Rust Triage Team** ([team record](https://github.com/rust-lang/team/pull/1933)), working on `triagebot` workflow automation and co-authoring the Rust textbook for China's Ministry of Education **101 Plan**.

<div class="profile-links"><a href="{{ '/publications/' | relative_url }}">Publications &amp; research</a><a href="{{ '/open-source/' | relative_url }}">Open-source contributions</a><a href="{{ '/vulnerabilities/' | relative_url }}">Vulnerability reports</a><a href="{{ '/blog/' | relative_url }}">Technical blog</a><a href="{{ '/file/Xizhe_Yin_Resume_202611.pdf' | relative_url }}">CV in Chinese (PDF)</a></div>

## Research and publications

Published papers and work under review ([full details &rarr;]({{ '/publications/' | relative_url }})):

<ul class="research-overview">
  <li>
    <div class="research-header"><strong>FRIES: Fuzzing Rust Library Interactions via Efficient Ecosystem-Guided Target Generation</strong> <span class="research-meta">First author · ISSTA 2024 (CCF-A) · <a href="https://doi.org/10.1145/3650212.3680348">DOI</a></span></div>
    <p>Mines API data/control dependencies and call sequences from real-world client MIR to synthesize compilable fuzz targets, reaching 62% API coverage across 20 popular libraries and finding 130 bugs (84 previously unknown).</p>
  </li>
  <li>
    <div class="research-header"><strong>An Empirical Study of Rust-Specific Bugs in the <code>rustc</code> Compiler</strong> <span class="research-meta">Co-author · OOPSLA 2025 (CCF-A) · <a href="https://arxiv.org/abs/2503.23985">Preprint</a></span></div>
    <p>Analyzes 301 Rust-specific compiler defects (2022–2024) across the type system, lifetime model, HIR/MIR lowering, unstable features, and advanced trait solving, identifying oracle gaps for non-crash soundness bugs.</p>
  </li>
  <li>
    <div class="research-header"><strong>Reaper</strong> <span class="research-meta">First author · Under review · <a href="{{ '/vulnerabilities/' | relative_url }}">RustSec advisories</a></span></div>
    <p>Performs flow-sensitive three-domain abstract interpretation on <code>rustc</code> MIR to jointly model ownership, object validity, and memory layout inside <code>unsafe</code> implementations of safe Rust APIs, uncovering 114 previously unknown soundness defects across 83 crates (45 acknowledged, 27 fixed).</p>
  </li>
</ul>

## Honors and scholarships

<ul class="honor-list">
  <li class="is-featured"><span class="honor-pill">Top 10 University-Wide</span> <strong>Xiaomi Special Scholarship</strong> (<span lang="zh-CN">小米特等奖学金</span>), Nanjing University, 2024–2025 — highest-tier Xiaomi scholarship across all faculties</li>
  <li class="is-featured"><span class="honor-pill">National Honor · 3rd / 192</span> <strong>National Scholarship</strong> (<span lang="zh-CN">国家奖学金</span>), Ministry of Education, 2022–2023</li>
  <li><strong>President's Special Scholarship for Ph.D. Students</strong> (<span lang="zh-CN">博士生校长特别奖学金</span>), Nanjing University, 2023–2024</li>
  <li><strong>Samsung Scholarship</strong> (<span lang="zh-CN">三星奖学金</span>), Nanjing University, 2022–2023 — ranked 1st of 192</li>
  <li><strong>First-Class Doctoral Academic Scholarship</strong> (<span lang="zh-CN">博士生一等学业奖学金</span>), Nanjing University, 2023–2024, 2024–2025, and 2025–2026</li>
  <li><strong>Sun Zhongxiu Scholarship</strong> (<span lang="zh-CN">孙钟秀奖学金</span>), Nanjing University, 2021–2022 — top 10 of 192</li>
  <li><strong>People's Scholarships</strong> (<span lang="zh-CN">人民奖学金</span>), Nanjing University, 2019–2021</li>
</ul>

## Education

- **Ph.D. in Software Engineering**, Nanjing University, 2023–present · Advised by Prof. Baowen Xu and Assoc. Prof. Yang Feng.
- **B.S. in Computer Science**, Nanjing University, 2019–2023 · GPA **4.5/5.0**, ranked **4th of 192** students (90+ average across core courses including Compiler Principles, Operating Systems, Algorithms, and Computer Systems).

## Teaching

I co-authored the Rust programming textbook for China's Ministry of Education **101 Plan**, writing over 100,000 Chinese characters across chapters on modules, concurrency, unsafe Rust, advanced paradigms, and project practice. At Nanjing University, I have served as a teaching assistant for *Compiler Principles* (five semesters), *The Rust Programming Language*, and *Operating Systems*.

## Contact

[xizheyin@smail.nju.edu.cn](mailto:xizheyin@smail.nju.edu.cn) · [GitHub](https://github.com/xizheyin)
