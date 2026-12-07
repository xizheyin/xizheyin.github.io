---
layout: page
title: About
description: Xizhe Yin is a Ph.D. student at Nanjing University, a Rust compiler contributor, and a researcher in program analysis, software security, and agent reliability.
---

# Xizhe Yin <span lang="zh-CN">尹熙喆</span>

I am a Ph.D. candidate in Software Engineering at Nanjing University, advised by Baowen Xu and Yang Feng. I also contribute to the official Rust compiler (`rustc`) and serve on the Rust Triage Team ([team record](https://github.com/rust-lang/team/pull/1933)).

<div class="profile-links"><a href="{{ '/publications/' | relative_url }}">Publications &amp; research</a><a href="{{ '/open-source/' | relative_url }}">Open-source contributions</a><a href="{{ '/vulnerabilities/' | relative_url }}">Vulnerability reports</a><a href="{{ '/blog/' | relative_url }}">Technical blog</a><a href="{{ '/file/Xizhe_Yin_Resume_202611.pdf' | relative_url }}">CV in Chinese (PDF)</a></div>

## Research directions

My work sits at the intersection of programming languages, systems software, and automated verification, organized around four directions:

- **Program Analysis &amp; Rust Safety** — Static abstract interpretation on `rustc` MIR, soundness verification of `unsafe` abstractions, ecosystem-guided fuzz target synthesis, and static concurrency / false-sharing detection.
- **Compiler Reliability &amp; Toolchains** — Empirical characterization of Rust-specific compiler defects, structured diagnostic infrastructure in `rustc`, and runtime UB precondition checks in the Rust standard library.
- **Software Supply-Chain Security** — Ecosystem-wide vulnerability propagation, downstream repair latency, and cross-crate function-level reachability under feature gates and monomorphization.
- **Coding-Agent Infrastructure &amp; Reliability** — Task-specific harnesses, deterministic validation gates for large-scale systems engineering, and hypothesis-driven fuzzing of coding-agent skills.

## Current work

Since April 2026, I have been developing a production high-frequency trading system in Rust. My work spans roughly 200,000 lines across market-data parsing, order-book and normalization logic, feature and model execution, and alpha generation—enforcing explicit ownership boundaries, low-latency idioms, and strict discipline around `unsafe` and interior mutability. We verify pipeline changes through deterministic event-by-event replay and shadow validation across trading dates and instrument combinations. Alongside systems development, I build task-specific harnesses and validation gates for coding agents while keeping architecture, domain semantics, and final review under human control.

## Research and publications

All published papers and active research projects ([full details &rarr;]({{ '/publications/' | relative_url }})):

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
    <div class="research-header"><strong>Reaper: Detecting Soundness Violations in Rust Safe Abstractions with Three-Domain Static Analysis</strong> <span class="research-meta">First author · OOPSLA 2026 (Revision) · <a href="{{ '/vulnerabilities/' | relative_url }}">RustSec advisories</a></span></div>
    <p>Uses flow-sensitive MIR abstract interpretation to jointly model ownership, object validity, and memory layout in unsafe implementations of safe APIs, uncovering 114 previously unknown defects across 83 crates (45 acknowledged, 27 fixed).</p>
  </li>
  <li>
    <div class="research-header"><strong>Static Detection of False Sharing in Rust and C++</strong> <span class="research-meta">OOPSLA 2027 (Under Review)</span></div>
    <p>Jointly models byte-level memory layout, read/write behavior, and concurrency evidence across five storage forms without running the target program, detecting 20/20 known Rust cases, 22/26 known C++ cases, and 65 layout-verified findings across 20 projects.</p>
  </li>
  <li>
    <div class="research-header"><strong>SkillFuzz: Hypothesis-Driven Testing of Real Agent Skills</strong> <span class="research-meta">First author · Manuscript in progress</span></div>
    <p>Treats coding-agent skills as testable software artifacts by deriving falsifiable assumptions, generating single-violation task variants with Docker verifiers, and isolating skill-induced failures via paired trace review (48 confirmed defects across 18 skills).</p>
  </li>
  <li>
    <div class="research-header"><strong>Rust Ecosystem Vulnerability Propagation and Function-Level Reachability</strong> <span class="research-meta">First author · Empirical study</span></div>
    <p>Studies 2.49M propagation records across 712 RustSec advisories and 138,869 downstream crates, measuring transitive exposure (51.47% at depth &ge; 4), repair delay (344.8-day median first-hop latency), cross-crate call paths, and Cargo feature-gate impact.</p>
  </li>
</ul>

## Honors and scholarships

<div class="honor-highlights">
  <div class="honor-card">
    <span class="honor-badge">Top 10 University-Wide · 2024–2025</span>
    <strong>Xiaomi Special Scholarship <span lang="zh-CN">小米特等奖学金</span></strong>
    <p>Highest-tier Xiaomi scholarship at Nanjing University, awarded to 10 students across all faculties.</p>
  </div>
  <div class="honor-card">
    <span class="honor-badge">Ranked 3rd of 192 · 2022–2023</span>
    <strong>National Scholarship <span lang="zh-CN">国家奖学金</span></strong>
    <p>China's highest national academic honor for university students.</p>
  </div>
</div>

- **Samsung Scholarship** (<span lang="zh-CN">三星奖学金</span>), Nanjing University, 2022–2023 — ranked **1st of 192**
- **President's Special Scholarship for Ph.D. Students** (<span lang="zh-CN">博士生校长特别奖学金</span>), Nanjing University, 2023–2024
- **First-Class Doctoral Academic Scholarship**, Nanjing University, 2023–2024, 2024–2025, and 2025–2026
- **Sun Zhongxiu Scholarship** (2021–2022, top 10 of 192) and **People's Scholarships** (2019–2021)

## Education

- **Ph.D. in Software Engineering**, Nanjing University, 2023–present · Advised by Prof. Baowen Xu and Assoc. Prof. Yang Feng.
- **B.S. in Computer Science**, Nanjing University, 2019–2023 · GPA **4.5/5.0**, ranked **4th of 192** students (90+ average across core courses including Compiler Principles, Operating Systems, Algorithms, and Computer Systems).

## Teaching

I co-authored the Rust programming textbook for China's Ministry of Education **101 Plan**, writing over 100,000 Chinese characters across chapters on modules, concurrency, unsafe Rust, advanced paradigms, and project practice. At Nanjing University, I have served as a teaching assistant for *Compiler Principles* (five semesters), *The Rust Programming Language*, and *Operating Systems*.

## Contact

[xizheyin@smail.nju.edu.cn](mailto:xizheyin@smail.nju.edu.cn) · [GitHub](https://github.com/xizheyin)
