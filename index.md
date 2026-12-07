---
layout: page
title: About
description: Xizhe Yin is a Ph.D. candidate at Nanjing University, a Rust compiler contributor, and a builder of low-latency quantitative systems in Rust.
---

# Xizhe Yin <span lang="zh-CN">尹熙喆</span>

I am a Ph.D. candidate in Software Engineering at Nanjing University (B.S. in Computer Science, 2023), advised by Baowen Xu and Yang Feng. My research focuses on program analysis, memory-safety soundness, and compiler reliability in Rust, with work published at ISSTA and OOPSLA and multiple [RustSec advisories]({{ '/vulnerabilities/' | relative_url }}). I also contribute to the official Rust compiler (`rustc`) and standard library, and serve on the **Rust Triage Team** ([team record](https://github.com/rust-lang/team/pull/1933)).

Currently, I build production quantitative low-latency trading systems in Rust across market-data processing, order-book logic, feature/model execution, and alpha generation, backed by deterministic event-by-event replay and verification harnesses for coding agents.

<div class="profile-links"><a href="{{ '/publications/' | relative_url }}">Publications &amp; research</a><a href="{{ '/open-source/' | relative_url }}">Open-source contributions</a><a href="{{ '/vulnerabilities/' | relative_url }}">Vulnerability reports</a><a href="{{ '/blog/' | relative_url }}">Technical blog</a><a href="{{ '/file/Xizhe_Yin_Resume_202611.pdf' | relative_url }}">CV in Chinese (PDF)</a></div>

## Research and publications

- **FRIES: Fuzzing Rust Library Interactions via Efficient Ecosystem-Guided Target Generation** — First author, *ISSTA 2024* (CCF-A) · [DOI](https://doi.org/10.1145/3650212.3680348). Synthesizes fuzz targets from real-world client MIR dependencies, reaching 62% API coverage across 20 libraries and finding 130 bugs (84 previously unknown).
- **An Empirical Study of Rust-Specific Bugs in the `rustc` Compiler** — Co-author, *OOPSLA 2025* (CCF-A) · [Preprint](https://arxiv.org/abs/2503.23985). Characterizes 301 Rust-specific compiler defects across the type system, lifetime model, HIR/MIR lowering, and trait solving.
- **Reaper** — First author, under review · [RustSec advisories]({{ '/vulnerabilities/' | relative_url }}). Flow-sensitive three-domain MIR static analysis modeling ownership, object validity, and memory layout in `unsafe` implementations of safe Rust APIs; uncovered 114 previously unknown soundness defects across 83 crates (45 acknowledged, 27 fixed).

## Honors and scholarships

- <strong class="honor-emphasis">Xiaomi Special Scholarship (小米特等奖学金)</strong>, Nanjing University, 2024–2025 — **Only 10 recipients university-wide**; highest-tier Xiaomi scholarship across all faculties
- <strong class="honor-emphasis">National Scholarship (国家奖学金)</strong>, Ministry of Education, 2022–2023 — **China's highest national student honor** (top ~0.2% nationwide; **ranked 3rd of 192**)
- **President's Special Scholarship for Ph.D. Students** (博士生校长特别奖学金), Nanjing University, 2023–2024 — Selective university-wide presidential fellowship for top doctoral candidates
- **Samsung Scholarship** (三星奖学金), Nanjing University, 2022–2023 — **Ranked 1st of 192**; selective university-wide corporate scholarship
- **First-Class Doctoral Academic Scholarship** (博士生一等学业奖学金), Nanjing University, 2023–2026 (three consecutive years)
- **Sun Zhongxiu Scholarship** (孙钟秀奖学金), Nanjing University, 2021–2022 — Top 10 of 192
- **People's Scholarships** (人民奖学金), Nanjing University, 2019–2021

## Education

- **Ph.D. in Software Engineering**, Nanjing University, 2023–present · Advised by Prof. Baowen Xu and Assoc. Prof. Yang Feng.
- **B.S. in Computer Science**, Nanjing University, 2019–2023 · GPA 4.5/5.0, ranked 4th of 192.

## Teaching

Co-authored the Rust programming textbook for China's Ministry of Education **101 Plan** (modules, concurrency, unsafe Rust, and project practice). Teaching assistant at Nanjing University for *Compiler Principles* (five semesters), *The Rust Programming Language*, and *Operating Systems*.

## Contact

[xizheyin@smail.nju.edu.cn](mailto:xizheyin@smail.nju.edu.cn) · [GitHub](https://github.com/xizheyin)
