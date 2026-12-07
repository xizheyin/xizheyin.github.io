---
layout: page
permalink: /publications/index.html
title: Publications and research
title_zh: 论文与研究
description: Published papers and ongoing Rust soundness analysis research by Xizhe Yin.
---

<div class="lang-zh" markdown="1">

# 论文与研究

## 已发表论文

### FRIES: Fuzzing Rust Library Interactions via Efficient Ecosystem-Guided Target Generation

**Xizhe Yin**, Yang Feng, Qingkai Shi, Zixi Liu, Hongwang Liu, and Baowen Xu. *Proceedings of the ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA 2024)*, CCF-A.

FRIES 从真实下游客户端的编译器 MIR 中挖掘 API 使用模式、数据依赖与调用顺序，自动合成可编译、可执行的库交互模糊测试目标。该方法在 20 个流行 Rust 库上达到 62% 的 API 覆盖率，共报告 130 个缺陷，其中 84 个为此前未知缺陷。

[DOI 链接](https://doi.org/10.1145/3650212.3680348)

### An Empirical Study of Rust-Specific Bugs in the rustc Compiler

Zixi Liu, Yang Feng, Yunbo Ni, Shaohua Li, **Xizhe Yin**, Qingkai Shi, Baowen Xu, and Zhendong Su. *Proceedings of the ACM SIGPLAN Conference on Object-Oriented Programming, Systems, Languages, and Applications (OOPSLA 2025)*, CCF-A.

系统分析了 2022 至 2024 年间报告的 301 个与 Rust 特有语言机制相关的 `rustc` 编译器问题，归纳了类型系统、生命周期模型、HIR 与 MIR 转换、不稳定特性以及高级 Trait 用法中的高频缺陷来源与非崩溃错误检测挑战。

[预印本 (arXiv)](https://arxiv.org/abs/2503.23985)

## 审稿中工作

### Reaper

**第一作者** · 审稿中。

我们在 `rustc` MIR 上构建了流敏感静态分析工具 Reaper，通过三域抽象解释联合追踪安全 Rust API 内部 `unsafe` 实现中的所有权、对象有效性与内存布局，同时检查函数体内部的指令级未定义行为与跨越公开安全边界的契约违规。在大规模 Rust 生态扫描中，Reaper 在 83 个 crates 中检出了 114 个此前未知的健全性缺陷，其中 45 个已获维护者或 RustSec 确认，27 个已修复。

[已公开的 RustSec 安全公告记录](/vulnerabilities/)

</div>

<div class="lang-en" markdown="1">

# Publications and research

## Published papers

### FRIES: Fuzzing Rust Library Interactions via Efficient Ecosystem-Guided Target Generation

**Xizhe Yin**, Yang Feng, Qingkai Shi, Zixi Liu, Hongwang Liu, and Baowen Xu. *Proceedings of the ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA 2024)*, CCF-A.

FRIES mines API usage and call sequences from Rust client code to generate executable fuzz targets for library interactions. It reached 62% API coverage across 20 popular libraries and reported 130 bugs, including 84 previously unknown bugs.

[DOI](https://doi.org/10.1145/3650212.3680348)

### An Empirical Study of Rust-Specific Bugs in the rustc Compiler

Zixi Liu, Yang Feng, Yunbo Ni, Shaohua Li, **Xizhe Yin**, Qingkai Shi, Baowen Xu, and Zhendong Su. *Proceedings of the ACM SIGPLAN Conference on Object-Oriented Programming, Systems, Languages, and Applications (OOPSLA 2025)*, CCF-A.

The study analyzes 301 Rust-specific compiler issues reported from 2022 to 2024 and characterizes recurring bug sources across the type system, lifetime model, HIR and MIR, unstable features, and advanced trait usage.

[Preprint](https://arxiv.org/abs/2503.23985)

## Work under review

### Reaper

**First author** · Under review.

We built Reaper, a flow-sensitive static analyzer on `rustc` MIR that uses three-domain abstract interpretation to jointly track ownership, object validity, and memory layout inside `unsafe` implementations of safe Rust APIs, checking soundness obligations both within function bodies and across public safe boundaries. In a large-scale scan of Rust crates, Reaper uncovered 114 previously unknown soundness defects across 83 crates, with 45 acknowledged by maintainers or RustSec and 27 fixed.

[Selected public RustSec records](/vulnerabilities/)

</div>
