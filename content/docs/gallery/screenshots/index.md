---
title: "Screenshots 📷"
description: "DBA Dash screenshots"
date: 2025-04-09T00:00:00+01:00
lastmod: 2026-11-20T00:00:00+00:00
draft: false
weight: 10000
toc: true
---
### Daily Checks

[![Summary Tab for daily DBA checks](summary.png)](summary.png)
*Check the health of all your SQL instances on a single dashboard. Backups, DBCC checks, Corruption, Agent Jobs, Log Shipping, AGs, database space, drive space, query store, database state, identity columns & custom checks.*

*⚠️This is a lab environment.  Try to keep your production dashboard green.  Fix issues and customize thresholds to meet the needs of your environment*

### Daily Report

[![Daily health report email](daily-report.png)](daily-report.png)
*A scheduled email with a health summary of your instances: checks and object issues, open alerts, and exception-based performance with the top queries and lead blockers behind each finding.  Send a full report or only what's changed.*

### Performance Summary

[![Performance Summary](performance-summary.png)](performance-summary.png)
*Performance summary showing important metrics for all of your SQL instances on a single page.  Customizable - add the metrics that are important to you.*

### Performance

[![Performance](performance.png)](performance.png)
*Drill down and see detailed performance metrics over time for a single instance.  CPU chart, waits, IO, blocking & object execution stats.*

### Object Execution Stats

[![Object Execution Stats](object-execution-stats.png)](object-execution-stats.png)
*Track the performance of your stored procedures over time. See which stored procedures are using the most CPU or IO, which are executed most frequently and which have the slowest execution times*

### Object Execution Baseline

[![Object Execution Baseline](object-execution-baseline.png)](object-execution-baseline.png)
*See how your stored procedure performance compares to a baseline - yesterday, last week or the median of the last 4 weeks - drawn on the same chart. Identify regressions that might require attention and easily quantify the impact of performance optimizations.*

### Query Stats

[![Query Stats charts](query-stats-charts.png)](query-stats-charts.png)
*Statement-level CPU from the plan cache, including ad-hoc queries. Charts over time and by statement and database, with how much of the instance's CPU the collection kept. See [Query Stats](/docs/help/query-stats/).*

[![Query Stats](query-stats-data.png)](query-stats-data.png)
*The statements behind the charts: CPU, duration, reads and executions, with the batch text and the plan.*

### Running Queries

[![Running Queries](running-queries.png)](running-queries.png)
*See what queries are running right now (or any point in time). See blocking chains and easily identify root blockers.  View execution plans, query text (even capturing parameter values by linking DMV data with rpc/batch completed extended events).  See wait resources, identify tempdb contention and more.*

### Running Queries Summary

[![Running Queries Summary](running-queries-summary.png)](running-queries-summary.png)
*See a summary of captured running queries.  Easily go back in time to see what was running at 5:24PM on Sunday*

### Memory

[![Memory](memory.png)](memory.png)
*See an internal view of where memory is being used on your SQL instance. Track memory usage associated with memory clerks over time. See memory related performance counters.*

### Slow Queries

[![Slow Queries](slow-queries.png)](slow-queries.png)
*Slow queries captured using extended events (rpc/batch_completed events).  Slice and dice by App, Database, Client, Object Name, Result & more.  See the query text & parameters. Links to Running Queries data so you can see exactly what the query was doing at various points in it's execution.  Use this data to answer with confidence exactly why the query was slow.  Was it blocked? Did it have a bad execution plan?  Which statement was responsible?*

### Waits

[![Waits](waits.png)](waits.png)
*See which waits are most relevant for your SQL instance and track them over time. Is the SQL instance IO bound?  Do we have blocking issues?  Are we running out of worker threads?  Are queries blocked waiting for memory grants?  Waits are one of the most important tools to help diagnose performance issues*

### Latches and spinlocks

[![Latches and Spinlocks](latches-spinlocks.png)](latches-spinlocks.png)
*Latch wait time and spinlock spins when you are investigating contention. Off by default, and not something most instances need left on.*

### Metrics

[![Metrics](metrics.png)](metrics.png)
*DBA Dash captures a variety of useful os performance counters. Custom metrics (SQL query or os performance counter) can also be added.  Create custom dashboards.*

### Query Store

[![Query Store](query-store.png)](query-store.png)
*Use query store to find your most expensive queries by CPU, Duration, Execution Count, Memory Grant or IO.  View query plans. Force/Unforce plans with logging.*

### Query Plan Viewer

[![Query Plan Viewer](query-plan-viewer.png)](query-plan-viewer.png)
*Built-in execution plan viewer. Rank operators by cost, CPU, elapsed time, reads or estimate error. Badges highlight warnings, bad estimates, parallelism and missing indexes. Static insights for scalar UDFs, implicit conversions, excessive memory grants & more. Also available standalone in DBA Dash Visualizer and from SSMS with the DBA Dash extension.*

[![Plan Compare](plan-compare-summary.png)](plan-compare-summary.png)
*Compare two plans side by side. Key differences, run time, I/O, memory grant and estimates marked better or worse, plus operators, objects, waits, parameters, insights and a diff of the query text.*

[![AI query plan analysis](ai-plan-analysis.png)](ai-plan-analysis.png)
*Optional AI analysis of execution plans, with follow-up questions. Nothing is sent until you review the request and submit.*

[![Ask Claude Code from a plan](mcp-analysis.png)](mcp-analysis.png)
*Hand the open plan to Claude Code, Cursor, VS Code or another MCP client. See [MCP server](/docs/help/mcp-server/).*

[![Claude Code analysing a plan](claude-code-analysis.png)](claude-code-analysis.png)
*Claude Code reads the plan through DBA Dash's MCP server and answers in its own window.*

[![Cursor asking about an instance](cursor-mcp.png)](cursor-mcp.png)
*Ask from Cursor itself. It reads the repository through the MCP server registered in Connect AI Tools.*

### Deadlocks

[![Deadlock Charts](deadlock-charts.png)](deadlock-charts.png)
*Track deadlocks over time. See where to focus your efforts by signature, application, database, login, host or procedure.*

[![Deadlocks](deadlock-grid.png)](deadlock-grid.png)
*Deadlocks grouped by signature, so a deadlock that happens two hundred times reads as one problem. Drill down to individual events and the processes involved.*

[![Deadlock Viewer](deadlock-viewer.png)](deadlock-viewer.png)
*Interactive deadlock viewer with ring and column layouts, rich tooltips and static analysis findings.*

[![AI deadlock analysis](ai-deadlock-analysis.png)](ai-deadlock-analysis.png)
*Optional AI analysis of deadlocks, cached per signature, with follow-up questions.*

### Configuration

[![Configuration](configuration.png)](configuration.png)
*Track sys.configurations settings across your SQL instance. Highlight best practices. Capture when settings have changed.  Track various other configurations such as trace flags, hardware, drivers, tempdb config & many more*

### SQL Patching

[![SQL Patching](sql-patching.png)](sql-patching.png)
*Compare your SQL instance patch levels with the latest available cumulative updates (Powered by dbatools build reference)*

### HA/DR monitoring

[![Availability Groups](availability-groups.png)](availability-groups.png)
*Availability group replicas, role changes and the AlwaysOn health events behind a failover.*

### SQL Agent Jobs

[![Track SQL Agent Job Performance](sql-agent-job-stats.png)](sql-agent-job-stats.png)
*Track the performance of your SQL agent jobs over time, stored efficiently with long retention.*

[![SQL Agent Job Timeline](sql-agent-job-timeline.png)](sql-agent-job-timeline.png)
*SQL Agent job timeline, including every instance under the Agent Jobs node.*

[![Job timeline plan mode](timeline-plan.png)](timeline-plan.png)
*Plan mode, on one instance, shows where jobs overlap and tries start times that keep them apart. Busy hours can be shaded, and suggestions can keep jobs out of them.*

[![SQL Agent Job DDL](job-ddl.png)](job-ddl.png)
*Track DDL changes to your SQL agent jobs.  Compare jobs across SQL instances.*

### Service Broker

[![Service Broker](service-broker.png)](service-broker.png)
*Queues, the transmission queue, conversations and the broker endpoint. See [Service Broker](/docs/help/service-broker/).*

### Storage

[![Drives](drives.png)](drives.png)
*Track drive space across all your SQL instances & view space used over time for any drive*

[![Database Space](db-space.png)](db-space.png)
*Track the size of your databases across instances, databases or at file level*

[![Drive Performance](drive-performance.png)](drive-performance.png)
*Monitor drive latency, throughput and IOPS*

### Community Tools

[![Community Tools - sp_Blitz](community-tools.png)](community-tools.png)
*Run community tools - sp_Blitz, sp_BlitzBackups, sp_BlitzCache...and many more*

[![Deploy community tools](community-tools-deploy.png)](community-tools-deploy.png)
*Deploy and update the tools from the service config tool. See [Community Tools](/docs/help/community-tools/#deploying-from-dba-dash).*

### Schema Snapshots

[![Schema Snapshots](schema-snapshots.png)](schema-snapshots.png)
*Database schema changes - what was changed when. See a history of schema changes for a stored procedure.*

### Custom Reports

[![Custom Reports](custom-reports.png)](custom-reports.png)
*Your own custom reports which you can combine with custom collections*
