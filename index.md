---
layout: page
title: About
title_zh: 关于
description: Xizhe Yin is a Ph.D. candidate at Nanjing University, a Rust compiler contributor, and a builder of low-latency quantitative systems in Rust.
---

<div class="lang-zh" markdown="1">

# 尹熙喆 <span>Xizhe Yin</span>

我是南京大学软件工程专业博士研究生（2023 年于南京大学获计算机科学与技术学士学位），师从徐宝文教授与冯洋副教授。我的研究聚焦于 Rust 生态的程序分析、内存安全健全性（Soundness）与编译器可靠性，相关成果发表于 ISSTA 与 OOPSLA，并有多项发现被收录为 [RustSec 安全公告]({{ '/vulnerabilities/' | relative_url }})。同时，我也是 Rust 官方编译器（`rustc`）与标准库的活跃贡献者，并担任 **Rust Triage Team** 成员（[团队记录](https://github.com/rust-lang/team/pull/1933)）。

目前，我在工业界使用 Rust 开发生产级量化低延迟交易系统，工作覆盖行情解析、订单簿维护、特征与模型执行以及 Alpha 生成链路，并依托逐事件确定性回放与面向 Coding Agent 的专用验证 Harness 保障系统演进的语义精确性与低时延表现。

<div class="profile-links"><a href="{{ '/publications/' | relative_url }}">论文与研究</a><a href="{{ '/open-source/' | relative_url }}">开源贡献</a><a href="{{ '/vulnerabilities/' | relative_url }}">漏洞报告</a><a href="{{ '/blog/' | relative_url }}">技术博客</a><a href="{{ '/file/Xizhe_Yin_Resume_202611.pdf' | relative_url }}">中文简历 (PDF)</a></div>

## 论文与研究

- **FRIES: Fuzzing Rust Library Interactions via Efficient Ecosystem-Guided Target Generation** — 第一作者，*ISSTA 2024*（CCF-A）· [DOI](https://doi.org/10.1145/3650212.3680348)。从真实下游客户端的编译器 MIR 中挖掘 API 调用序列与依赖关系以合成模糊测试目标，在 20 个流行库上达到 62% API 覆盖率，检出 130 个缺陷（84 个此前未知）。
- **An Empirical Study of Rust-Specific Bugs in the `rustc` Compiler** — 合作作者，*OOPSLA 2025*（CCF-A）· [预印本](https://arxiv.org/abs/2503.23985)。系统剖析 301 个 Rust 特有编译器缺陷，刻画类型系统、生命周期模型、HIR/MIR 降级与 Trait 求解中的高频缺陷来源。
- **Reaper** — 第一作者，审稿中 · [RustSec 安全公告]({{ '/vulnerabilities/' | relative_url }})。在 `rustc` MIR 上构建流敏感三域静态分析，联合建模安全 API 内部 `unsafe` 实现的所有权、对象有效性与内存布局，在 83 个 crates 中检出 114 个此前未知的健全性缺陷（45 个获确认，27 个已修复）。

## 荣誉与奖学金

- <strong class="honor-emphasis">小米特等奖学金</strong>，南京大学，2024–2025 —— **全校仅 10 人**，覆盖全校各院系的最高等级小米奖学金
- <strong class="honor-emphasis">国家奖学金</strong>，教育部，2022–2023 —— **中国高校学生最高国家级荣誉**（全国约前 0.2%，**年级排名 3 / 192**）
- **博士生校长特别奖学金**，南京大学，2023–2024 —— 面向全校拔尖博士研究生的校长特别奖学金
- **三星奖学金**，南京大学，2022–2023 —— **年级排名第 1（1 / 192）**，全校级差额评选企业奖学金
- **博士生一等学业奖学金**，南京大学，2023–2026（连续三年）
- **孙钟秀奖学金**，南京大学，2021–2022 —— 年级前 10（10 / 192）
- **人民奖学金**，南京大学，2019–2021

## 教育经历

- **软件工程 博士在读**，南京大学，2023–至今 · 导师：徐宝文教授、冯洋副教授。
- **计算机科学与技术 学士**，南京大学，2019–2023 · GPA 4.5 / 5.0，年级排名 4 / 192。

## 教学与教材

参与合著教育部 **“101 计划”** 核心教材《Rust 程序设计语言》（负责模块化、并发编程、不安全 Rust 及项目实践等章节）。曾任南京大学《编译原理》（五学期）、《Rust 程序设计语言》与《操作系统》课程助教。

## 联系方式

[xizheyin@smail.nju.edu.cn](mailto:xizheyin@smail.nju.edu.cn) · [GitHub](https://github.com/xizheyin)

</div>

<div class="lang-en" markdown="1">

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

</div>
