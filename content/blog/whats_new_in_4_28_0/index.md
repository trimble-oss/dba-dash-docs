---
title: "What's new in 4.28.0"
description: "Highlights from DBA Dash 4.28.0 and 4.28.1: a security health check for your SQL Server instances that can be mapped to your own frameworks, index analysis with missing, duplicate and unused index reports and a prioritised list of index findings, custom and system reports emailed on a schedule, TLS certificate expiry checks, missing index advice in Query Stats and the plan viewer, performance baselines from another server or date, and alerts that can reach several teams."
summary: "Check your instances' security against good practice and map the checks to frameworks such as the CIS benchmark. Find missing, duplicate and unused indexes, with one prioritised list of what to fix. Email any custom or system report on a schedule, get warned before a TLS certificate expires, get missing index advice that knows your existing indexes, and compare performance with another server or an earlier date."
date: 2026-12-11T00:00:00+00:00
lastmod: 2026-12-18T00:00:00+00:00
draft: false
weight: 50
categories: [Releases]
tags: [4.28]
contributors: [David Wiseman]
pinned: false
homepage: false
---
## Security health check

[![SQL Server Security Health Check](security-health-check.png)](security-health-check.png)

How secure are your SQL Server instances, and would you notice if that changed?  A new **Security** tab checks every monitored instance against good practice - surface area, logins and passwords, permissions, encryption, auditing and more - and tells you what failed, why it matters and how to fix it.  A new daily **SecurityConfig** collection gathers the settings it needs, alongside the principals, permissions, configuration and services data DBA Dash already collects.

* **Cut the noise** - exclude the findings you've accepted, like an approved sysadmin, and tune each check's severity at root or instance level.
* **Weak passwords** - find SQL logins with blank, obvious or common passwords, without the passwords ever being stored.
* **Your frameworks** - map the checks to the controls of the policy or benchmark you work to, and filter the report to them.  The docs include a mapping to the [CIS Microsoft SQL Server 2025 Benchmark™](https://www.cisecurity.org/benchmark/microsoft_sql_server).
* **Notice changes** - show the status on the Summary tab once you're compliant, or email the report on a schedule.

The report is only visible to members of the **SecurityReports** role.  See [Security Health Check](/docs/help/security-health-check/).

*DBA Dash and the CIS mapping are independent and have not been authorized, sponsored or otherwise approved by CIS.  CIS® and CIS Benchmarks™ are trademarks of the Center for Internet Security, Inc.*

## Index analysis

[![Index Findings](index-findings.png)](index-findings.png)

Indexes drift: queries change, indexes get added and rarely dropped, and every one of them costs writes and space.  DBA Dash can now show you the indexes your workload is missing, the duplicates you're paying for twice, and the indexes that are never read.

* **Index Findings** puts it all in one list, in priority order - sized by how big and how busy each index is - with advice and a script to review.  It's collected continuously across every instance, with history.  sp_BlitzIndex from the First Responder Kit is still available as a [community tool](/docs/help/community-tools/), which DBA Dash can deploy and run on demand.  From 4.28.1, a missing index finding says when an index the table already has covers it, or could be changed to.
* **Missing Indexes** ranks the suggestions by their benefit over time, links them to the queries that wanted them, and checks each one against the indexes the table already has.
[![Missing Indexes](missing-indexes.png)](missing-indexes.png)
* **Duplicate Indexes** finds exact duplicates and indexes another one already covers.
[![Duplicate Indexes](duplicate-indexes.png)](duplicate-indexes.png)
* **Unused Indexes** finds the indexes you maintain on every write but never read.
[![Unused Indexes](unused-indexes.png)](unused-indexes.png)

Usage is kept across restarts and added up across availability group replicas, so an index used only at month end, or only on a readable secondary, isn't mistaken for an unused one.  Indexes a captured query names in a hint get no drop script.  The index findings can go in the daily report, and the MCP server has a tool for them.

The three collections behind the reports are **disabled by default**.  See [Index Analysis](/docs/help/index-analysis/) for setup and suggested schedules.

## Missing index advice that knows your indexes

[![Plan Viewer - missing index advice](missing-index-advice.png)](missing-index-advice.png)

SQL Server's missing index suggestions don't know what indexes you already have, and following them blindly leads to overlapping indexes and copies of the table.  The query plan viewer now checks each suggestion against the table's definition and how the plan reads it.  It tells you when an existing index already covers it, when widening one would do, when suggestions can be combined, and when a narrower index is the better trade - and the script it gives you says so.  See [Missing indexes](/docs/help/query-plan-viewer/#missing-indexes).

[![Query Stats - missing indexes and query plan warnings](query-stats-missing-indexes.png)](query-stats-missing-indexes.png)

**Query Stats** now reads the plans it captures for missing indexes and warnings - implicit conversions, scalar UDFs, key lookups and more.  Filter to the queries that want an index, or rank every suggestion by the CPU it could save, with the same advice.  See [Query Stats](/docs/help/query-stats/#missing-indexes-and-plan-warnings).

## Email reports on a schedule

[![Configure Email report](email-report.png)](email-report.png)

Share what you see in DBA Dash with people who don't use it.  **Email this report** on the toolbar schedules a custom report, or most system reports, for email delivery - as it looks on screen, with the app's formatting and charts, and all the rows attached as an Excel workbook.  Schedules are managed alongside your [daily reports](/docs/help/daily-reports/#scheduled-reports).

[![HTML report - Email report format](html-report.png)](html-report.png)

## TLS certificate expiry

[![TLS Certificate expiry check](tls-certificates.png)](tls-certificates.png)

An expired certificate stops clients that validate it from connecting.  DBA Dash now warns on the Summary tab and in the daily report before the certificate an instance uses to encrypt connections expires - 30 days for a warning, 7 for critical.  It reads the certificate actually in use, remotely and without a login, so a renewed certificate that's waiting for a restart is still flagged.  See [TLS Certificates](/docs/help/tls-certificates/).

## Performance baseline from another server or date

[![Baseline options - compare with another server](baseline-options.png)](baseline-options.png)

After a migration the new server has no history to compare with.  **Another Server or Date...** on the **Baseline** menu of the Performance tab, Metrics and Object Execution compares with:

* **Another server** - the one this server replaced, even if it's been deleted.
* **The weeks before a date** - before a migration, upgrade or release.
* **A specific day** - a day with typical performance.

## Alerts for several teams, and cancelled jobs (4.28.1)

* **One alert, several teams** - a notification channel can now belong to more than one group.  Add each team's channel to a shared group and assign the rule to it, rather than duplicating rules or channels.  It's still a single alert, with one acknowledgement.  See [Notification channel groups](/docs/help/alerts/#notification-channel-groups).
* **Several recipients on an email channel** - separate the addresses with semicolons (#2370).
* **Ignore cancelled jobs** - a cancelled job counts as a failure by default.  A new **Ignore Cancelled** option on the Agent Job alert rule, and on the job thresholds behind the Summary page and daily report, leaves them out.  See [Cancelled jobs](/docs/help/alerts/#cancelled-jobs).
* **Fixed: missing alerts for long running jobs** - a job that ran for over an hour before it failed didn't raise an Agent Job alert.

## Also in this release

* **Memory health on SQL Server 2025** - memory health severity, allocation potential and reclaimable cache memory are collected by default, with an insight on the Performance tab when memory health is medium or high.  See [Memory health](/docs/help/os-performance-counters/#memory-health-sql-server-2025).
* **Memory clerks on Azure SQL Database** - the Memory tab now shows on Azure database nodes.
* **QueryStats options in the CLI** - `DBADashConfig -a Add` takes `--QueryStatsTopN` and `--QueryStatsPlansPerCollection` (#2354).  See [CLI Installation](/docs/setup/cli-install/#query-stats).
* **Mixed service versions** - a service older than the repository no longer has its imports refused after an upgrade adds columns.
* **Custom reports** keep every setting when they're saved: a stacked area chart no longer comes back as stacked columns, or a hidden column as visible.
* **Long report tooltips** wrap onto multiple lines, and **links in HTML reports** opened with Ctrl+click or a middle click work like a click.
* Fixed: clicking a counter on the Memory tab showed "No valid counters or aggregates selected" (#2359).
* Fixed: a report's drill-down panel stayed open after selecting another report.
* **Index reports open a table the same way** - its indexes, with their sizes and usage, and its script beside them (4.28.1).
* **Old schema snapshots** - a table's script warns when its snapshot is over a day old.  Over a week old, it's scripted from the instance instead where messaging is enabled (4.28.1).
* **Security health check** - the msdb admin role check no longer reports SQLAgentOperatorRole, which meant it could never pass.  A new check covers the SSIS and data collector admin roles, and the sysadmin check now reports service accounts that don't need to be members (4.28.1).
* Fixed: the duration of agent job executions of 100 hours or more (4.28.1).  History that's already been collected isn't changed.
* NuGet packages were updated, including fixes for known vulnerabilities in Microsoft.Bcl.Cryptography and System.Net.Http.WinHttpHandler.

## Bug fixes & minor changes

See the release notes on GitHub for the full list:

- [4.28.1](https://github.com/trimble-oss/dba-dash/releases/tag/4.28.1)
- [4.28.0](https://github.com/trimble-oss/dba-dash/releases/tag/4.28.0)
