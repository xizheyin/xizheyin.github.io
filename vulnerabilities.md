---
layout: page
title: Vulnerabilities & bug reports
permalink: /vulnerabilities/
description: Published RustSec advisories from the Reaper project and a chronological archive of my reports on memory safety, crashes, and resource leaks.
---

# Vulnerabilities & bug reports

I reconstructed this archive from GitHub issues, RustSec advisories, and my research notes in December 2026. Some repositories, attachments, and discussions may have moved or disappeared. The entries cover the reports I could still trace.

[Published advisories](#published-advisories) · [Bug reports without a published advisory](#other-bug-reports)

## Published advisories

{% assign advisories = site.data.research_advisories %}
{% assign personal = advisories | where: 'issue_by', 'xizheyin' %}
RustSec published **{{ advisories.size }} advisories** from our Reaper research. I opened the original issue for **{{ personal.size }}** of them. Each entry links the issue, the published advisory, and the pull request (PR) that added it to RustSec. As of 7 December 2026, the records list no associated CVE numbers.

<table class="report-table">
  <thead><tr><th scope="col">Package &amp; report date</th><th scope="col">Findings</th><th scope="col">Public record</th></tr></thead>
  <tbody>
    {% for row in advisories %}
    <tr>
      <th scope="row">{{ row.package | escape }}<time class="report-date" datetime="{{ row.issue_date }}">{{ row.issue_date | date: "%d %b %Y" }}</time></th>
      <td><strong>{{ row.scope | escape }}</strong><br>{{ row.finding | escape }}</td>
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

{% assign reports = site.data.bug_reports | sort: 'date' %}
I opened these **{{ reports.size }} issues** about memory safety, crashes, or resource leaks. I could find no published advisory for these reports. Some fuzzing reports group several failing tests in one issue. The case counts follow the original reports, and several cases can share a cause.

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
    <p>{{ report.finding | escape }}</p>
    {% if report.cases %}
    <details class="report-cases">
      <summary>{{ report.scope | escape }}</summary>
      <ul>{% for item in report.cases %}<li>{{ item | escape }}</li>{% endfor %}</ul>
    </details>
    {% endif %}
    <div class="report-outcome">{% if report.outcome_url %}<a href="{{ report.outcome_url }}">{{ report.outcome | escape }}</a>{% else %}{{ report.outcome | escape }}{% endif %}</div>
  </li>
  {% endfor %}
</ul>
{% endfor %}
