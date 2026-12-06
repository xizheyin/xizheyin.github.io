---
layout: page
permalink: /publications/index.html
title: Publications and research
description: Publications and current research by Xizhe Yin in Rust static analysis, software security, and agent testing.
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

## Current manuscripts and projects

### Reaper: Detecting Soundness Violations in Rust Safe Abstractions with Three-Domain Static Analysis

**First author** · OOPSLA 2026, revision.

Reaper uses flow-sensitive MIR abstract interpretation to analyze ownership, object validity, and memory layout in unsafe implementations of safe Rust APIs. Its ecosystem study reported 114 findings across 83 crates. The original evaluation snapshot recorded 45 maintainer or RustSec acknowledgements and 27 fixes.

[Selected public RustSec records](/vulnerabilities/)

### Static Detection of False Sharing in Rust and C++

OOPSLA 2027, under review.

This work statically analyzes memory layout, read/write behavior, and concurrency evidence to find false sharing without running the target program. In the current evaluation, it finds 20 of 20 known Rust cases and 22 of 26 known C++ cases.

### SkillFuzz: Hypothesis-driven testing of real Agent Skills

**First author** · Manuscript in progress.

SkillFuzz derives testable assumptions from skill files and generates task variants that violate one assumption at a time. Paired runs with and without a skill, followed by execution-trace review, confirmed 48 defects across 18 skills.

### Rust vulnerability propagation and function-level reachability

**First author** · Empirical study.

This study examines how RustSec advisories propagate through downstream dependencies, how long downstream repairs take, and whether vulnerable functions are reachable through cross-crate call paths. Its dataset includes 712 advisories and 138,869 downstream crates.
