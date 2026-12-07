---
layout: page
permalink: /publications/index.html
title: Publications and research
description: Published papers and ongoing Rust soundness analysis research by Xizhe Yin.
---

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
