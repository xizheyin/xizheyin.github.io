---
layout: page
title: Vulnerabilities & bug reports
permalink: /vulnerabilities/
description: Published RustSec advisories from the Reaper project and a chronological archive of my reports on memory safety, crashes, and resource leaks.
---

# Vulnerabilities & bug reports

{% assign advisories = site.data.research_advisories %}
{% assign personal = advisories | where: 'issue_by', 'xizheyin' %}
{% assign advisory_bugs = 0 %}
{% for advisory in advisories %}
  {% assign advisory_bugs = advisory_bugs | plus: advisory.bug_count %}
{% endfor %}
{% assign reports = site.data.bug_reports | sort: 'date' %}
{% assign reported_bugs = 0 %}
{% assign counted_cases = 0 %}
{% assign unknown_counts = 0 %}
{% for report in reports %}
  {% if report.bug_count %}
    {% assign reported_bugs = reported_bugs | plus: report.bug_count %}
  {% elsif report.case_count %}
    {% assign counted_cases = counted_cases | plus: report.case_count %}
  {% else %}
    {% assign unknown_counts = unknown_counts | plus: 1 %}
  {% endif %}
{% endfor %}
This archive lists **{{ advisory_bugs | plus: reported_bugs }} bugs** across published advisories and individual reports. I reconstructed this archive from GitHub issues, RustSec advisories, and my research notes in December 2026. Some repositories, attachments, and discussions may have moved or disappeared. The entries cover the reports I could still trace.

[Published advisories](#published-advisories) · [Bug reports without a published advisory](#other-bug-reports)

## Published advisories

RustSec published **{{ advisories.size }} advisories covering {{ advisory_bugs }} bugs** from our Reaper research. I opened the original issue for **{{ personal.size }}** of those advisories. Each entry links the issue, the published advisory, and the pull request (PR) that added it to RustSec. As of 7 December 2026, the records list no associated CVE numbers.

<table class="report-table">
  <thead><tr><th scope="col">Package &amp; report date</th><th scope="col">Findings</th><th scope="col">Public record</th></tr></thead>
  <tbody>
    {% for row in advisories %}
    <tr>
      <th scope="row">{{ row.package | escape }}<time class="report-date" datetime="{{ row.issue_date }}">{{ row.issue_date | date: "%d %b %Y" }}</time></th>
      <td><strong>{{ row.bug_count }} {% if row.bug_count == "1" %}bug{% else %}bugs{% endif %}</strong><br>{{ row.finding | escape }}</td>
      <td class="advisory-links">
        <a href="https://rustsec.org/advisories/{{ row.advisory }}.html">{{ row.advisory }}</a><br>
        <a href="{{ row.issue_url }}">{% if row.issue_by == 'xizheyin' %}My issue{% else %}Original issue{% endif %} #{{ row.issue_url | split: '/' | last }}</a> ·
        <a href="https://github.com/rustsec/advisory-db/pull/{{ row.advisory_pr }}">Advisory PR #{{ row.advisory_pr }}</a>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

## Bug reports without a published advisory
{: #other-bug-reports}

Across **{{ reports.size }} issues** I opened, the records describe **{{ reported_bugs }} individually reported bugs**. The fuzzing reports also enumerate **{{ counted_cases }} failure cases**. Several cases can share the same underlying bug. {% if unknown_counts > 0 %}The exact case count is unavailable for {{ unknown_counts }} {% if unknown_counts == 1 %}further issue{% else %}further issues{% endif %}.{% endif %}

{% assign years = reports | group_by_exp: 'report', 'report.date | slice: 0, 4' %}
<p class="archive-years">Browse by year {% for year in years %}<a href="#reports-{{ year.name }}">{{ year.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
{% for year in years %}
<h3 id="reports-{{ year.name }}">{{ year.name }}</h3>
<ul class="report-list">
  {% for report in year.items %}
  <li>
    <div class="report-heading">
      <strong><a href="{{ report.issue_url }}">{{ report.project | escape }} #{{ report.issue_url | split: '/' | last }}</a></strong>
      <time class="report-date" datetime="{{ report.date }}">{{ report.date | date: "%d %b %Y" }}</time>
    </div>
    <p>{% if report.bug_count %}<strong>{{ report.bug_count }} reported {% if report.bug_count == 1 %}bug{% else %}bugs{% endif %}</strong>{% elsif report.case_count %}<strong>{{ report.case_count }} reported cases</strong>{% else %}<strong>Several cases (exact count unknown)</strong>{% endif %} · {{ report.finding | escape }}</p>
    {% if report.cases %}
    <details class="report-cases">
      <summary>Breakdown</summary>
      <ul>{% for item in report.cases %}<li>{{ item | escape }}</li>{% endfor %}</ul>
    </details>
    {% endif %}
    <div class="report-outcome">{% if report.outcome_url %}<a href="{{ report.outcome_url }}">{{ report.outcome | escape }}</a>{% else %}{{ report.outcome | escape }}{% endif %}</div>
  </li>
  {% endfor %}
</ul>
{% endfor %}
