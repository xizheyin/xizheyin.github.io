---
layout: page
title: About
description: Xizhe Yin is a Ph.D. student at Nanjing University, a Rust compiler contributor, and a researcher in software security and program analysis.
---

# Xizhe Yin <span lang="zh-CN">尹熙喆</span>

I am a Ph.D. student at Nanjing University, advised by Baowen Xu and Yang Feng. I study how to find bugs in Rust libraries, how those bugs reach other people's programs, and how to test the tools developers use. I also contribute to the Rust compiler and serve on its Triage Team. [Rust team record](https://github.com/rust-lang/team/pull/1933)

<div class="profile-links"><a href="{{ '/open-source/' | relative_url }}">Open-source contributions</a><a href="{{ '/vulnerabilities/' | relative_url }}">Vulnerability reports</a><a href="{{ '/file/Xizhe_Yin_Resume_202611.pdf' | relative_url }}">CV in Chinese (PDF)</a></div>

## Current work

Since April 2026, I have been working on the migration of a production high-frequency trading system from C++ to Rust. The work covers roughly 200,000 lines across parsing, order-book and normalization logic, feature and model processing, and alpha generation. We compare Rust and C++ replay outputs event by event across dates and trading combinations. I also build task-specific harnesses and validation gates for coding agents, while keeping system design, business semantics, and final review under human control.

## Research and publications

My first-author ISSTA paper, **FRIES**, studies how Rust libraries are used together. We used examples from real programs to generate tests, finding 84 previously unknown bugs. I also co-authored an OOPSLA study of 301 Rust-specific compiler issues. [FRIES (ISSTA 2024)](https://doi.org/10.1145/3650212.3680348) · [Compiler study (OOPSLA 2025)](https://arxiv.org/abs/2503.23985)

My current work looks at memory safety in Rust, false sharing in parallel Rust and C++ programs, and the reliability of coding-agent skills. [Research and publications]({{ '/publications/' | relative_url }})

## Teaching

I helped write the Rust programming textbook for China's 101 Plan, contributing chapters on modules, concurrency, unsafe Rust, and project work. At Nanjing University I have been a teaching assistant for Compiler Principles (five semesters), Operating Systems, and the Rust Programming Language course.

## Education and honors

- **Ph.D. in Software Engineering**, Nanjing University, 2023–present. Research areas include software quality, program analysis, software supply-chain security, and agent reliability.
- **B.S. in Computer Science**, Nanjing University, 2019–2023. GPA 4.5/5, ranked 4th of 192 students.
- **National Scholarship**, 2022–2023, ranked 3rd of 192.
- **Xiaomi Special Scholarship**, 2024–2025, awarded to 10 students university-wide.
- Other awards include the Samsung Scholarship, the President's Special Scholarship for Ph.D. Students, and multiple doctoral academic scholarships.

## Contact

[xizheyin@smail.nju.edu.cn](mailto:xizheyin@smail.nju.edu.cn) · [GitHub](https://github.com/xizheyin)
