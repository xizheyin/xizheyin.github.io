---
layout: page
title: Vulnerabilities & bug reports
permalink: /vulnerabilities/
description: RustSec advisories from the Reaper project and Xizhe Yin’s public bug reports for Rust libraries, rustc, and rustdoc.
---

# Vulnerabilities & bug reports

{% assign advisories = site.data.research_advisories %}
{% assign personal_advisories = advisories | where: 'issue_by', 'xizheyin' %}
{% assign reports = site.data.bug_reports %}
{% assign responses = reports | where: 'group', 'response' %}
{% assign open_reports = reports | where: 'group', 'open' %}
I study memory safety in Rust libraries and test tools such as the compiler and its documentation generator. This page links to **{{ personal_advisories.size | plus: reports.size }} public issues I opened**, including the original reports for **{{ personal_advisories.size }}** of the advisories below.

[Published advisories](#published-advisories) · [Fixes and responses](#fixes-and-responses) · [Open reports](#open-reports)

## Published advisories

RustSec published **{{ advisories.size }} advisories** for findings from our Reaper research. As of **6 December 2026**, the records carry RustSec identifiers and list no associated CVE numbers. A single advisory can cover several bugs, as in the case of scaly. [OSV record for scaly](https://osv.dev/vulnerability/RUSTSEC-2026-0080)

<table class="report-table">
  <thead><tr><th scope="col">Rust package</th><th scope="col">Finding</th><th scope="col">Public record</th></tr></thead>
  <tbody>
  {% for row in advisories %}
    <tr><th scope="row">{{ row.package | escape }}</th><td>{{ row.finding | escape }}</td><td class="advisory-links"><a href="https://rustsec.org/advisories/{{ row.advisory }}.html">{{ row.advisory }}</a><br><a href="{{ row.issue_url }}">Issue</a> · <a href="https://github.com/rustsec/advisory-db/pull/{{ row.advisory_pr }}">Advisory PR</a></td></tr>
  {% endfor %}
  </tbody>
</table>

## Fixes and responses

For these **{{ responses.size }} reports**, the issue discussion records what happened next. In rustc, rustdoc, and the Rust compiler’s C backend, I also contributed the fixes.

<table class="report-table">
  <thead><tr><th scope="col">Issue</th><th scope="col">What I reported</th><th scope="col">Outcome</th></tr></thead>
  <tbody>
  {% for row in responses %}
    <tr><th scope="row"><a href="{{ row.issue_url }}">{{ row.project | escape }} #{{ row.number }}</a></th><td>{{ row.finding | escape }}</td><td>{% if row.outcome_url and row.outcome_url != empty %}<a href="{{ row.outcome_url }}">{{ row.outcome | escape }}</a>{% else %}{{ row.outcome | escape }}{% endif %}</td></tr>
  {% endfor %}
  </tbody>
</table>

## Open reports

These **{{ open_reports.size }} issues** were open on **6 December 2026**. Each entry describes the concern I raised. The linked discussion tracks its current status.

<table class="report-table">
  <thead><tr><th scope="col">Issue</th><th scope="col">What I reported</th></tr></thead>
  <tbody>
  {% for row in open_reports %}
    <tr><th scope="row"><a href="{{ row.issue_url }}">{{ row.project | escape }} #{{ row.number }}</a></th><td>{{ row.finding | escape }}</td></tr>
  {% endfor %}
  </tbody>
</table>
