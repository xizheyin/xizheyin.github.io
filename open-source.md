---
layout: page
title: Open source
title_zh: 开源贡献
permalink: /open-source/
description: Rust compiler contributions, projects, and a repository-by-repository index of Xizhe Yin's public pull requests.
---

<div class="lang-zh" markdown="1">

# 开源贡献

我长期向 Rust 官方编译器（`rustc`）及其开发者工具链贡献代码，同时参与了 Meta 构建系统 Buck2 的 RISC-V 架构支持，并维护一个用 Rust 编写的终端编程 Agent。

## Rust 编译器与生态工具

**消除诊断框架中的参数污染。** 一条编译器报错往往由主诊断消息与若干子诊断（如 `note`、`help`）组成。旧实现中两者共用参数表，当同名参数绑定不同值时会导致格式化或翻译输出被静默覆盖。我重构了 `rustc` 诊断参数的快照、格式化与恢复生命周期，并在开发指南中补充了隔离规范。[编译器 PR #142724](https://github.com/rust-lang/rust/pull/142724) · [开发指南 PR #2480](https://github.com/rust-lang/rustc-dev-guide/pull/2480)

**为标准库补充运行时 UB 前置检查。** 我为标准库动态数组 `Vec` 的多个核心 `unsafe` 接口（如 `set_len`、`from_raw_parts_in`）增加了可选的未定义行为前置条件检查，并用测试覆盖了 `Vec` 与 `String` 委托调用路径。该改动已随 Rust 1.90 正式发布。[标准库 PR #143877](https://github.com/rust-lang/rust/pull/143877)

**改进社区评审自动化工具。** 作为 Rust Triage Team 成员，我也参与维护官方协作机器人 `triagebot`：包括自动将落后于上游分支的 PR 链接到具体分叉提交，以及避免重复发送分支落后提醒。[团队成员记录](https://github.com/rust-lang/team/pull/1933) · [triagebot #2009](https://github.com/rust-lang/triagebot/pull/2009) · [triagebot #2148](https://github.com/rust-lang/triagebot/pull/2148)

## 个人开源项目

**DeepSeek Harness in Rust** · {{ site.data.repository_stars['xizheyin/deepseek-harness-rs'] }} stars。使用 Rust 构建的面向代码仓库的终端编程助手，支持读取项目上下文、应用代码补丁，以及在会话中断恢复时接续此前工作状态。[GitHub 仓库](https://github.com/xizheyin/deepseek-harness-rs)

## 各仓库 Pull Request 记录

</div>

<div class="lang-en" markdown="1">

# Open source

I contribute to the Rust compiler and its developer tools. I also worked on RISC-V support for Buck2, Meta’s build system, and maintain a terminal coding agent written in Rust.

## Inside the Rust compiler

**Keeping compiler messages consistent.** A diagnostic can have a main message and several notes. If two messages reuse an argument name with different values, the compiler can print the wrong value in a translation. I changed how rustc saves and restores those arguments and documented the rule for contributors. [Compiler change #142724](https://github.com/rust-lang/rust/pull/142724) · [Compiler guide #2480](https://github.com/rust-lang/rustc-dev-guide/pull/2480)

**Catching mistakes in the standard library.** I added optional checks to unsafe operations on Rust's growable array, `Vec`. Tests cover calls made through both `Vec` and `String`. The change shipped in Rust 1.90. [Standard library #143877](https://github.com/rust-lang/rust/pull/143877)

**Helping maintainers review changes.** As a Rust Triage Team member, I also work on triagebot. One change links a contributor directly to the commit their branch fell behind. Another prevents the bot from sending the same reminder twice. [Team membership](https://github.com/rust-lang/team/pull/1933) · [triagebot #2009](https://github.com/rust-lang/triagebot/pull/2009) · [triagebot #2148](https://github.com/rust-lang/triagebot/pull/2148)

## Personal project

**DeepSeek Harness in Rust** · {{ site.data.repository_stars['xizheyin/deepseek-harness-rs'] }} stars. I built a terminal coding agent that reads project files, applies patches, and restores context when a developer resumes a session. [GitHub repository](https://github.com/xizheyin/deepseek-harness-rs)

## Pull requests by repository

</div>

{% assign prs = site.data.pull_requests %}
{% assign repos = prs | group_by: 'repository' | sort: 'size' | reverse %}
{% assign merged = prs | where: 'status', 'Merged' %}
<p class="lang-zh">我在下列 <strong>{{ repos.size }} 个上游开源仓库</strong>中共提交了 <strong>{{ prs.size }} 个 Pull Request</strong>，其中 <strong>{{ merged.size }} 个已合并</strong>（统计与 Star 数截至 <strong>2026 年 12 月 6 日</strong>）。</p>
<p class="lang-en">I opened <strong>{{ prs.size }} pull requests</strong> across the <strong>{{ repos.size }} upstream repositories</strong> listed here. Maintainers merged <strong>{{ merged.size }}</strong>. Counts and repository stars are from <strong>6 December 2026</strong>.</p>

{% for repo in repos %}
{% assign repo_merged = repo.items | where: 'status', 'Merged' | size %}
<details class="pr-group">
  <summary><strong>{{ repo.name | escape }}</strong> <span class="lang-zh">{{ repo.size }} 个 PR · {{ repo_merged }} 个已合并 · {{ site.data.repository_stars[repo.name] }} stars</span><span class="lang-en">{{ repo.size }} {% if repo.size == 1 %}PR{% else %}PRs{% endif %} · {{ repo_merged }} merged · {{ site.data.repository_stars[repo.name] }} stars</span></summary>
  {% if repo.name == 'meta/buck2' %}
  <p class="lang-zh">Meta 内部系统在代码落地时以内部同步方式合入并关闭了其中 8 个 PR（下方均附对应落地 Commit 链接）；#947 在维护者单独集成依赖更新后关闭。</p>
  <p class="lang-en">Meta closed eight of my PRs when the changes landed. Each links to its commit below. The maintainers closed #947 after integrating the dependency updates separately.</p>
  {% endif %}
  <ul>
    {% for pr in repo.items %}
    <li><a href="https://github.com/{{ repo.name }}/pull/{{ pr.number }}">#{{ pr.number }} {{ pr.title | escape }}</a> <small><span class="lang-zh">{% case pr.status %}{% when 'Merged' %}已合并{% when 'Open' %}开启中{% when 'Closed' %}已关闭{% when 'Superseded' %}已替代{% else %}{{ pr.status }}{% endcase %}</span><span class="lang-en">{{ pr.status }}</span>{% if pr.outcome_url and pr.outcome_url != empty %} · <a href="{{ pr.outcome_url }}"><span class="lang-zh">{% if pr.status == 'Merged' %}提交记录{% else %}维护者说明{% endif %}</span><span class="lang-en">{% if pr.status == 'Merged' %}Commit{% else %}Maintainer’s explanation{% endif %}</span></a>{% endif %}</small></li>
    {% endfor %}
  </ul>
</details>
{% endfor %}
