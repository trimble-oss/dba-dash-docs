---
title: "Daily Reports"
description: "Email a scheduled daily health summary of your SQL Server instances with DBA Dash: checks, alerts, exception-based performance, top queries and lead blockers."
lead: "Email a daily health summary of your instances."
date: 2026-11-20T00:00:00+00:00
lastmod: 2026-12-11T00:00:00+00:00
draft: false
images: []
menu:
  docs:
    parent: "help"
    identifier: "daily-reports-4f2c9a1e7b3d4c58a6e0d1f2b3c4a5e6"
weight: 999
toc: true
---
{{< callout context="tip">}}
Daily reports are available in DBA Dash starting from 4.26.0.
{{< /callout >}}

Daily reports email a health summary of the instances in scope - all instances, or instances matching chosen tags - through an [email server](/docs/help/alerts/#email-servers) to one or more recipient addresses, on a schedule.  Each recipient gets their own copy. Manage them from **Alerts > Daily Reports**: add, edit, delete, preview or **Send now**.

[![DBA Dash Daily Health report](dba-dash-daily-report.png)](dba-dash-daily-report.png)

## Creating a report

* Click **Add Report**.
* Set the scope (instance tags), the email server and recipients, the days of the week, the time and time zone to send at, or a repeat interval from every 15 minutes to 12 hours, until an optional end time.
* Choose a **full report**, or **changes only** - checks and alerts that are new, worse, better or resolved since the report's last send, with a brief summary of everything still open. Nothing is sent when nothing has changed, and the first run only records the starting point.
* Choose what to include: checks and object issues, open alerts, performance, charts, top queries, resolved issues, index findings, an AI summary, or plain text only.
* **Preview** shows what the next send would look like. **Send now** sends immediately. Neither updates the history used to work out what's changed - only a scheduled send does that.

## What's in the report

* **Checks and object issues** - critical and warning checks, marked new or ongoing (with how long), against the last scheduled report. Object issues cover backups, drive space, agent jobs and [elastic jobs](/docs/help/elastic-jobs/). Elastic jobs are listed under their Azure server, as on the Summary page.
* **Open alerts** - Critical to Low, one per instance and alert key. Acknowledged alerts and alerts in a blackout are counted, not listed.
* **Performance** - exception-based, from the hourly rollups over the last 24 hours: CPU, read/write latency, critical/lock/other waits, blocking, deadlocks and slow/failed queries. Each is judged against the [Performance Summary](/docs/help/performance-summary/) thresholds and, optionally, against the median of the same weekday in 1 to 8 previous weeks. A report can be scoped to certain hours of the day (for example, 09:00-17:00) in a chosen time zone, and a breach can be left out when it's within the usual range for that hour, so a regular maintenance spike isn't reported. Listed instances can show small inline charts and the long running requests behind a finding (backups, DBCC, index maintenance).
* **Top queries** - CPU, IO latency and total/critical wait findings list the queries behind them, ranked by the increase in the finding's resource: CPU for CPU and waits, physical reads for read latency, logical writes for write latency.
* **Lead blockers** - blocking and lock wait findings list the sessions at the head of blocking chains, grouped by procedure, query hash or statement and ranked by the number of snapshots they led, with the most sessions and blocked wait in one snapshot and whether the session was sleeping with an open transaction.  Statement text is masked in the email and never sent to the AI.
* **Index findings** - from 4.28.0, opt-in: the counts of [index findings](/docs/help/index-analysis/#index-findings) by priority, and the top high and medium findings.  It needs the index collections, which are disabled by default.  The findings aren't sent to the AI summary.
* **AI summary** - an overview sentence and short bullet points from the DBA Dash AI service, using names and figures only, never query text.

## Scheduled reports

{{< callout context="tip">}}
Scheduled reports are available in DBA Dash starting from 4.28.0.
{{< /callout >}}

Custom reports and many of the system reports can be emailed on a schedule.  Click **Email this report** on the report's toolbar to open the daily report dialog with the report filled in.

[![Email this report](email-report.png)](email-report.png)

A scheduled report is a third type of daily report, so it has the same schedule, recipients, retries, preview and **Send now**, and it's managed from **Alerts > Daily Reports** with the others.

* The report keeps its parameters, and its date range becomes a **Period** up to when it runs - the last 24 hours, say.
* It's scheduled as it looks on screen: column visibility and order, and whether the charts and tables are shown, saved or not.
* The email uses the app's column names, formats, highlighting and data bars.  **Include the charts** adds the report's charts as images.
* **Rows in the email** limits the rows shown in the body.  **Attach all the rows as an Excel workbook** attaches every result.
* **Don't send the email when there are no rows** skips a send with nothing to report.
* Charts of the app's metrics load their own data and can't be emailed.  You're told which before the report is scheduled.
* The service reads no more than 50,000 rows of each result, the most the workbook takes.  The email says when a result had more.
* The **Performance** report emails its charts - CPU, waits, IO, blocking and object execution - so it only has the **Period** to choose.

[![Emailed Performance report](html-report.png)](html-report.png)

System reports that can be emailed include active and closed alerts, agent jobs, [elastic jobs](/docs/help/elastic-jobs/), backups, last good CHECKDB, availability groups, log shipping, drives, DB files, DB space, DB options, table size and history, identity columns, TempDB configuration, [Query Stats](/docs/help/query-stats/) and its charts, the [index reports](/docs/help/index-analysis/), deadlocks, latch and spinlock stats, failed logins, collection health, service stats, SQL patching, new and deleted databases, [TLS Certificates](/docs/help/tls-certificates/), the [security health check](/docs/help/security-health-check/), and the Performance charts.  The report toolbar only shows **Email this report** for a report that can be emailed.

Saving a schedule needs access to the report: EXECUTE on its procedures (for Performance, every procedure its charts run).  A report scheduled for one instance isn't run once the report's visibility rules no longer apply to that instance.

## Summary page Report view

The **Report** toggle on the Summary page shows the loaded summary in the same layout (checks and object problems only - no performance, AI summary, alerts or history).  Section titles, items, server names and other-check names link to the matching tab in the app.

## Scheduling and delivery

* Reports are sent by the DBA Dash service with **Process Alerts** enabled (see [Service Config Tool](/docs/help/alerts/#service-config-tool)). The service checks every 5 minutes and claims reports that are due.
* A failed send is retried up to twice, 15 minutes apart. A report created after today's send time waits for tomorrow, and a service that was down catches up once.
* Every send records the mail server's reply (shown in the grid and in the Send now result), so an accepted message can be told apart from one that was never sent.

## Email servers

Reports are sent through an email server: shared SMTP settings (host, port, credentials and from address) that are also used by email notification channels.  See [Email Servers](/docs/help/alerts/#email-servers).
