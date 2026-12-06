---
layout: page
title: Open source
permalink: /open-source/
description: Rust compiler contributions, projects, and a repository-by-repository index of Xizhe Yin's public pull requests.
---

# Open source

I contribute to the Rust compiler and its developer tools. I also worked on RISC-V support for Buck2, Meta’s build system, and maintain a terminal coding agent written in Rust.

## Inside the Rust compiler

**Keeping compiler messages consistent.** A diagnostic can have a main message and several notes. If two messages reuse an argument name with different values, the compiler can print the wrong value in a translation. I changed how rustc saves and restores those arguments and documented the rule for contributors. [Compiler change #142724](https://github.com/rust-lang/rust/pull/142724) · [Compiler guide #2480](https://github.com/rust-lang/rustc-dev-guide/pull/2480)

**Catching mistakes in the standard library.** I added optional checks to unsafe operations on Rust's growable array, `Vec`. Tests cover calls made through both `Vec` and `String`. The change shipped in Rust 1.90. [Standard library #143877](https://github.com/rust-lang/rust/pull/143877)

**Helping maintainers review changes.** As a Rust Triage Team member, I also work on triagebot. One change links a contributor directly to the commit their branch fell behind. Another prevents the bot from sending the same reminder twice. [Team membership](https://github.com/rust-lang/team/pull/1933) · [triagebot #2009](https://github.com/rust-lang/triagebot/pull/2009) · [triagebot #2148](https://github.com/rust-lang/triagebot/pull/2148)

## Personal project

**DeepSeek Harness in Rust** · {{ site.data.repository_stars['xizheyin/deepseek-harness-rs'] }} stars. I built a terminal coding agent that reads project files, applies patches, and restores context when a developer resumes a session. [GitHub repository](https://github.com/xizheyin/deepseek-harness-rs)

## Pull requests by repository

{% assign prs = site.data.pull_requests %}
{% assign repos = prs | group_by: 'repository' | sort: 'size' | reverse %}
{% assign merged = prs | where: 'status', 'Merged' %}
I opened **{{ prs.size }} pull requests** across the **{{ repos.size }} upstream repositories** listed here. Maintainers merged **{{ merged.size }}**. Counts and repository stars are from **6 December 2026**.

{% for repo in repos %}
<details class="pr-group">
  <summary><strong>{{ repo.name | escape }}</strong> <span>{{ repo.size }} {% if repo.size == 1 %}PR{% else %}PRs{% endif %} · {{ repo.items | where: 'status', 'Merged' | size }} merged · {{ site.data.repository_stars[repo.name] }} stars</span></summary>
  {% if repo.name == 'meta/buck2' %}
  <p>Meta closed eight of my PRs when the changes landed. Each links to its commit below. The maintainers closed #947 after integrating the dependency updates separately.</p>
  {% endif %}
  <ul>
    {% for pr in repo.items %}
    <li><a href="https://github.com/{{ repo.name }}/pull/{{ pr.number }}">#{{ pr.number }} {{ pr.title | escape }}</a> <small>{{ pr.status }}{% if pr.outcome_url and pr.outcome_url != empty %} · <a href="{{ pr.outcome_url }}">{% if pr.status == 'Merged' %}Commit{% else %}Maintainer’s explanation{% endif %}</a>{% endif %}</small></li>
    {% endfor %}
  </ul>
</details>
{% endfor %}
