---
title: "Alerts"
description: "How to create alerts with DBA Dash"
lead: ""
date: 2025-01-16T08:00:00+00:00
lastmod: 2026-12-18T00:00:00+00:00
draft: false
images: []
menu:
  docs:
    parent: "help"
    identifier: "alerts-9f1a791a3756ba890cc225b8befaf84f"
weight: 999
toc: true
---
## Introduction
{{< callout context="tip">}}
Alerts are available in DBA Dash starting from 3.17.0.
{{< /callout >}}

Alerts can be setup in DBA Dash to provide instant notification for issues that require your immediate attention.  Alerts need to be configured before you start receiving alerts. The rules, thresholds and notification schedules can be tailored to your environment.

{{< callout context="caution">}}
Receiving alert notifications for issues that *don't* require your attention is often a bigger problem than not receiving a critical notification.  A noisy alert system quickly creates alert fatigue and users will start to ignore notifications or important notifications might be lost in a flood of alerts.

Alerts don't replace the need for daily DBA checks and the absence of notifications doesn't mean everything is in a good state.  The Summary tab in DBA Dash provides a good compliment to alerts.  In some cases it will allow you to deal with problems before they become critical enough for an alert notification (e.g. disk space issues.).
{{< /callout >}}

## Rules

An alert rule defines a condition that you want to be notified about. To create a rule:

* Click the *Configure* button on the Alerts tab in the GUI.
* Click the **Add Rule* button on the Alert Configuration window.
* Select a rule type.  The following rule types are currently available:
    * AG Health
    * Collection Dates
    * Counter. e.g.
      * Memory Manager\Memory Grants Pending - queries queued waiting for a memory grant
    * CPU
    * Drive Space
    * Azure DB Space. Used or allocated space against the database max size. The default measure is used space. The rule can use the critical % max size status, a percentage threshold, or both. When both are set, both have to be exceeded, the same as drive space.
    * Elastic Pool Space. Used or allocated space against the pool storage limit. The default measure is allocated space. The rule can use the critical pool storage status, a percentage threshold, or both, and both have to be exceeded when both are set. Raised against the master database instance that collects the pool, one alert listing each pool over the threshold. Retired pools are left out.
    * Wait. e.g.
        * RESOURCE_SEMAPHORE - queries queued waiting for a memory grant
        * RESOURCE_SEMAPHORE_QUERY_COMPILE - queries queued waiting to compile
        * THREADPOOL - queries waiting for an available worker thread
        * LCK% - queries blocked
    * Agent Job.
    * Elastic Job. An elastic job's last execution failed. Raised against the agent's job database, listing the databases it failed against. See [Elastic Jobs](/docs/help/elastic-jobs/#alerts).
    * Service Broker. Queues, the transmission queue, conversations and the broker endpoint. Each check has its own level. Thresholds are set on the [Service Broker](/docs/help/service-broker/#thresholds) tab.
    * Offline - connection to the instance has failed.
    * Restart - instance has recently come back online following a restart.

  *Receive a notification when a job fails.  The rule can be filtered by job name or category (with LIKE syntax support)*

  {{< callout context="tip">}}
  The agent job rule can be used for custom notifications by creating a job that will fail based on your condition
  {{< /callout >}}

* Configure the rule
  * Apply To (Instance) - enter the name of the instance you want the alert to apply to OR leave blank to apply to all instances.
  * Apply To (Tags) - Select one or more tags to apply the alert to a group of instances. Tags with different names must all match (AND), and values of the same tag are alternatives (OR). e.g. `(Role:Production OR Role:UAT) AND Region:APAC`. The picker shows the resulting expression and how many active instances match. For OR across different tag names, create more than one rule.

 [![Add Alert Rule](add-alert-rule.png)](add-alert-rule.png)

{{< callout context="tip">}}
Tags are a great way to simplify your alert configuration.
{{< /callout >}}

  * IsActive - Set to false to disable the alert.
  * Notes - Option to add notes to describe the purpose of the alert.
  * Priority - The priority determines the status icon for the alert and it can also be used to filter alerts for notification purposes (Alerts can be generated without sending a notification).  The broad categories are Critical, High (1-10), Medium (1-10), Low (1-10) and Information (1-10).
  * Depending on the rule type selected, different properties are available to configure.

{{< callout context="tip">}}
If you want to have a different priority based on the threshold, click the *Copy* link in the grid to clone the existing rule and change the threshold and priority.  The rules will map to the same alert key and will generate a *single* event, the higher priority rule taking precedence.
The same applies if you have a rule that you want to apply to a different tag - clicking the *Copy* link will save time.  A server with both tags will still generate a *single* event.
{{< /callout >}}

* Click Save

### Notify and resolve delays

From 4.27.0, rules have **Notify After** and **Resolve After** settings, so an issue has to persist before it's notified, and a short-lived one doesn't restart the cycle.

* **Notify After** - the alert is *Pending* until the issue has lasted this long. If the issue clears first, the alert resolves without sending a notification.
* **Resolve After** - once the issue clears, the alert is *Resolving* until it has stayed clear for this long. It defaults to the Notify After value, and can be blank to use Notify After.

[![Alerts - Notify After/Resolve After](notify-after.png)](notify-after.png)

If the issue comes back while the alert is resolving, it's the same episode, so an issue that keeps clearing briefly still notifies rather than restarting the Notify After delay. Pending and resolving alerts are left out of the notification bell and the [daily report](/docs/help/daily-reports/). The settings are hidden for SQL Agent alert rules, which never resolve.

### Cancelled jobs

A cancelled SQL Agent job counts as a failed one by default.  From 4.28.1, set **Ignore Cancelled** on an Agent Job rule to alert only for executions that failed.  Cancelling a job doesn't resolve the alert for an earlier failure.

The job thresholds have the same option, **Ignore Cancelled (don't count cancelled jobs as failed)**, for the job status on the Summary page and in the [daily report](/docs/help/daily-reports/).  It can be set at root, instance or job level.  The two are separate, so set both to leave cancelled jobs out of your alerts and your daily checks.  The failed count in Job Stats always includes them, with a separate cancelled count available.

The Elastic Job alert rule doesn't have the option.

## Notification Channels

A notification channel defines where to send the alert notification. To create a channel:

* Click *Add Channel* on the alert configuration window.  Select from the menu options:
  * Webhook - For Google chat and generic webhooks.  Google chat supports threaded conversations.
  * Slack - Slack can also be configured as a webhook, but this option uses the API and supports threaded conversations.
  * Teams - Post alerts to a Microsoft Teams channel using a Teams Workflow.  See [Microsoft Teams](#microsoft-teams).
  * Email - Select an [email server](#email-servers) and enter the recipients.  From 4.28.1, **To Email** and **Resolution To Email** can have several addresses, separated by semicolons.  Everyone on the list receives the same email.  Include a name with `Name <name@example.com>`.
  * PagerDuty. *Select the service in PagerDuty.  Click Integrations.  Click to add an Events API V2 integration.  This provides the integration key required when setting up the notification channel in DBA Dash*
* Configure the channel.
  * Alert Message Consolidation Threshold - *The number of notifications that will trigger a single consolidated alert notification to reduce noise.  Default 5.*
  * Channel name - How you want to identify the channel
  * Disable From/To - option to disable a notification channel.  e.g. Holidays.
  * Schedules - By default, a notification channel is available 24x7 for alerts of Medium priority and higher.  You can edit the schedule and add additional schedules as required.  For example, you can have a schedule for medium priority alerts that send notifications Mon-Fri, 9am-5pm.  An additional schedule can be added for high priority alerts that will send notifications 24x7.  If you have teams in different timezones you can configure notification channels and schedules to align with when the teams are available.
  Schedules can also be applied to a specific tag.  So the 24x7 high priority schedule could be filtered for tag Role:Production.  Or if you have different teams responsible for different instances a tag could be used to filter instances applicable to the team associated with the notification channel.
  Note: It's OK to have overlapping schedules.  A channel will receive a single notification.  If multiple channels have overlapping schedules, each channel will be notified.

  {{< callout context="note" >}}
You can apply schedule filters to notification channels to control which alerts a channel receives based on:

- Time of day
- Day of week
- Alert priority
- Instance tag (for example: Prod, DEV)

{{< /callout >}}

 [![Add Notification Channel](add-notification-channel.png)](add-notification-channel.png)

Schedules have an associated re-trigger threshold which is the minimum delay required before sending an updated alert notification.  By default you will receive updates every 10 minutes and a maximum of 6 (configurable in Options\Repository Settings) notifications will be sent for each alert.  For Slack and Google chat alerts, updates are sent to the previous conversation thread.

{{< callout context="caution">}}
Sensitive information associated with the notification channel is stored in the repository database.  Data masking is used to limit access to sensitive information and users will receive a "Insufficient permission to access notification channel details" error if they try to edit a channel without appropriate [permissions](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking?view=sql-server-2017#permissions) to unmask the data.  Sensitive data is obfuscated even if you have permissions to unmask, preventing casual viewing of the data.
{{< /callout >}}

### Email Servers

{{< callout context="tip">}}
Email servers are available in DBA Dash starting from 4.26.0.  In earlier versions, each email channel holds its own SMTP settings.
{{< /callout >}}

SMTP settings - host, port, credentials and from address - are stored once as an email server, and selected by email notification channels and [daily reports](#daily-reports).  Manage them from the **Email Servers** toolbar icon on the Alerts page, or select **New server...** from the server dropdown when configuring an email channel.  A server can't be deleted while a channel or report uses it.

When upgrading to 4.26.0, each existing email channel gets a server with its current settings.

### Microsoft Teams

{{< callout context="tip">}}
The Teams notification channel is available in DBA Dash starting from 4.21.0.  For older versions, use a *Webhook* channel with a custom message template (see [#1339](https://github.com/trimble-oss/dba-dash/issues/1339)).
{{< /callout >}}

Alerts are posted to a Teams channel as an Adaptive Card using a Teams *Workflow*.  To get the Workflow URL:

1. In Teams, go to the channel you want to receive alerts.
2. Click **...** (More options) next to the channel name and select **Workflows**.
3. Select the **Send webhook alerts to a channel** template. This is the name Microsoft gives this workflow template in Teams - it's unrelated to the *Message Template* field described [below](#customizing-the-message), which is DBA Dash's own setting.
4. Give the workflow a name, check the team and channel are correct, and click **Add workflow**.
5. Copy the URL that is displayed.

In DBA Dash, click *Add Channel* and select *Teams*.  Paste the URL into *Workflow Url* and give the channel a name.  Once saved, click the *Test* link for the channel to send a test notification.

{{< callout context="note">}}
The older *Incoming Webhook* connector (URLs containing *webhook.office.com*) is being retired by Microsoft.  Create a Workflow instead.
{{< /callout >}}

#### Troubleshooting

With the unmodified **Send webhook alerts to a channel** workflow, Teams accepts the request before the workflow runs, so DBA Dash can report that a notification was sent even if it doesn't appear in Teams.  If this happens, open the **Workflows** app in Teams, select the workflow and check the run history for failed runs.  The details show why the message wasn't posted.

The workflow runs as the user who created it.  If that user leaves the organization or their account is disabled, the workflow will stop working.  Consider creating the workflow with a service account.

#### Customizing the message

DBA Dash's own *Message Template* field (on the notification channel, separate from the Teams workflow template selected in step 3) is optional.  Leave it blank to use the default card.  To customize the message, provide JSON in this format.  The [Adaptive Cards Designer](https://adaptivecards.microsoft.com/designer) can help you design the card.  Select *Microsoft Teams* as the host app to preview how it will look.

```json
{
  "type": "message",
  "attachments": [
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "contentUrl": null,
      "content": {
        "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
        "type": "AdaptiveCard",
        "version": "1.4",
        "body": [
          { "type": "TextBlock", "text": "{Emoji} {Title}", "weight": "Bolder", "size": "Medium", "wrap": true },
          { "type": "TextBlock", "text": "{Instance}", "isSubtle": true, "spacing": "None", "wrap": true },
          { "type": "TextBlock", "text": "{Text}", "wrap": true }
        ]
      }
    }
  ]
}
```

Available placeholders: {Title}, {Text}, {Instance}, {ConnectionID}, {InstanceAndConnectionID}, {AlertKey}, {Action}, {Icon}, {IconUrl}, {Emoji}, {Priority}, {PriorityBucket}, {TriggerDate}, {Now}, {CloudProvider}, {CloudResourceID}, {CloudRegion}, {CloudAccountID}.

#### Threaded replies

With the unmodified **Send webhook alerts to a channel** workflow, each notification for an alert (including when it's resolved) is posted as a new message.  To post updates as replies to the original message, edit the workflow so it returns the ID of the message it posts.  DBA Dash stores the ID and includes it as *replyToMessageId* in the body of later notifications for the alert.

Edit the workflow so it does the following after the *When a Teams webhook request is received* trigger:

1. Add a **Condition** that checks if *replyToMessageId* is empty.  e.g. `empty(triggerBody()?['replyToMessageId'])` is equal to `true`.
2. **True** (new alert):
   * **Post card in a chat or channel** - Post in *Channel* and select the team and channel.  For the *Adaptive Card*, use `triggerBody()?['attachments'][0]['content']`.
   * **Response** - Status code `200`.  Add a header named `MessageId` with the *Message ID* output from the previous step.
3. **False** (update for an existing alert):
   * **Reply with an adaptive card in a channel** - Select the team and channel.  For the *Message ID*, use `triggerBody()?['replyToMessageId']`.  For the *Adaptive Card*, use `triggerBody()?['attachments'][0]['content']`.
   * **Response** - Status code `200`.

The *MessageId* header is preferred, but DBA Dash will also accept the message ID in the response body.  Either as the body on its own, or as JSON: `{"messageId": "..."}`.

### Notification channel groups

Notification channel groups let you target alert rules to specific sets of notification channels (email, Google Chat, Slack, Teams, PagerDuty, etc.). A *default* group is created automatically and additional groups can be created if required.

#### How to create a notification channel group

1. On the Alerts tab, click *Configure*.
2. Click **Add Group**, enter a name, and click OK.
3. Create or edit a notification channel and assign it to the group.  From 4.28.1, a channel can be in several groups.

![Notification Channel](notification-channel.png)

4. When creating or editing an alert rule, select the group to control where notifications are sent.

![Alert Rule](alert-rule.png)

#### Alerting several teams

From 4.28.1, a channel can belong to more than one group, so one alert can reach several teams without duplicating rules or channels:

1. Create a group for the teams to share.
2. Add each team's channel to it.  The channels stay in their own groups too.
3. Assign the rule to the shared group.

It's still a single alert, with one acknowledgement.

* If rules in different groups raise the same alert, a channel that's in more than one of them is only sent the highest priority one.  If that resolves while another is still active, the channel is sent the other.
* Deleting a group moves its rules to the default group, along with any of its channels that aren't in another group.  Its active alerts are closed.
* Channels keep their existing group when you upgrade.


## Desktop notifications

[![Desktop Alert Notification](desktop-notification.png)](desktop-notification.png)

DBA Dash can send desktop notifications (popup window) while you are using the GUI.  To receive desktop notifications, check the *Desktop Notifications* from the options menu.  If desktop notifications are disabled, there is still a visual cue in the application that you have alerts that require your attention in the menu area on the top right.  This shows the number of active alerts and the number that require your attention (alerts that are not resolved or acknowledged).

 [![Configure Desktop Alert Notification](configure-desktop-notifications.png)](configure-desktop-notifications.png)

## Blackout Periods

A blackout defines when alerts are not monitored - e.g. For maintenance.  Alerts are not generated during the blackout.  If an alert is active at the time of a blackout, it's status is changed to indicate that it is now in blackout.

[![Add Blackout](add-blackout.png)](add-blackout.png)

### Disable alerts for the next hour

If you want to disable alerts for the next hour, click *Add Blackout* on the Alert Configuration window.  The start date and end date already default to the next hour - adjust these if required.  The rest of the configuration can be left to the defaults - click OK to create the blackout.  More advanced configuration is available, including scheduled blackouts and blackouts targeting specific alerts and instances.

### Blackout configuration

* Start Date - when the blackout period starts.  Defaults to current date/time
* End Date - when the blackout period ends.  Defaults to the next hour.  For scheduled alerts, set to empty/null or a date in the distant future.
* Alert Key - By default the blackout period will apply to all alerts. To filter for a specific alert, enter the alert key to filter on (LIKE syntax is supported.).  Alternatively, create the blackout using the *Add Blackout* link in the alert rules grid.
* Apply To (Instance) - option to filter the blackout period to a specific instance
* Apply To (Tags) - option to apply the blackout period to one or more tags.  e.g. Role:DEV.  Tags are combined the same way as for alert rules: different tag names must all match and values of the same tag are alternatives.  A blackout created from a rule's *Add Blackout* link copies the rule's tags.
* Notes - option to add notes to describe the purpose of the blackout.
* Time From/To - For scheduled alerts, enter a time when you want the blackout period to start & end.  e.g. 23:00.
* TimeZone - The timezone used for Time From/To.
* Days - check which days of the week you want the blackout to apply.

## Service Config Tool

By default, the service config tool is already configured to process alerts.  If you have multiple services, only one of the services will process alerts at a time.  In some cases you might want to control which service processes alert notifications (maybe outbound connections are disabled preventing notifications).  On the Options tab you have the following alert configuration options:

* Process Alerts - option to disable alert processing.
* Alert polling frequency - How often we check alert rules & process notifications.
* Alert startup delay - when the service starts you might want to introduce an additional delay, allowing collections time to run before generating alerts.

[![Alert Service Config](alert-service-config.png)](alert-service-config.png)

## Daily Reports

Daily reports email a health summary of your instances on a schedule, sent through an [email server](#email-servers).  They're sent by the DBA Dash service with **Process Alerts** enabled.  See [Daily Reports](/docs/help/daily-reports/).

## Handling new alerts

An alert can be acknowledged by clicking the Acknowledge link in the grid or selecting Acknowledge alerts from the *Actions* menu.  Once acknowledged, notifications for the alert will be muted. Notifications are also muted once the maximum number of notifications is reached (Configurable in Options\Repository Settings).

[![Acknowledge & add notes](alert-grid.png)](alert-grid.png)

[![Actions Menu](actions-menu.png)](actions-menu.png)

You can add notes to the alert to explain the root cause by clicking the link in the Notes column.  This can be a simple line of text or a full RCA written in markdown.  You can also add the same notes to multiple alerts by selecting them in the grid and using the option from the *Actions* menu.

Once an alert has been resolved it will be automatically closed after a period of time (Configurable in Options\Repository Settings).  You can also Close alerts manually by clicking the *Close* link or the option from the *Actions* menu.  Once closed, a **new** alert will be generated if the rule is triggered again.  This will reset the notification count and start new threads in Slack and Google chat.  To see Closed alerts, click the *History* button on the *Alerts* tab.

## Other alert options

SQL Server has built-in alert capabilities that can be used alongside DBA Dash.  For example, you can configure alerts for high severity errors, corruption, performance conditions & job failures.



