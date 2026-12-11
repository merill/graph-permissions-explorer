# HealthMonitoringAlertConfig.Read.All

> Allows the app to read all scenario health monitoring alert configurations

Source: https://graphpermissions.merill.net/permission/HealthMonitoringAlertConfig.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all scenario health monitoring alert configurations
- Description: Allows the app to read all scenario health monitoring alert configurations, without a signed-in user.
- ID: bb424d73-e898-4c97-9d42-688c32810003
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all scenario health monitoring alert configurations
- Description: Allows the app to read all scenario health monitoring alert configurations
- ID: fb873030-8626-47e6-96ff-8a5bff3b725f
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/healthMonitoring/alertConfigurations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportHealthMonitoringAlertConfiguration |
| GET | `/reports/healthMonitoring/alertConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportHealthMonitoringAlertConfiguration |
| GET | `/subscriptions` | beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgBetaSubscription |
| GET | `/subscriptions/{id}` | beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgBetaSubscription |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [alertConfiguration](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alertconfiguration?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
