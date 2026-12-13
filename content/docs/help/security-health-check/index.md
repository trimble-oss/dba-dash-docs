---
title: "Security Health Check"
description: "Check the security of your SQL Server instances with DBA Dash: configuration, surface area, logins and passwords, permissions, auditing and encryption - and map the checks to the frameworks you work to."
lead: "Check your SQL Server instances' security against good practice, and map the checks to your own frameworks."
date: 2026-12-08T00:00:00+00:00
lastmod: 2026-12-18T00:00:00+00:00
draft: false
images: []
menu:
  docs:
    parent: "help"
    identifier: "security-health-check-8c1f4e2a9d7b4f36b5e0a3c6d9e2f1b4"
weight: 999
toc: true
---
{{< callout context="tip">}}
The security health check is available in DBA Dash starting from 4.28.0.
{{< /callout >}}

## Overview

[![SQL Server Security Health Check](security-health-check.png)](security-health-check.png)

The **Security** tab checks each monitored instance's security against good practice: configuration, surface area, databases, logins and passwords, permissions, network, encryption, auditing and application development.  The checks are evaluated in the repository from a new **SecurityConfig** collection and the security data DBA Dash already collects - see [Collection](#collection).

The report shows:

* **Instances** - each instance's overall status, with counts of the checks that failed, passed, didn't apply or are disabled.
* **Checks** - each check's status across the instances, what it checks and how to fix it.
* **Results** - each check's result for each instance: **Pass**, **Fail**, **N/A** (doesn't apply to the instance), **Unknown** (couldn't be checked - see the details) or **Manual** (has to be checked by hand - see the check's description).
* **Findings** - what failed a check: a login, a database, a setting...  Click a check's **Findings** count to see them.

The instance's security status can also be shown on the **Summary** tab - turn on **Options > Show Security Health Check** there.  It's off by default, as the checks are likely to be noisy until exclusions are configured and servers are compliant; once they are, turning it on means a change is noticed.  The setting is remembered for you on that computer.  The report can be emailed on a schedule (see [Scheduled reports](/docs/help/daily-reports/#scheduled-reports)).

## Permissions

* Members of the **SecurityReports** database role in the repository database can see the security report.
* Members of **ManageSecurityChecks** can change the checks' configuration, exclusions and references.
* Members of **db_owner** can do both.

Other users of the DBA Dash GUI don't see the security data.

## Collection

The checks use data DBA Dash already collects - principals, permissions, configuration and services - and a **SecurityConfig** collection for the rest: instance settings, SQL logins' password policy, keys, certificates, CLR assemblies, startup procedures, audits, linked server logins and endpoints.  It runs daily at midnight with the other security collections (see [Schedule](/docs/help/schedule/)).  The checks are evaluated after each import.

What the service account can see decides which checks can be evaluated.  A check that can't see enough is **Unknown**, and its details say what's needed.

* **Registry settings** - protocols, TCP ports, hiding the instance, forcing encryption, login auditing, error log retention and SQL Browser - come from sys.dm_server_registry where it has them, then from the registry with sysadmin.  When the service account isn't sysadmin they are read over [WMI](/docs/help/wmi/) instead, unless **No WMI** is set for the connection.  They can't be read on a managed instance or RDS.
* **Password checks** - blank passwords, the password matching the login name, common passwords and SHA-1 hashes - need CONTROL SERVER to read the password hash.  Only the result of the comparison is collected, never the hash or which password matched.
* **msdb role checks** - need VIEW ANY DEFINITION and access to msdb to see the role members.

## Service accounts and sysadmin

From 4.28.1, the **sysadmin membership limited** and **securityadmin membership limited** checks report the accounts the Database Engine and SQL Agent run as.  The services get their access from their NT SERVICE logins, so the accounts don't need to be members themselves.  Before you remove one, check that the service's NT SERVICE login is a member of sysadmin.

The NT SERVICE logins for the Database Engine, SQL Agent, SQL Writer and WMI are allowed.  Any other NT SERVICE login is reported.

You might see new findings for these checks after upgrading from 4.28.0.  [Exclude](#exclusions) the ones you've approved.

## Configuring the checks

Click **Configure** on the Security tab to configure the checks for all instances (Root) or for one instance.  An instance inherits the root's configuration, which inherits the check's default.  For each check you can set:

* **Enabled** - whether it's checked.  **Baseline** checks are enabled by default.  **Enhanced** checks are a higher bar and are disabled by default.
* **Severity** - whether a failure is **Critical** or a **Warning**.
* **Threshold** and **Critical Threshold** - for checks that count something.  Findings beyond the critical threshold are critical, whatever the check's severity.
* **Notes** - shown with the check's results.

### Exclusions

Some findings are expected - an approved sysadmin, or a database that needs TRUSTWORTHY.  Click **Exclude** on a finding to exclude it for the instance or for all instances.  A check whose findings are all excluded passes.  Exclusions are patterns matched against the finding's item, so one exclusion can cover several items.

### Common passwords

The **No common passwords** check tries a list of common passwords against SQL logins' password hashes (PWDCOMPARE).  It only records whether a login matched, never the password.  Create a **WeakPasswords.txt** file in the DBA Dash service folder to add your own words - one per line, with `#` for comments.  Add a line `#replace` to use your words instead of the built-in list.

## References and frameworks

You can add your own references to the checks - a control in a standard or policy you're working to.  A reference has a **Framework** (e.g. *Policy*, or the name and version of a benchmark) and a **Reference** (e.g. *SEC-12* or *3.6*).  A check can have any number of references.

* Add references in the check configuration: double-click a check's **References** cell, or use the **References** tab.
* On the Security tab, each framework's references are shown in a column of their own, headed with the framework's name.  References without a framework are shown in the **References** column.
* Choose a framework from the **Framework** drop-down on the Security tab to show only the checks with references in it.  The instances' status and counts are then for those checks only.
* References are sorted in number order: 1.2 before 1.10, AC-2 before AC-10.

### Adding references with a script

To add many references at once - mapping the checks to a framework - run `dbo.SecurityCheckReferences_Add` in the repository database.  It needs the **ManageSecurityChecks** role (or **db_owner**).

```sql
DECLARE @References dbo.SecurityCheckReferenceList

INSERT INTO @References(CheckID, Framework, Reference)
VALUES	(29, N'Policy', N'SEC-12'),
		(34, N'Policy', N'SEC-14')

EXEC dbo.SecurityCheckReferences_Add @References = @References, @ReplaceFrameworks = 1
```

* **CheckID** is the ID column on the Security tab.  A check's ID never changes, and isn't reused.
* With **@ReplaceFrameworks = 1**, the existing references for the frameworks in the list are deleted first, so the script can be run again after the mapping changes.  Other frameworks aren't changed.  With **0**, references are added and those that already exist are skipped.
* Nothing is added if a check isn't found or a reference is blank.

### Example: CIS Microsoft SQL Server 2025 Benchmark™ v1.0.1

The script below maps the checks to the recommendation numbers of the [CIS Microsoft SQL Server 2025 Benchmark™](https://www.cisecurity.org/benchmark/microsoft_sql_server) v1.0.1, as the framework *CIS SQL Server 2025 v1.0.1*.  Get the benchmark from CIS for what each recommendation says - the script only has the recommendation numbers.

* Recommendations of the Level 2 profile are marked *(Level 2)*.  Every other recommendation is in Level 1.
* Some of the checks it maps are disabled by default, and the script lists them when it runs.  Enable them (**Configure**) to check those recommendations:
  * **'Remote Admin Connections' disabled** (2.7).  It's disabled by default because the dedicated admin connection can be the only way to connect when SQL Server has run out of worker threads.
  * **'sa' login renamed** (2.14) and **No login called 'sa'** (2.16) - Enhanced checks.  Disabling the sa login (2.13) is what protects it; renaming it can break scripts and tools that use the name.
  * **Backups are encrypted** (7.3), **Network connections are encrypted** (7.4) and **Databases are encrypted with TDE** (7.5) - Enhanced checks.
* Some recommendations can only be checked by hand, or DBA Dash can only partly see them: 1.2, 3.5-3.7 and 6.1.  Their checks are Manual or say what to check by hand.
* A check passing is not a statement that an instance meets a recommendation - review the benchmark's guidance for your environment.

```sql
/*
	Maps the DBA Dash security health check to the recommendation numbers of the CIS Microsoft SQL Server 2025 Benchmark v1.0.1,
	as references on the checks (framework 'CIS SQL Server 2025 v1.0.1').  Run it in the DBA Dash repository database - it needs
	the ManageSecurityChecks role (or db_owner).  Running it again replaces the framework's references.

	The comments are the names of the DBA Dash checks.  See the benchmark for the recommendations.
	Lists the mapped checks that are disabled for all instances - enable them to check their recommendations.
*/
SET NOCOUNT ON

DECLARE @Framework NVARCHAR(50) = N'CIS SQL Server 2025 v1.0.1'
DECLARE @References dbo.SecurityCheckReferenceList

INSERT INTO @References(CheckID, Framework, Reference)
SELECT M.CheckID, @Framework, M.Reference
FROM (VALUES
	(N'1.1', 1),			/* Supported version */
	(N'1.1', 2),			/* Latest updates installed */
	(N'1.2', 3),			/* Single-function server */
	(N'2.1', 10),			/* 'Ad Hoc Distributed Queries' disabled */
	(N'2.2', 14),			/* 'CLR Enabled' disabled */
	(N'2.3', 16),			/* 'Cross DB Ownership Chaining' disabled */
	(N'2.4', 13),			/* 'Database Mail XPs' disabled */
	(N'2.5', 8),			/* 'Ole Automation Procedures' disabled */
	(N'2.6', 11),			/* 'Remote Access' disabled */
	(N'2.7', 12),			/* 'Remote Admin Connections' disabled - disabled by default */
	(N'2.8', 18),			/* 'Scan For Startup Procs' disabled */
	(N'2.9', 20),			/* TRUSTWORTHY off */
	(N'2.10', 48),			/* Unneeded protocols disabled */
	(N'2.11', 49),			/* Non-default TCP port */
	(N'2.12', 50),			/* Instance hidden */
	(N'2.13', 29),			/* sa login disabled */
	(N'2.14', 30),			/* sa login renamed - Enhanced, disabled by default */
	(N'2.15', 23),			/* AUTO_CLOSE off for contained databases */
	(N'2.16', 31),			/* No login called sa - Enhanced, disabled by default */
	(N'2.17', 15),			/* 'CLR Strict Security' enabled */
	(N'3.1', 28),			/* Windows Authentication mode */
	(N'3.2', 24),			/* guest user can't connect */
	(N'3.3', 25),			/* No orphaned users */
	(N'3.4', 26),			/* No SQL authentication in contained databases */
	(N'3.5', 4),			/* Database Engine service account */
	(N'3.6', 5),			/* SQL Agent service account */
	(N'3.7', 6),			/* Full-Text service account */
	(N'3.8', 43),			/* public server role has default permissions only */
	(N'3.9', 32),			/* No BUILTIN group logins */
	(N'3.10', 33),			/* No local Windows group logins */
	(N'3.11', 45),			/* msdb public role can't use SQL Agent proxies */
	(N'3.12', 40),			/* sysadmin membership limited */
	(N'3.13', 44),			/* No admin role members in msdb */
	(N'3.14', 42),			/* CONTROL SERVER not granted */
	(N'3.15', 47),			/* External REST endpoints limited to trusted accounts */
	(N'4.1', 39),			/* MUST_CHANGE for new SQL logins */
	(N'4.2', 35),			/* CHECK_EXPIRATION for privileged SQL logins */
	(N'4.3', 34),			/* CHECK_POLICY for SQL logins */
	(N'5.1', 64),			/* Error logs retained */
	(N'5.2', 63),			/* Default trace enabled */
	(N'5.3', 62),			/* Login auditing captures failed logins */
	(N'5.4', 60),			/* Server audit captures logins and security changes */
	(N'5.4', 61),			/* Server audits are running */
	(N'6.1', 65),			/* User input is validated */
	(N'6.2', 66),			/* CLR assemblies are SAFE */
	(N'7.1', 58),			/* Symmetric keys use AES 128 or higher */
	(N'7.2', 59),			/* Asymmetric keys are 2048 bits or more */
	(N'7.3 (Level 2)', 57),	/* Backups are encrypted - disabled by default */
	(N'7.4 (Level 2)', 52),	/* Network connections are encrypted - disabled by default */
	(N'7.5 (Level 2)', 55),	/* Databases are encrypted with TDE - disabled by default */
	(N'8.1', 51)			/* SQL Browser only where needed */
) M(Reference, CheckID)

EXEC dbo.SecurityCheckReferences_Add @References = @References, @ReplaceFrameworks = 1

/* Mapped checks that are disabled for all instances (Root) - enable them to check their recommendations */
SELECT C.CheckID,
	C.CheckName,
	C.Tier,
	STUFF((	SELECT N', ' + R.Reference
			FROM @References R
			WHERE R.CheckID = C.CheckID
			ORDER BY R.Reference
			FOR XML PATH(''), TYPE).value('.', 'NVARCHAR(MAX)'), 1, 2, N'') AS Reference
FROM SecurityCheck.Checks C
LEFT JOIN SecurityCheck.Config RC ON RC.InstanceID = -1 AND RC.CheckID = C.CheckID
WHERE EXISTS(SELECT 1 FROM @References R WHERE R.CheckID = C.CheckID)
AND COALESCE(RC.IsEnabled, C.IsEnabledByDefault) = 0
ORDER BY C.CheckID
```

DBA Dash and this mapping are independent and have not been authorized, sponsored or otherwise approved by CIS.  CIS® and CIS Benchmarks™ are trademarks of the Center for Internet Security, Inc.
