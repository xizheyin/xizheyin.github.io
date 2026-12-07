---
layout: page
title: Vulnerabilities & bug reports
title_zh: 漏洞与缺陷报告
permalink: /vulnerabilities/
description: Published RustSec advisories from the Reaper project and a chronological archive of my reports on memory safety, crashes, and resource leaks.
---

{% assign advisories = site.data.research_advisories %}
{% assign personal = advisories | where: 'issue_by', 'xizheyin' %}
{% assign advisory_bugs = 0 %}
{% for advisory in advisories %}
  {% assign advisory_bugs = advisory_bugs | plus: advisory.bug_count %}
{% endfor %}
{% assign reports = site.data.bug_reports | sort: 'date' %}
{% assign reported_bugs = 0 %}
{% assign numbered_reports = reports | where_exp: 'report', 'report.bug_count != nil' %}
{% for report in numbered_reports %}
  {% assign reported_bugs = reported_bugs | plus: report.bug_count %}
{% endfor %}

<h1><span class="lang-zh">漏洞与缺陷报告</span><span class="lang-en">Vulnerabilities &amp; bug reports</span></h1>

<p class="lang-zh">本档案整理了我公开披露并仍可追溯的 <strong>{% if numbered_reports.size < reports.size %}至少 {% endif %}{{ advisory_bugs | plus: reported_bugs }} 个软件缺陷</strong>（涵盖正式安全公告与上游 GitHub Issues），于 2026 年 12 月根据 GitHub Issues、RustSec 数据库与研究记录核对重建。</p>
<p class="lang-en">This archive documents <strong>{% if numbered_reports.size < reports.size %}at least {% endif %}{{ advisory_bugs | plus: reported_bugs }} reported bugs</strong> across published advisories and GitHub issues. I reconstructed this archive from GitHub issues, RustSec advisories, and my research notes in December 2026. Some repositories, attachments, and discussions may have moved or disappeared. The entries cover the reports I could still trace.</p>

<p><a href="#published-advisories"><span class="lang-zh">已发布 RustSec 安全公告</span><span class="lang-en">Published advisories</span></a> · <a href="#other-bug-reports"><span class="lang-zh">其他上游缺陷报告</span><span class="lang-en">Bug reports without a published advisory</span></a></p>

<h2 id="published-advisories"><span class="lang-zh">已发布 RustSec 安全公告</span><span class="lang-en">Published advisories</span></h2>

<p class="lang-zh">RustSec 基于我们的 Reaper 研究发布了 <strong>{{ advisories.size }} 份正式安全公告（覆盖 {{ advisory_bugs }} 个健全性缺陷）</strong>，其中 <strong>{{ personal.size }}</strong> 份由我本人提交原始 Issue。每条记录均附原始 Issue、正式公告及合入 RustSec 的 PR 链接（截至 2026 年 12 月 7 日暂未分配单独 CVE 编号）。</p>
<p class="lang-en">RustSec published <strong>{{ advisories.size }} advisories covering {{ advisory_bugs }} bugs</strong> from our Reaper research. I opened the original issue for <strong>{{ personal.size }}</strong> of those advisories. Each entry links the issue, the published advisory, and the pull request (PR) that added it to RustSec. As of 7 December 2026, the records list no associated CVE numbers.</p>

<table class="report-table">
  <thead>
    <tr>
      <th scope="col"><span class="lang-zh">Crate 与报告日期</span><span class="lang-en">Package &amp; report date</span></th>
      <th scope="col"><span class="lang-zh">缺陷摘要</span><span class="lang-en">Findings</span></th>
      <th scope="col"><span class="lang-zh">公开记录</span><span class="lang-en">Public record</span></th>
    </tr>
  </thead>
  <tbody>
    {% for row in advisories %}
    <tr>
      <th scope="row">{{ row.package | escape }}<time class="report-date" datetime="{{ row.issue_date }}"><span class="lang-zh">{{ row.issue_date }}</span><span class="lang-en">{{ row.issue_date | date: "%d %b %Y" }}</span></time></th>
      <td>
        <strong><span class="lang-zh">{{ row.bug_count }} 个缺陷</span><span class="lang-en">{{ row.bug_count }} {% if row.bug_count == "1" %}bug{% else %}bugs{% endif %}</span></strong><br>
        <span class="lang-zh">{{ row.finding_zh | default: row.finding | escape }}</span><span class="lang-en">{{ row.finding | escape }}</span>
      </td>
      <td class="advisory-links">
        <a href="https://rustsec.org/advisories/{{ row.advisory }}.html">{{ row.advisory }}</a><br>
        <a href="{{ row.issue_url }}"><span class="lang-zh">{% if row.issue_by == 'xizheyin' %}我提交的 Issue{% else %}原始 Issue{% endif %}</span><span class="lang-en">{% if row.issue_by == 'xizheyin' %}My issue{% else %}Original issue{% endif %}</span> #{{ row.issue_url | split: '/' | last }}</a> ·
        <a href="https://github.com/rustsec/advisory-db/pull/{{ row.advisory_pr }}">Advisory PR #{{ row.advisory_pr }}</a>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

<h2 id="other-bug-reports"><span class="lang-zh">其他上游缺陷报告</span><span class="lang-en">Bug reports without a published advisory</span></h2>

<p class="lang-zh">我在以下 <strong>{{ reports.size }} 个上游 Issues</strong> 中累计报告了 <strong>{% if numbered_reports.size < reports.size %}至少 {% endif %}{{ reported_bugs }} 个缺陷</strong>（缺陷计数以原始 Issue 中附带的独立复现用例数为准）。</p>
<p class="lang-en">I reported <strong>{% if numbered_reports.size < reports.size %}at least {% endif %}{{ reported_bugs }} bugs</strong> across these <strong>{{ reports.size }} issues</strong>. Each entry uses the number of bugs listed in the original issue.</p>

{% assign years = reports | group_by_exp: 'report', 'report.date | slice: 0, 4' %}
<p class="archive-years"><span class="lang-zh">按年份浏览：</span><span class="lang-en">Browse by year </span>{% for year in years %}<a href="#reports-{{ year.name }}">{{ year.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
{% for year in years %}
<h3 id="reports-{{ year.name }}">{{ year.name }}</h3>
<ul class="report-list">
  {% for report in year.items %}
  <li>
    <div class="report-heading">
      <strong><a href="{{ report.issue_url }}">{{ report.project | escape }} #{{ report.issue_url | split: '/' | last }}</a></strong>
      <time class="report-date" datetime="{{ report.date }}"><span class="lang-zh">{{ report.date }}</span><span class="lang-en">{{ report.date | date: "%d %b %Y" }}</span></time>
    </div>
    <p><strong><span class="lang-zh">{% if report.bug_count %}报告 {{ report.bug_count }} 个缺陷{% else %}{{ report.bug_count_label_zh | default: report.bug_count_label | escape }}{% endif %}</span><span class="lang-en">{% if report.bug_count %}{{ report.bug_count }} reported {% if report.bug_count == 1 %}bug{% else %}bugs{% endif %}{% else %}{{ report.bug_count_label | escape }}{% endif %}</span></strong> · <span class="lang-zh">{{ report.finding_zh | default: report.finding | escape }}</span><span class="lang-en">{{ report.finding | escape }}</span></p>
    {% if report.cases %}
    <details class="report-cases">
      <summary><span class="lang-zh">展开详情</span><span class="lang-en">Breakdown</span></summary>
      <ul class="lang-zh">{% assign czh = report.cases_zh | default: report.cases %}{% for item in czh %}<li>{{ item | escape }}</li>{% endfor %}</ul>
      <ul class="lang-en">{% for item in report.cases %}<li>{{ item | escape }}</li>{% endfor %}</ul>
    </details>
    {% endif %}
    <div class="report-outcome">{% if report.outcome_url %}<a href="{{ report.outcome_url }}"><span class="lang-zh">{{ report.outcome_zh | default: report.outcome | escape }}</span><span class="lang-en">{{ report.outcome | escape }}</span></a>{% else %}<span class="lang-zh">{{ report.outcome_zh | default: report.outcome | escape }}</span><span class="lang-en">{{ report.outcome | escape }}</span>{% endif %}</div>
  </li>
  {% endfor %}
</ul>
{% endfor %}
