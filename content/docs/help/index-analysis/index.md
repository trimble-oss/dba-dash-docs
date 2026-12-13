---
title: "Index Analysis"
description: "Find missing, duplicate and unused indexes on your SQL Server instances with DBA Dash, with one prioritised list of index findings."
lead: "Find missing, duplicate and unused indexes, with one prioritised list of what to look at first."
date: 2026-12-11T00:00:00+00:00
lastmod: 2026-12-18T00:00:00+00:00
draft: false
images: []
menu:
  docs:
    parent: "help"
    identifier: "index-analysis-5d2a8f1c7e3b4a96b1d0c6e9f4a2b7d8"
weight: 999
toc: true
---
{{< callout context="tip">}}
Index analysis is available in DBA Dash starting from 4.28.0.
{{< /callout >}}

## Overview

DBA Dash can collect the missing index suggestions, index definitions and index usage of your instances, and report on them:

* [Index Findings](#index-findings) - a prioritised list of index problems across your instances.
* [Missing Indexes](#missing-indexes) - the indexes the workload wants, ranked by estimated benefit.
* [Duplicate Indexes](#duplicate-indexes) - indexes another index makes redundant.
* [Unused Indexes](#unused-indexes) - indexes that are maintained on every write but never read.
* [Table Indexes](#table-indexes) - a table's indexes with their sizes and usage.

The reports are in an **Indexes** folder under **Reports** in the tree, at root, instance and database level.  They can be moved to another folder like any other report, and [emailed on a schedule](/docs/help/daily-reports/#scheduled-reports).

The reports don't change anything on your instances.  Where there's a script - to create or drop an index - it's for you to review and run.

## Collections

Three collections feed the reports.  They are **disabled by default** - enable them on the schedule tab of the service configuration tool, for all connections or for chosen ones.  See [Schedule](/docs/help/schedule/).

| Collection | Used by | Suggested schedule | Quartz cron |
|---|---|---|---|
| **MissingIndexes** | Missing Indexes, Index Findings | Hourly | `0 0 0/1 * * ?` |
| **IndexDefinitions** | Duplicate Indexes, Unused Indexes, Table Indexes, Index Findings, Table Size | Daily, outside your index maintenance window | e.g. `0 0 6 * * ?` |
| **IndexUsage** | Unused Indexes, Table Indexes, Index Findings | Hourly | `0 0 0/1 * * ?` |

Unused Indexes needs both IndexDefinitions and IndexUsage - without the definitions there's nothing to say which indexes exist.  Many collections already run on the hour, so on a busy service you can move the two hourly collections a few minutes off it, e.g. `0 15 0/1 * * ?`.

### MissingIndexes

Reads `sys.dm_db_missing_index_details`, `_groups` and `_group_stats` in one instance-wide query, with no visit to each database and no locks.  On SQL Server 2019 and later (and Azure), it also reads the top 10 queries for each suggestion from `sys.dm_db_missing_index_group_stats_query`.  System databases are left out.

The DMV figures are cumulative since the instance started, and a table's suggestions are reset when an index is created or dropped on it.  DBA Dash diffs each collection against the previous one and keeps the activity by UTC day, so the history survives a restart.  Hourly keeps what's lost at a reset small, and running it more often gains little as the figures are stored by day.  If more than 48 hours pass between collections, the next one only sets a new starting point, so run it at least daily.

Suggestions are stored in the same place as the missing indexes read from [Query Stats](/docs/help/query-stats/#missing-indexes-and-plan-warnings) plans, so the same index on the same table is one suggestion however it was found.

### IndexDefinitions

Reads each database's indexes - heaps, rowstore and columnstore, and indexed views - with their key and included columns, filter, options and size.  It uses catalog views and `sys.dm_db_partition_stats`, and needs SQL Server 2008 or later.

As it visits every database, it runs with protections:

* It sets a lock timeout, so a database with a schema lock held - by an index rebuild, say - is skipped and reported, rather than holding up the collection.  Schedule it outside your index maintenance.  Shortly after maintenance finishes also picks up the sizes after the rebuilds.
* It only sends a database's definitions when they've changed, or a day has passed.  Otherwise just the sizes are updated.
* The databases visited longest ago go first, so a run that's cut short is carried on by the next.  Databases not visited are logged as a warning.

The limits are service settings in `ServiceConfig.json`.  `0` means no limit.

| Setting | Default | |
|---|---|---|
| `IndexDefinitionsMaxDatabases` | 500 | Most databases visited in a run |
| `IndexDefinitionsMaxIndexesPerDatabase` | 20000 | A database with more indexes is skipped, and reported as skipped |
| `IndexDefinitionsTimeLimitSeconds` | 600 | No database is started after this long |

If an instance regularly hits a limit, either run the collection more than once a day (e.g. `0 0 6,18 * * ?`) or raise the limit.  The **Databases** result of the Duplicate Indexes report shows how the last visit to each database went.

### IndexUsage

Reads `sys.dm_db_index_usage_stats` in one instance-wide query, with no visit to each database and no locks.  Only the rows used since the previous collection are sent, with every row sent at least every 20 hours.

The counters are reset when the instance restarts, when a database is restored or recreated, and on an index rebuild on some versions of SQL Server.  DBA Dash diffs them into totals that survive a reset and reads and writes by UTC day.  Hourly keeps an index that's only read just before a reset from looking unused.  If the counters restart more than 48 hours after the previous collection, the use in between is lost and the database is tracked again from the new start - so run it at least daily.

Usage of memory-optimized tables' indexes isn't recorded by SQL Server, so they are left out of Unused Indexes.

### Choosing databases

The **Index Databases** column on the connections grid in the service configuration tool limits the databases the three collections cover.  It's a comma-separated list: `*` or `%` matches any characters and a leading `-` excludes, e.g. `*,-Staging*`.  `_` is just a character, not a single-character wildcard.  Leave it blank to cover all databases.  From the command line use `--IndexDatabases`.  See [CLI Installation](/docs/setup/cli-install/#index-collections).

### Permissions

The collections read DMVs and catalog views.  **VIEW SERVER STATE**, **VIEW ANY DATABASE**, **CONNECT ANY DATABASE** and **VIEW ANY DEFINITION** - the [recommended permissions](/docs/help/security/#recommended-permissions-for-monitored-instances) - cover them.

## Index Findings

**Index Findings** lists what's worth looking at in the indexes across the instances in scope, most important first, collected continuously with history.  sp_BlitzIndex from the First Responder Kit is still available as a [community tool](/docs/help/community-tools/), which DBA Dash can deploy and run on demand.  A summary of the findings by priority is shown first: click a priority, a finding or its count to list just those findings below.  Click a finding's table to see the table's [indexes and script](#table-indexes) in a panel below that.

[![Index Findings](index-findings.png)](index-findings.png)

It brings together the first results of the Missing, Duplicate and Unused Indexes reports, and adds its own rules on the index definitions:

* **Missing index**, **Duplicate index**, **Covered index**, **Covered unique index**, **Same keys as clustered**, **Unused index** and **Rarely used index**.
* **Disabled index** and **Disabled clustered index** - a disabled clustered index makes the table unusable.
* **Hypothetical index** - left behind by the Database Engine Tuning Advisor.
* **Large heap** and **Heap with nonclustered primary key**.
* **Many indexes** on one table.
* **Wide index** and **Wide clustered key** - a clustered key of more than 32 bytes, or two GUIDs, is copied into every nonclustered index.  It's low priority, as a longer key can be the right one and changing it is a rebuild.
* **Non-unique clustered index**.
* **Low fill factor**.

Each finding has a priority, a detail line, advice and, where there is one, a script to review.  The table links to its [Table Indexes](#table-indexes).  Writes a day and, for a missing index, the estimated benefit are shown with each finding.

* **High** - a big or busy index costing writes and space for nothing, or a table that can't be used.  An index is high priority from **High priority from** (10 GB by default) or 100,000 writes a day.
* **Medium** - worth acting on after a look.  An unused index that's written to, or a duplicate.
* **Low** - worth knowing.

From 4.28.1, a missing index is compared with the indexes its table already has, where IndexDefinitions is collected, and the detail and advice say what applies:

* An index already covers it.  There's no script, and the finding is low priority - or medium if that index is disabled, as rebuilding it would enable it.
* An index seeks on the same columns, and only needs columns included.
* An index is keyed on the start of the suggestion's key, and could be re-created with the wider key.
* An index seeks on some of the same columns and only lacks a column or two.  Including them is a compromise that avoids a new index.
* An index shares the leading columns, so check whether one index could serve both.

**Script** opens a missing index as **Create Index** does on the [Missing Indexes](#missing-indexes) report.

Small indexes are left out: an unused, rarely used, duplicate, covered or wide index, a non-unique clustered index or a heap with a nonclustered primary key under **Ignore indexes under** (100 MB by default) is only listed if it's written at least 1,000 times a day.  Writes a day come from the IndexUsage totals, added up across availability group replicas.  **Unused if tracked for** sets how long usage must have been tracked (7 days by default).

Definition findings for an availability group database are shown once, from the primary.

The [daily report](/docs/help/daily-reports/) can include an **Index findings** section: the counts by priority and the top high and medium findings.  The findings aren't sent to the AI summary.  The [MCP server](/docs/help/mcp-server/) and AI service have an `index-findings-summary` tool.

## Missing Indexes

[![Missing Indexes](missing-indexes.png)](missing-indexes.png)

Suggestions ranked by **Est. Benefit** in the period chosen: the estimated cost of each query that wanted the index, weighted by the impact it gave, added up.  It's in the optimizer's cost units, so it's for ranking suggestions against each other rather than as a time.

* **Uses**, **Seeks** and **Scans**, **Avg Query Cost** and **Avg Impact %** in the period, and the DMV's own figures since the instance started.  Weigh the impact against the uses and cost - a high impact on a cheap, rare query is worth little.
* **Status** - **Suggested** in the latest collection, or **No longer suggested**.  Creating or dropping an index on the table clears its suggestions, so a suggestion no longer suggested has usually been dealt with.  The **Status** picker includes them.
* **Last Wanted** - the last time a query wanted the index.  It outlives a restart.
* **Plan Queries** - statements whose plans, captured by [Query Stats](/docs/help/query-stats/), wanted the index and ran under one of those plans in the period.  Click to list them with their CPU.
* **DMV Queries** - the queries the instance recorded wanting the index, by query hash (SQL Server 2019 and later).  A second result lists them, with an example statement from Query Stats and links to the query hash and plan hash.
* **Others on Table** - other suggestions for the same table.  Several on one table are often met by one index.
* **Table** opens the table's [indexes and script](#table-indexes), with its suggestions after the script, in comments.  **Create Index** opens a script checked against the table's existing indexes and other suggestions, as the [query plan viewer](/docs/help/query-plan-viewer/#missing-indexes) does.

## Duplicate Indexes

[![Duplicate Indexes](duplicate-indexes.png)](duplicate-indexes.png)

Indexes another index makes redundant:

* **Exact duplicate** - the same keys, filter and columns.
* **Covered by a wider index** - the other's key starts with this one's, and it holds every column this one does.  The clustered key counts as held by every nonclustered index.
* **Covered, but unique** - covered, but this one enforces uniqueness the other doesn't.
* **Same keys as clustered** - a nonclustered index keyed the same as the clustered index.
* **Same leading key column** - shown with **Show > Include overlapping**, for indexes with the same filter.  Often one index could serve both.  A filtered index beside an unfiltered one, or two filtered differently, is left out - one index can't serve both without the smaller giving up its filter.

Each row shows the index, the **Other Index** that makes it redundant, both sizes, advice and a **Drop Script**.  **Table** opens the table's [indexes and script](#table-indexes).  There's no drop script for a constraint, an index that enforces uniqueness the other doesn't, or an index a captured query names in a hint.  A memory-optimized table's index is dropped with `ALTER TABLE ... DROP INDEX`.

A second result shows how the IndexDefinitions collection's last visit to each database went: collected, unchanged, skipped for too many indexes, or an error.

## Unused Indexes

[![Unused Indexes](unused-indexes.png)](unused-indexes.png)

Nonclustered rowstore and columnstore indexes not read since their usage has been tracked, listed once tracked for the minimum days chosen (**Tracked for**, 7 days by default).

* **Show > Include rarely used** adds indexes read fewer times than the days tracked, and written more often than read.
* **Unique indexes** are hidden by default.  A unique index enforces uniqueness without being read, so one that isn't read is rarely one to drop.  Include them to see them, without a drop script.
* Constraints aren't listed.
* **Reads** and **Writes** since tracked, **Last Read** and **Last Write**, size, advice and a **Drop Script**.  Script the index before dropping it, so it can be created again - **Table** opens the table's [indexes and script](#table-indexes).
* An index created after the database's first collection is tracked from when it was first seen.

**Availability groups:** usage is added up across the replicas of the database, and each index is shown once, from the primary.  It's tracked from when tracking started on the last replica.  **Replicas Collected** shows how many replicas' usage is collected - reads on the others aren't known, and the report warns about it.

A second result shows how far each database has been tracked, or that its usage or definitions aren't collected.

## Indexes read by query plans

The [Query Stats](/docs/help/query-stats/) collection also records which indexes each captured plan reads - by seek, scan or lookup - and whether the query forces one with an `INDEX` hint, `FORCESEEK` or `FORCESCAN`.  The index reports show:

* **Plan Queries** - captured statements whose plans read the index.  For an unused index, these ran before its usage was tracked, or on a replica whose reads aren't collected.
* **Hinted Queries** - captured statements that name the index in a hint.  An `INDEX` hint fails once the index is gone, so there's no drop script for an index a captured query hints.  **Last Hinted Run** is when one of them last ran.

Query Stats only captures the plans of the heaviest queries, so a blank count doesn't mean no query uses the index.

## Table Indexes

A table's indexes: type, constraint, keys, includes, filter, rows, size and share of the table, compression, partitions, fill factor, whether disabled, and reads and writes where IndexUsage is collected.  It opens from a table link in the index reports, and from the **Indexes** link on **Table Size**.

From 4.28.1, every index report opens a table this way, in a panel below the report with the table's script beside its indexes.  Ctrl+click opens it in a window of its own.

* **Show** picks the indexes, the script or both.
* The script is read as the query plan viewer's [Tables](/docs/help/query-plan-viewer/#tables) tab reads it: from the latest [schema snapshot](/docs/help/schema-snapshots/), or from the instance through [messaging](/docs/help/messaging/) where there is none or it's over a week old.  A snapshot over a day old is shown with a warning.
* **Refresh from Instance** gets the current definition.
* Where IndexDefinitions doesn't have the table, the script opens on its own.

In 4.28.0, the table link on Missing, Duplicate and Unused Indexes opens the script on its own.

**Table Size** takes each database from the TableSize collection where it's enabled, as before, and otherwise from the IndexDefinitions sizes added up by table - current only, without growth.  A **Source** column says which.  **DB Space** has a **Tables** link to Table Size for the database.

## Retention

| Table | Default (days) | |
|---|---|---|
| MissingIndexStatsDaily | 90 | Missing index activity by day |
| IndexUsageDaily | 35 | Index reads and writes by day |
| IndexDefinitionDatabases | 30 | Definitions of a database no longer visited are removed after this |
| IndexUsageDatabases | 30 | Usage of a database no longer collected is removed after this |

Change them in [Data Retention](/docs/help/data-retention/).
