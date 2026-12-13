---
title: "Security"
description: ""
lead: ""
date: 2022-09-25T20:30:12+01:00
lastmod: 2026-12-11T00:00:00+00:00
draft: false
images: []
menu:
  docs:
    parent: "help"
    identifier: "security-a9e852d79358e8e1c846db81d9b1bef6"
weight: 999
toc: true
---
## DBA Dash service folder & Config file

Please ensure that you secure access to the folder where the DBA Dash service runs.  Limit who can access the computer where the service account runs and also secure access to the folder using NTFS permissions.

Why?  If someone has permissions to the service folder it's possible they could elevate their permissions by replacing the service executable.  It also provides a layer of protection for the  **ServiceConfig.json** file.

Note: The [service account](#service-account) should have read/write access to the folder.

### ServiceConfig.json

The application configuration is stored in a **ServiceConfig.json** file.  This file *can* contain sensitive data such as passwords and you also don't want unauthorized users to be able to manipulate this file.

* Enable config file encryption when the file holds passwords or an AWS secret key, and when the file has to be copied to another machine. On Windows, with encryption off, those secrets are protected with a machine key. See [Config File](/docs/help/config-file/#secrets).
* Use a strong password to encrypt the config.
* Avoid storing sensitive information in the config file if possible.

*e.g. Use Windows authentication where possible.  Use IAM roles to provide access to S3 buckets instead of access keys*

* Limit access to the config file.
* Use the principal of least privilege.

## Service Account

Using a domain user account as the service account is recommended as it allows you to use Windows authentication to connect to your monitored instances.  A [managed service account](https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/service-accounts-group-managed) is the best type of domain user account as it avoids the need to configure and rotate passwords.  [This script](https://github.com/trimble-oss/dba-dash/blob/main/DBADashServiceConfig/CreateMSA.ps1) can be used to create a managed service account for DBA Dash.  If you prefer to use a regular domain user account, that will also work.  A local account will also work, but you will need to use SQL authentication to connect to your monitored instances.

To assign permissions to the service account, the [Permissions Helper](/docs/help/permissions-helper) can be used.

#### Local Admin for WMI

If you want to use [WMI](/docs/help/wmi) collections (optional), the service account will need to be a local admin on the monitored instances.  The main benefit of WMI is it allows you to collect drive space for ALL drives on your monitored instance - otherwise only the drives that contain SQL files are collected.  See the [WMI](/docs/help/wmi) doc for more info.  The [Permissions Helper](/docs/help/permissions-helper) has a button that will grant local admin access.  Or you can use PowerShell.

```pwsh
## Option to add new service account to local admins to get WMI calls to work
Invoke-Command -ComputerName SQL1,SQL2 -ScriptBlock {Add-LocalGroupMember -Group "Administrators" -Member "DBADash$" }
```

#### SysAdmin

The service account *doesn't* require sysadmin access, but the sysadmin role allows a small amount of additional information to be collected.  The [Permissions Helper](/docs/help/permissions-helper) doesn't assign *sysadmin* by default, but it's available for selection if required.

{{< details "What does sysadmin provide?" >}}

Sysadmin permissions enable the following data to be collected.

* [This collection](https://github.com/trimble-oss/dba-dash/blob/main/DBADash/SQL/SQLServerExtraProperties.sql) needs sysadmin permissions to read data from the registry like processor name, manufacturer and model.  These might be collected anyway if you have WMI enabled.
* SQL Server instances **older** than 2014 require sysadmin permissions to collect [last good check db time](https://github.com/trimble-oss/dba-dash/blob/main/DBADash/SQL/SQLLastGoodCheckDB.sql).
* The active power plan collection either requires sysadmin permissions or the user needs to be granted EXECUTE permissions on xp_cmdshell and a proxy account configured.  Regardless of sysadmin permissions, the query only collects this data via SQL if xp_cmdshell is already enabled. This data is also collected via WMI if enabled - so sysadmin access isn't required in this instance.
* The [security health check](/docs/help/security-health-check/) reads registry settings that sys.dm_server_registry doesn't have (protocols, ports, hiding the instance, forcing encryption, login auditing, error log retention and SQL Browser) with sysadmin.  From 4.28.0 they are read over WMI instead when the service account isn't sysadmin, so either works.  The checks that compare SQL logins' password hashes (blank, the login name, common passwords) need CONTROL SERVER, which sysadmin has.

````SQL
ALTER SERVER ROLE [sysadmin] ADD MEMBER [{LoginName}]
````

If you are on a modern version of SQL Server and you have granted local admin access to allow WMI collections to run there is little benefit in running with sysadmin over the more minimal permissions.

{{< /details >}}

### Recommended permissions for monitored instances

The [Permissions Helper](/docs/help/permissions-helper) can be used to assign permissions.

**Server Level Permissions:**
* View Server State
* View Any Database
* Connect Any Database
* Alter Event Session (For Slow Query trace if used)
* View Any Definition

**MSDB Database:**
* Add user to the *db_datareader* role.
* Add user to the *SQLAgentReaderRole* role or *SQLAgentOperatorRole* (If you want to allow job execution via the messaging feature)

This script can be used to provision the required permissions:
````SQL
/*
	Use this script to configure permissions for the DBA Dash service account if you don't want to use the sysadmin server role.
	DBA Dash can collect more data when running as sysadmin but most features and functionality will work with a more limited account
	See here for details: https://github.com/trimble-oss/dba-dash/edit/main/Docs/Security.md

	On the destination connection the service will need to be a member of db_owner role on the repository database
	To allow the service to create the repository database you can use:
	GRANT CREATE ANY DATABASE TO {LoginName}
*/
DECLARE @LoginName SYSNAME = 'DBADashService' /* !!!! Replace with your own service login !!!! */
DECLARE @SQL NVARCHAR(MAX)
SET @SQL = N'
GRANT VIEW SERVER STATE TO ' + QUOTENAME(@LoginName) + '
GRANT VIEW ANY DATABASE TO ' + QUOTENAME(@LoginName) + '
GRANT CONNECT ANY DATABASE TO ' + QUOTENAME(@LoginName) + '
GRANT VIEW ANY DEFINITION TO ' + QUOTENAME(@LoginName) + '
GRANT ALTER ANY EVENT SESSION TO ' + QUOTENAME(@LoginName) + ' /* Required if you want to use slow query capture */
USE [msdb]
IF NOT EXISTS(SELECT *
			FROM msdb.sys.database_principals
			WHERE name = ' + QUOTENAME(@LoginName,'''') + ')
BEGIN
	CREATE USER ' + QUOTENAME(@LoginName) + ' FOR LOGIN ' + QUOTENAME(@LoginName) + '
END
ALTER ROLE [db_datareader] ADD MEMBER ' + QUOTENAME(@LoginName) + '
--ALTER ROLE [SQLAgentReaderRole] ADD MEMBER ' + QUOTENAME(@LoginName) + '
ALTER ROLE [SQLAgentOperatorRole] ADD MEMBER ' + QUOTENAME(@LoginName) + '
'
PRINT @SQL
EXEC sp_executesql @SQL
````

Additional permissions might be required for custom collections, custom checks, custom performance counters & community script execution.

#### Azure DB

For Azure DB, add the service account to the **##MS_ServerStateReader##** & **##MS_DatabaseConnector##** [fixed roles](https://learn.microsoft.com/en-us/azure/azure-sql/database/security-server-roles?view=azuresql#fixed-server-level-roles) in the master database.

e.g.
```sql
--CREATE LOGIN DBADashService WITH PASSWORD = '???'

-- Allows querying of DMVs.  e.g. VIEW SERVER STATE & VIEW DATABASE STATE on any database the user can access
ALTER SERVER ROLE ##MS_ServerStateReader##
ADD MEMBER DBADashService

-- Alow the user to connect to each database without an explicit login
ALTER SERVER ROLE ##MS_DatabaseConnector##
ADD MEMBER DBADashService
```

If you want to allow slow query capture, grant the following permissions in the user databases.

```sql
GRANT CREATE ANY DATABASE EVENT SESSION TO DBADashService;
GRANT ALTER ANY DATABASE EVENT SESSION TO DBADashService;
```

To monitor [elastic jobs](/docs/help/elastic-jobs/), the service login needs the **jobs_reader** role in the elastic job agent's job database. Without it the agent isn't detected and nothing is collected. See [Permissions](/docs/help/elastic-jobs/#permissions).

### Repository Database Permissions
The service will also need db_owner permissions to the repository database.  The repository database is created by clicking the "Deploy/Update Database" button in the service configuration tool, otherwise it's created when the service starts.  To allow the service account to create the repository database you can use:

````SQL
DECLARE @LoginName SYSNAME = 'DBADashService' /* !!!! Replace with your own service login !!!! */
DECLARE @SQL NVARCHAR(MAX)
SET @SQL = N'
GRANT CREATE ANY DATABASE TO ' + QUOTENAME(@LoginName)
PRINT @SQL
EXEC sp_executesql @SQL
````

Or to grant the permissions after creating the repository database:

````SQL
DECLARE @LoginName SYSNAME = 'DBADashService' /* !!!! Replace with your own service login !!!! */
DECLARE @RepositoryName SYSNAME = 'DBADashDB' /* !!!! Replace with your own Repository Database Name (default:DBADashDB) !!!! */
DECLARE @SQL NVARCHAR(MAX)
SET @SQL = N'
USE ' + QUOTENAME(@RepositoryName) + '
GO
CREATE USER ' + QUOTENAME(@LoginName) + ' FOR LOGIN ' + QUOTENAME(@LoginName) + '
GO
ALTER ROLE [db_owner] ADD MEMBER ' + QUOTENAME(@LoginName)
PRINT @SQL
EXEC sp_executesql @SQL
````

### Firewall

DBA Dash collects most of it's data via a SQL connection (Typically port 1433).  If you check the "No WMI" box when adding a connection then ALL data will be collected via the SQL connection and no additional firewall configuration would be required.

Starting with version 2.24.2, DBA Dash uses WSMan/WinRM protocol for WMI data collections which uses port 5985.  On servers WinRM should be enabled by default.  If you need to [enable it manually](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/enable-psremoting?view=powershell-7.2), run this on the monitored instance:

```powershell
Enable-PSRemoting -SkipNetworkProfileCheck -Force
```

This does a number of tasks including creating the firewall exception (port 5985).  [See here](/docs/help/wmi) for more information on WMI collections.


## DBA Dash GUI

To use the DBA Dash GUI, users only need access to the DBA Dash repository database.  No access is required to the monitored instances.  To grant the minimum permissions to run the DBA Dash GUI, add the user to the **App** role in the DBA Dash database. This grants the user SELECT and EXECUTE permissions to the database.  An **AppReadOnly** role can also be used to allow access to the GUI without the ability to acknowledge alerts.

The **ManageGlobalViews** role can be used to allow the user to save their customized metrics dashboards for all users. They will also have access to delete shared dashboards.  Users with db_owner will also have the same access.  Otherwise the user can still create their own dashboards.

The **AllowScheduleChanges** role can change collection schedules and pause collections from the GUI, on a service that has **Allow Schedule Changes** or **Allow Connection Changes** turned on. The user also needs the **Messaging** role. db_owner can do the same without either role. See [Changing schedules from the GUI](/docs/help/schedule/#changing-schedules-from-the-gui). The **User Actions** report is visible to this role.

The **ManageConnections** role can add, remove and edit source connections from the GUI, on a service that has **Allow Connection Changes** turned on. The user also needs the **Messaging** role. That option also allows schedule changes, and this role can change schedules and pause collections. db_owner can do the same without either role. See [Source connections](/docs/help/messaging/#source-connections).

These roles are in addition to **App**. A member of **db_owner** can do what they allow without being added to the role.

* **SecurityReports** shows the [security health check](/docs/help/security-health-check/), **Server Role Members (sysadmin)** and **SQL Login Password Age**. They stay hidden without the role.
* **ManageSecurityChecks** changes the security health check's configuration, exclusions and references.
* **RunUserReports** grants EXECUTE on the UserReport schema, which is what makes a [custom report](/docs/how-to/create-custom-reports/#security) visible and runnable.
* **AIUser** shows the [AI Assistant](/docs/help/ai-assistant/) tab and allows an analysis to be submitted: a plan, a deadlock or performance. The role can unmask the AI service API key, which is what a submit uses. Previewing a request, or copying the prompt, does not need it.
* **McpUser** is for the [MCP server](/docs/help/mcp-server/), not the GUI. It can execute the procedures those tools call, including `dbo.QueryStats_Get`, and has SELECT on `dbo` because several performance chart procedures build dynamic SQL. It has no access to the AI service configuration, API keys or stored analyses. `db_owner` already has what the local server needs. The AI service's role is not a member of **McpUser**.

Actions that run on a monitored instance also need the **Messaging** role, and the service has to allow the action. See [Messaging](/docs/help/messaging/#security).

* **AllowPlanForcing** forces or unforces a Query Store plan, and flushes a plan from cache. The plan forcing log is visible to this role.
* **AllowKillSession** kills a session. The kill session log is visible to this role.
* **AllowJobExecution** starts an Agent job the service allows, and starts or stops an [elastic job](/docs/help/elastic-jobs/#start-and-stop-jobs) it allows.
* **CommunityScripts** runs the community tools the service allows.
* **CustomTools** runs [custom tools](/docs/help/custom-tools/).
* **AdhocXE**, **WatchXE** and **ManageXE** run an ad-hoc trace, watch a session, and start or stop one. See [Extended Events](/docs/help/extended-events/#repository-db-security).

The **Reports** role is not used by the GUI. It grants SELECT on dbo and EXECUTE on the Report schema, for the report definitions that run outside the GUI.

## Messaging Security Considerations

Without messaging enabled, the GUI communicates exclusively with the repository database. Enabling messaging establishes a communication channel between the GUI and the service, allowing users to trigger actions against monitored instances, even without direct access. These queries are executed within the context of the service account.

Key points to note:

* Messaging functionality is deactivated by default, posing no additional security risk if left disabled.
* To send messages, users require EXECUTE permissions on the Messaging schema. This permission can be granted via the **Messaging** role, distinct from the App role. Granting access to the GUI does not automatically confer messaging privileges, ensuring controlled access.
* Additional role membership might be required for certain messaging actions.  These are application level restrictions which could potentially be bypassed *if* a user already has access to send messages.  See [Messaging doc](/docs/help/messaging) for more info.
* [Messaging](/docs/help/messaging) is now used for a variety of things, but you can limit what actions are available.
* Security risks can be mitigated by adhering to the principle of least privilege.  See the [security doc](/docs/help/security) for recommendations for the service account.
