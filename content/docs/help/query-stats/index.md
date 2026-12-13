---
title: "Query Stats"
description: "Statement-level query statistics from the plan cache, including ad-hoc queries."
lead: "Which statement did the work, including ad-hoc queries that never appear in Object Execution Stats."
date: 2026-10-27T00:00:00+00:00
lastmod: 2026-12-11T00:00:00+00:00
draft: false
images: []
menu:
  docs:
    parent: "help"
    identifier: "query-stats-7c4e1a9b2d8f46e0a1b3c5d7e9f01234"
weight: 999
toc: true
slug: "query-stats"
---

Object Execution Stats tells you which procedure did the work. Query Stats tells you which statement inside it, and it also captures ad-hoc queries.

The collection reads `sys.dm_exec_query_stats` and stores the change since the last read. The plan cache itself is not copied into the repository. Each instance and database has a **Query Stats** tab: charts and a grid of CPU, duration, reads, writes, executions and the rest.

It is on by default for new connections added in the service configuration tool or the GUI. Existing connections keep their setting. Reading the plan cache costs whatever the cache costs, and that cost scales with the size of the cache, so you might turn it off for instances with a very large plan cache. To change what new connections start with, see [New connection defaults](/docs/setup/options/#new-connection-defaults).

## Enabling

In the service configuration tool, on the **Query Stats** tab when you add a connection:

* **Collect query stats** turns the collection on or off. It is checked by default. The default **Top N** is 50.
* **Plans per collection** is how many plans one collection fetches for the shapes it stored. The default is 50. Set it to 0 to store no plans. Plans can still be fetched from the cache from the grid when messaging is enabled.
* **Apply query stats configuration to all existing connections** copies those settings onto connections that are already in the config.

The same values are columns on the existing connections grid: **Query Stats Top N** and **Query Stats Plans**. Updating a connection keeps its Query Stats settings.

The collection is scheduled every five minutes. Nothing is collected until Top N is set above 0. It is skipped on the Azure SQL master database, which has no user workload to account for, and on SQL Server 2005. `DATETIME2` and `query_hash` were added in SQL Server 2008.

From the command line, `DBADashConfig -a Add` takes `--QueryStatsTopN` and `--QueryStatsPlansPerCollection` (from 4.28.0). The collection stays off for a connection added from the command line unless `--QueryStatsTopN` is given. See [CLI Installation](/docs/setup/cli-install/#query-stats).

From the GUI, **Connection Options...** on an instance can change the same settings when the service allows [connection changes](/docs/help/messaging/#source-connections).

## What is stored

Top N is the number of query families kept for each ranking measure. Seven measures are ranked and the results are combined:

* CPU (worker time)
* Duration (elapsed time)
* Logical reads
* Logical writes
* Physical reads
* Executions
* Memory grant per execution

The same heavy queries usually top several of those lists, so the number stored is often close to Top N. It can reach seven times Top N, plus any family kept because one execution was slow. A family is kept in full when a single execution in the interval took at least one second. The plan cache only exposes totals, a lifetime maximum and the last execution, so a slow run among faster ones that set no new maximum is not visible here. [Slow Queries](/docs/help/slow-queries/) records each of those.

Everything below the cut is rolled up, so the totals for an interval still add up to the work the instance did. Raising Top N buys detail. The interval totals stay the same.

Ad-hoc statements are grouped by database and query hash. Literal values and comments are masked, and one variant is kept as a labelled example. Statements inside a module are identified by object and offsets, so a redeploy does not start a new history.

A second result on the grid says how much of the window was covered, how much CPU was rolled up or could not be attributed, and how long the read took. A database whose work was rolled into the instance's {Other databases} row says so in the status bar, and so does a database that had nothing collected.

## The Query Stats tab

The tab charts a measure over time and by statement, object and database, with a CPU coverage pie. The grid can be grouped by query shape, statement or plan.

At database level the By Database pie is hidden, and the coverage chart leaves out work that cannot be attributed to a database.

From the grid you can open [Running Queries](/docs/help/running-queries/) for the same query hash and time window, or jump to Query Store.

Object links, query hashes and plan hashes open one detail window. An object has tabs for Object Execution, Query Stats (its statements), Running Queries, Slow Queries, Query Store and Schema History. A query hash or plan hash opens Query Stats, Running Queries and Query Store. It opens on Query Stats where that collection is on, and on Query Store where it is not.

Plans for the shapes that were stored are fetched afterwards, heaviest first, up to the plans-per-collection limit, and once a day per shape. A plan that was not captured can be fetched from the cache through [messaging](/docs/help/messaging/), or with a generated script when messaging is not available.

## Missing indexes and plan warnings

{{< callout context="tip">}}
Available in DBA Dash starting from 4.28.0.
{{< /callout >}}

The service reads each plan it captures as it's fetched, in one fast pass over the XML, and stores what it finds with the plan:

* Missing index suggestions, with their impact.
* Warnings: implicit conversions that prevent a seek, scalar UDFs, multi-statement table-valued functions, table variables, key lookups, no join predicate, columns with no statistics, optimizer timeouts and forced plans.
* Why the plan is serial, compile CPU, time and memory, estimated cost and the cardinality estimator version.

The stored plan and what was read from it are kept together. As the plan is captured again each day, the stored plan is replaced when it's more than 7 days older than the one captured, so estimates such as a missing index's impact follow the data.

[![Query Stats - missing indexes and plan warnings](query-stats-missing-indexes.png)](query-stats-missing-indexes.png)

The grid has columns for them: **Missing Index %** (which opens the plan on its Missing Indexes tab), **Plan Warnings**, **Serial Plan Reason**, **Compile CPU (ms)**, **Est. Cost** and **Plan Captured**. The **Missing Indexes** filter on the toolbar shows only the queries **With missing index**. CPU % stays a share of all the instance's work.

### Missing Indexes grid

The **Missing Indexes** grid lists every suggestion wanted by a plan in scope - not only those in the top rows - ranked by **Est. Benefit CPU (ms)**: the CPU of each plan that wants it, weighted by its impact. CPU and executions are for the plans that wanted the index only. **Others on Table** counts the other suggestions for the same table.

* **Plan** opens the plan with the most benefit.
* **Queries** lists the queries that want the index.
* **Table** opens the table's definition, with its suggestions appended in comments.
* **Create Index** opens a script for the suggestion clicked, ready to review and run, with the table's other suggestions commented out after it. The script is checked against the table's existing indexes - from its latest [schema snapshot](/docs/help/schema-snapshots/), or the instance - and against each other suggestion, and sized from the latest table size collection. It opens at once and is replaced with the checked script when the table's definition has been read. See [Missing index advice](/docs/help/query-plan-viewer/#missing-indexes).

Unused suggestions are purged after a day.

### Indexes read

The plan reading also records which indexes each plan reads - by seek, scan or lookup - and whether the query forces one with an `INDEX` hint, `FORCESEEK` or `FORCESCAN`. The [index reports](/docs/help/index-analysis/#indexes-read-by-query-plans) use it to show the captured queries that read an index or name it in a hint. With the **MissingIndexes** collection enabled, the suggestions from the DMVs are stored alongside the ones read from plans, and the [Missing Indexes](/docs/help/index-analysis/#missing-indexes) report links to the statements whose plans wanted them.

## Retention

Raw rows are kept for 30 days and hourly rollups for 365. Both can be changed in [Data Retention](/docs/help/data-retention/). The coverage rows the charts divide by follow those tables and have no retention setting of their own.

Reports read whole hours from the hourly rollup and the partial hours at either end from the raw rows. A time filter with a UTC offset that is not a whole number of hours reads the raw rows, because an hourly row then straddles two local hours.

Collection date thresholds are based on the collection's schedule by default, so they follow it if you change the schedule. See [Collection thresholds](/docs/help/schedule/#collection-thresholds).
