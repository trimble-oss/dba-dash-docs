---
title: "Query Plan Viewer"
description: "Use the DBA Dash query plan viewer to explore execution plans, with operator ranking, insights and optional AI analysis."
lead: "A built-in execution plan viewer - ranked operators, badges for the things worth spotting, static insights, plan comparison, and optional AI analysis."
date: 2026-09-29T00:00:00Z
lastmod: 2026-12-18T00:00:00Z
draft: false
images: []
weight: 999
toc: true
---

{{< callout context="tip">}}
The query plan viewer is available in DBA Dash starting from 4.19.0. It's also available without DBA Dash in the standalone [DBA Dash Visualizer](/docs/help/dba-dash-visualizer/).
{{< /callout >}}

[![Query Plan Viewer](query-plan-viewer.png)](query-plan-viewer.png)

## Opening a plan

* Click a query plan link anywhere in DBA Dash - e.g. Running Queries, Slow Queries or the deadlock viewer's **Plans** panel.
* **Tools > Open Query Plan | \*.sqlplan** to open a saved plan.
* Drag and drop `.sqlplan` files onto the viewer window.
* Pass files on the command line.
* From SSMS, using the [SSMS extension](/docs/help/ssms-extension/).
* **Live Plan** on a running request in DBA Dash, or **Open Live Plan in DBA Dash Visualizer** from an SSMS results grid. See [Live plans](#live-plans).

Each plan opens in its own tab, so a fast run and a slow one can be compared side by side. Deadlock graphs open as tabs in the same window. **Ctrl+W** closes a tab.

DBA Dash can optionally register itself as a handler for `.sqlplan` files from the viewer's **Settings** menu, in the same way as for `.xdl` files. This is opt-in and per user. When several files are opened at once from Explorer, they open as tabs in a single window.

The plan can still be opened in another application registered for `.sqlplan` files, such as SSMS, using the **Open With** button.

## Live plans

A live plan follows a request that is still running, from DBA Dash or from an [SSMS results grid](/docs/help/ssms-extension/#live-plans). The plan XML is fetched once. **Refresh** (F5) and **Auto Refresh** on the Live bar poll the operator counters from `sys.dm_exec_query_profiles` and write them into that plan. The showplan is not fetched again, and it is not stored on each refresh. Zoom, pan, selection and the properties grid stay where you left them. Operators that are moving rows are highlighted, with a progress strip against the estimated row count. Auto refresh defaults to every 2 seconds. It pauses on a hidden tab and stops after 30 minutes, after three failures in a row, or when the query completes. The last capture stays on screen.

A stored capture from the running queries collection opens on its own tab and stays still until you refresh. **Refresh** follows the query live when it is still running. See [Running Queries](/docs/help/running-queries/#live-query-plans).

Wait totals are only present in the statistics XML from the first capture. A later refresh leaves them as they were, and a saved plan notes that.

The **AI Analysis** tab keeps the capture it was opened with. A refresh does not restart that conversation.

## Reading the plan

### Operator bars and colors

Bars and heat coloring on each operator can rank operators by:

* Estimated cost
* Rows
* CPU
* Elapsed time
* Logical reads
* Estimate error

Showplan only reports subtree costs, and a row mode operator's time includes the time of everything feeding it. The viewer works out each operator's own cost and time from its children's figures. The operator with the highest estimated cost is often not the one that took the most time - switching between measures makes this easy to spot.

### Arrows

Arrow thickness can be based on rows or data size, using actual or estimated counts. Arrows are colored by how far the estimate was out.

### Badges

Operators are badged for things worth a closer look:

* Warnings
* Row estimates that are an order of magnitude out
* Parallelism
* Batch mode
* Rows read and discarded
* A missing index on the table the operator reads

### Legend

Click **Legend** on the toolbar for an explanation of the badges, colors and other visual cues.

[![Legend](legend.png)](legend.png)

### Plan shape

Choose the layout from **Settings > Plan Shape** (also on the right-click menu):

* **Aligned to First Input (SSMS)** (default) - an operator sits level with its first input, as SSMS draws a plan. The main branch of the plan is on a single row, producing a much shorter plan.
* **Centred on Inputs** - an operator sits level with the middle of its inputs. This makes joins easier to follow, at the cost of a taller plan.

Line width, column spacing, operator descriptions and node IDs can also be adjusted from the **Settings** menu.

## Navigation

| Action | How |
|---|---|
| Zoom | Mouse wheel (zooms around the pointer) |
| Pan | Drag |
| Fit the whole plan in the window | **0** or **Fit to Window** |
| Move between operators | Arrow keys |
| Collapse / expand an operator's inputs | **Space** |
| Find an operator, table, index, predicate or node ID | **Ctrl+F**, then **F3** for the next match |
| Follow Data Path | Right-click an operator, or use the toolbar. Fades everything not on the path back to the root. **Escape** leaves it. |

Collapsed operators are shown as stacked cards with a count of the hidden operators. **Expand All** shows everything again.

## Tables

{{< callout context="tip">}}
Available starting from 4.27.0. The tab only appears when the host can script tables.
{{< /callout >}}

The **Tables** tab lists the tables, views and functions the current statement reads or writes. With more than one statement, a **This Statement / All Statements** switch changes the list. For each one it shows:

* The indexes used, with a tooltip for each giving how it's accessed.
* Seek, scan, lookup and write counts, and its share of the estimated cost.
* For an actual plan, executions, rows read and logical reads.
* A link to its missing index suggestions.

[![Query Plan Viewer - Tables tab](plan-viewer-tables-tab.png)](plan-viewer-tables-tab.png)

Select a table to see its definition below - columns, indexes, constraints, triggers and statistics - with the plan's missing index suggestions for it appended in a commented **Missing Indexes** section. An operator's **Object** row in the properties panel, or **Script Table** on its right-click menu, opens the table scrolled to the index that operator uses. Tables are matched by exact database, schema and name, and table variables, temp tables and system objects are left out.

How the definition is read depends on where the plan came from:

* **DBA Dash** shows the latest schema snapshot straight away, labelled with when it was taken and since when the definition was unchanged. **Get Current from Instance** asks the instance through [messaging](/docs/help/messaging/). With no snapshot of the table, the instance is asked automatically when messaging is enabled. From 4.28.1, a snapshot over a day old is shown with a warning. When it's over a week old the instance is asked instead, if messaging is enabled, and the snapshot is used if there's no answer within 30 seconds.
* **SSMS** hands the plan over with the connection of its query window, so the table is scripted over that connection. See [SSMS Extension](/docs/help/ssms-extension/).

From 4.28.0 an **Est. Rows** column gives the table's row count as the optimizer saw it (the plan's TableCardinality), which is used to size missing index suggestions.

## Missing indexes

{{< callout context="tip">}}
Missing index advice is available starting from 4.28.0.
{{< /callout >}}

SQL Server's missing index suggestions are a starting point. They don't know about the indexes the table already has, and following them blindly leads to overlapping indexes and copies of the table. The viewer checks each suggestion against the table's definition - read in the same way as the [Tables](#tables) tab - and against how the plan reads the table. The same advice, numbered the same way, appears everywhere a suggestion is shown: the **Advice** column on the **Missing Indexes** tab, the properties panel and its insights, **Copy Missing Index T-SQL**, the Tables tab and the [AI Analysis](#ai-analysis) request.

[![Missing index advice on the Tables tab](missing-index-advice.png)](missing-index-advice.png)

**Against the table:**

* An existing index that already covers the suggestion, and why the plan didn't use it - disabled, filtered, or created after the plan was compiled.
* An index to widen with included columns, or one keyed on the same leading columns to re-create wider.
* An index a column or two short of covering, and the compromise of including them.
* Suggestions that can be combined into one index, grown out of an existing index where one leads the combined key.
* A filtered index the query can't use because it doesn't compare the filter's columns - said as the reason, rather than offering to widen it.
* Constraints, unique, filtered and clustered indexes are described rather than changed. Re-create scripts use `DROP_EXISTING` and keep the index's filter, options and storage.
* A suggestion holding most of the table's columns is reported as a second copy of the table, naming the large object and wide columns it would copy.
* Warnings for wide and large object included columns, a key past 1,700 bytes or 16 columns, a key of bit columns only, and a rough size for the new index from the column types and the table's rows.

**Against the plan:**

* The reads the suggestion would replace, with their predicates, and the key or RID lookups it removes.
* What the plan does with each column - which nodes seek, join or filter on it - and an implicit conversion on a key column.
* How much of the table the read keeps. Where the included columns are wide and a seek finds well under the tipping point, a narrower index that keeps the lookup is offered as an option, with its size.
* Where a suggestion lists more than one inequality column and only the first can be sought, a better key order is offered.
* When the table is read more than once with nothing to tell the reads apart, the suggestion is said to be ambiguous.

The script lists findings and warnings (marked `!`) first, with alternatives in block comments. A new index's `CREATE INDEX` ends with a commented-out `--WITH (DATA_COMPRESSION = ?)` for you to decide. Each statement is under a `USE` for its database.

The **Missing Indexes** tab reads the table definitions when it's opened. **View T-SQL** opens at once with the plan's suggestion, noting that the table's indexes are being read, and is replaced with the checked script when they are in. **Copy T-SQL** waits for them.

The [Query Stats](/docs/help/query-stats/#missing-indexes-grid) report's **Missing Indexes** grid gives the same advice.

## Statements

A plan with several statements gets a statement selector above the graph. Statements can be ranked by cost, elapsed time or estimate error, making it easy to find the statement that matters in a large batch or procedure. Use **Save As** to save the selected statement as a `.sqlplan` file of its own.

Right-click a row in the statements grid to compare that statement with the one on screen, or to open it on a tab of its own. **Compare > With Another Statement in This Plan** lists every other statement.

## Tabs

| Tab | Contents |
|---|---|
| **Plan** | The graph, plus the selected operator's properties and insights |
| **Insights** | Plan warnings from SQL Server and DBA Dash's own [insights](#insights), worst first, each linked back to its operator |
| **Operators** | Every operator in the plan listed in a grid, with a link back to its place on the chart |
| **Missing Indexes** | Missing index requests with a `CREATE INDEX` statement, and [advice](#missing-indexes) on each |
| **Expressions** | Computed expressions and where they are worked out |
| **Parameters** | Compiled and runtime values, scriptable as `DECLARE` statements |
| **Waits** | Wait stats from an actual plan, with a link to what each wait type means |
| **Query** | The statement text and the `SET` options |
| **AI Analysis** | Optional AI-driven analysis (DBA Dash only - not available in the Visualizer) |
| **XML** | The raw plan XML. Ctrl+F finds in the XML. The editor's menu can copy the selection or the whole document |

[![Find in plan XML](query-plan-search.png)](query-plan-search.png)

Tabs are hidden when there is nothing to show.

The operator properties include the memory grant for each operator (memory fractions and per-thread input/output/used memory), so it's clear which operators the grant went to. Estimated Available Memory Grant, Max Compile Memory and Estimated Pages Cached are formatted under Optimizer Hardware Dependent Properties the way SSMS shows them. Where SQL Server's memory grant feedback has resized the grant, the adjusted and originally estimated values are both shown, so a resized grant isn't mistaken for the optimizer's estimate.

A statement's Query Hash and Query Plan Hash properties open the detail window when the plan was opened from DBA Dash: Query Stats, Running Queries and Query Store for that hash. The standalone Visualizer has no repository to look them up in, so these stay as plain text there.

Insert, update and merge operators show their set predicate in the properties panel, the tooltip and search. A MERGE labels each predicate with its action. Seek predicates are shown for clustered index update and delete, including operators that hold the predicate directly.

**View Operator XML** on an operator's menu shows that operator's showplan XML. Operators below it are replaced with comments.

[![Operator XML](query-plan-operator-xml.png)](query-plan-operator-xml.png)

## Copy and save

The **Copy** menu can copy the whole plan or the current view as an image, the plan XML, the query text, the operator properties, the missing index T-SQL, or the parameters as `DECLARE` statements.

**Save As** saves the whole plan, the selected statement, or an image of the plan.

## Insights

Similar to the [deadlock viewer's findings](/docs/help/deadlocks/#findings-static-analysis), the plan viewer performs static analysis of the plan. No AI service is required and nothing leaves your environment. Examples include:

* **Scalar UDFs** - including where a T-SQL scalar function prevents a parallel plan.
* **Plan affecting conversions** - implicit conversions that affect cardinality estimates or seek choices.
* **Excessive memory grant** - on actual plans, a grant of 1 GB or more with less than 15% used. On estimated plans, a desired grant of 1 GB or more.
* **Memory grant waits** - with an explanation of `RESOURCE_SEMAPHORE` queuing.
* **Optional parameters** - catch-all predicates such as `WHERE (col = @p OR @p IS NULL)`, `col = ISNULL(@p, col)` or `col = COALESCE(@p, col)` without `OPTION (RECOMPILE)`. One cached plan can't seek on these conditions. The insight lists the fixes and their costs: `OPTION (RECOMPILE)` (showing this plan's compile CPU next to its run CPU), dynamic SQL with `sp_executesql`, or SQL Server 2025's optional parameter plan optimization. Plans already compiled by SQL Server 2025 as optional parameter variants are reported as information.
* **Parameter compiled as NULL** - a parameter whose compiled value was NULL and which is compared (`col >= @p`, `@flag = 1`), where NULL matches nothing, so the plan was costed for no rows. Commonest where a procedure's parameter defaults to NULL and is given a value inside it, after the plan was compiled. Not reported for an `IS NULL` test, the catch-all pattern, or a parameter that ran as NULL.
* **No partition elimination** - a partitioned scan or seek that reads every partition. A common cause is a predicate whose data type doesn't exactly match the partition function, e.g. `DATETIME` against a `DATETIME2` partition function, or `DATETIME2(7)` against `DATETIME2(3)`.
* **Early abort** - e.g. optimization that stopped due to a memory limit.
* **Warnings and missing indexes** - repeated warnings are grouped together.
* **Top waits** - what the query waited on longest.
* **Table variables** - a table variable has no statistics. The card says how many rows the optimizer believed it held (compiled while empty and costed for one row, or compiled with a known count), that a statement which modifies one always runs on a single thread, and that a temp table is the alternative when there are more than a few rows.
* **Table-valued functions** - the work hidden inside a user-defined function, the return table with no statistics, and the fixed row guess (100 rows, or 1 with the legacy cardinality estimator), including whether interleaved execution applied. Built-in functions such as `STRING_SPLIT`, `OPENJSON` and the DMVs are named, with the one whose estimate was furthest out called out.

The **Insights** tab lists these alongside the warnings SQL Server includes in the plan. The **Source** column shows whether each one came from **SQL Server** or **DBA Dash** - the DBA Dash insights won't appear in SSMS.

## Compare plans

Use the **Compare** menu on the toolbar to compare the current statement with:

* Another plan open in the window
* Another statement in the same plan
* A plan opened from a file

The comparison opens in its own tab. Use the **Before** and **After** drop-downs to switch either side to any statement of any open plan, or click **Swap**.

[![Compare every statement of two plans](query-plan-compare.png)](query-plan-compare.png)

Comparing two plans defaults to every statement when a plan has more than one. Times, reads, costs and counts are totalled. Memory grants and parallelism take the largest value. Operator cost shares are weighted by the statement cost. The **Plans** tab is hidden for a combined comparison, and the **Query** tab diffs the full text. Comparing two statements inside one plan is unchanged. A procedure that was one statement and is now several, or the other way around, can be compared as a whole.

### Summary

[![Plan Compare - Summary](plan-compare-summary.png)](plan-compare-summary.png)

The summary starts with the **Key Differences**, followed by statement-level figures grouped by run time, I/O, memory grant, estimates, parallelism, plan shape and compilation. Each change is marked as better or worse, depending on which direction is better for that figure.

* A noise threshold means small timing differences are treated as similar.
* Estimated figures such as cost and requested memory grant are flagged as weaker signals.
* Runtime figures and warnings (spills, grant warnings, waits) aren't judged when comparing against an estimated plan.

The status bar summarizes the comparison - e.g. whether the plan shape and query hash differ, and how many figures are better or worse. Use the copy button to copy the summary as text.

{{< callout context="note" icon="outline/info-circle" >}}
If the query hashes differ, the plans may be for different queries, so compare with care.
{{< /callout >}}

### Plans

[![Plan Compare - Plans](plan-compare.png)](plan-compare.png)

The two plans side by side, or stacked if you click **Stacked**. Selecting an operator in one plan selects the matching operator in the other.

### Other tabs

| Tab | Contents |
|---|---|
| **Operators** | Operators grouped by type. Operators are grouped rather than paired, as pairing is unreliable once the plan shape changes |
| **Objects** | Objects grouped by table, index and access method |
| **Waits** | Wait stats from each plan |
| **Parameters** | Parameter values, including the sniffed compiled values |
| **Insights** | SQL Server warnings and DBA Dash insights for each plan |
| **Query** | A side-by-side diff of the query text |

Tab captions show the number of changes, e.g. **Operators (1 changed)**.

[![Plan Compare - Insights](plan-compare-insights.png)](plan-compare-insights.png)

## AI Analysis

[![AI plan analysis](ai-plan-analysis.png)](ai-plan-analysis.png)

The **Ask** menu beside **AI Analysis** can hand the statement to Claude Code, Cursor or another [MCP](/docs/help/mcp-server/) client.

[![Ask an AI tool](mcp-analysis.png)](mcp-analysis.png)

With the [AI Assistant](/docs/help/ai-assistant/) service configured, the **AI Analysis** tab can send the plan for detailed observations and recommendations.

For providers that accept a model per request (Anthropic, Amazon Bedrock and Ollama), an **Options > Model** menu lists the configured default plus whatever models the service reports as available, so you can pick a different model for an analysis without changing the server-side configuration. The choice is shared with the [deadlock viewer](/docs/help/deadlocks/#ai-analysis) for the rest of the session.

{{< callout context="caution">}}
Nothing is sent until you press **Submit for analysis**, and the exact request is shown first. **Read it before pressing send** - plans can include parameter values and literals. **Submit** and follow-up questions need access to the AI service key (**AIUser**, or db_owner). Anyone who can open the plan can preview the request and copy the prompt.
{{< /callout >}}

The analysis is scoped to the selected statement. Along with the plan XML, the request includes what the viewer already knows: insights, missing indexes, waits, parameters, and the operators ranked by their own cost.

From 4.27.0, when the viewer has a [Tables](#tables) tab, an **Include table definitions** option (on by default) also sends the definitions of the tables the statement reads, as the Tables tab scripts them. The model can then check its index advice against the indexes that exist, rather than only the one the plan used. The definitions are read when the AI Analysis tab is shown, and are shown in the preview before anything is sent. Definitions are cut to a fixed size, the most expensive tables first, and literals in them are masked like the rest of the request. A table that can't be read is listed with the reason. From 4.28.0 each definition is followed by the viewer's [missing index advice](#missing-indexes) for the table.

### Large plans

Plans can be very large. For a plan over 512 KB, the XML is excluded by default and only the summary is sent. You can choose to include it - the size is shown in tokens as well as bytes, as tokens are what a model's context limit is measured in. There is a hard limit of 2 MB.

### Caching and history

Analyses are stored against two identities:

* **Query hash** - the query across all the plans it has had.
* **Query plan hash** - this shape of plan for the query.

An answer about the plan on screen is shown first. Previous analyses are available from the drop-down, including answers about a different plan for the same query. This can be useful when investigating a plan regression, but a conversation about a different plan can't be continued from this plan.

If the plan doesn't include a query hash or query plan hash, the viewer computes its own. A computed identity only matches another computed identity.

### Follow-up questions

You can ask follow-up questions to continue the conversation. The initial analysis is stored in the repository database and shared with other users. Your follow-up questions and answers are private to you - see [AI conversations](/docs/help/ai-assistant/#ai-conversations).
