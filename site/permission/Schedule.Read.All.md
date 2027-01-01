# Schedule.Read.All

> Allows the app to read schedule, schedule groups, shifts and associated entities in the Teams or Shifts application on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Schedule.Read.All.html
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read all schedule items
- Description: Allows the app to read all schedules, schedule groups, shifts and associated entities in the Teams or Shifts application without a signed-in user.
- ID: 7b2ebf90-d836-437f-b90d-7b62722c4456
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read user schedule items
- Description: Allows the app to read schedule, schedule groups, shifts and associated entities in the Teams or Shifts application on behalf of the signed-in user.
- ID: fccf6dd8-5706-49fa-811f-69e2e1b585d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (37)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/joinedTeams/getOpenShifts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/joinedTeams/getShifts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/joinedTeams/getTimesOff` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/team/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamSchedule, Get-MgBetaTeamSchedule |
| GET | `/teams/{id}/schedule/dayNotes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleDayNote, Get-MgBetaTeamScheduleDayNote |
| GET | `/teams/{id}/schedule/dayNotes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleDayNote, Get-MgBetaTeamScheduleDayNote |
| GET | `/teams/{id}/schedule/offerShiftRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOfferShiftRequest, Get-MgBetaTeamScheduleOfferShiftRequest |
| GET | `/teams/{id}/schedule/openShiftChangeRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| GET | `/teams/{id}/schedule/openShiftChangeRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| GET | `/teams/{id}/schedule/openShifts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| GET | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| GET | `/teams/{id}/schedule/schedulingGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| GET | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| GET | `/teams/{id}/schedule/shifts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| GET | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Application, Delegated | Application | Group.Read.All (Delegated) | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| GET | `/teams/{id}/schedule/shiftsRoleDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleShiftRoleDefinition |
| GET | `/teams/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleShiftRoleDefinition |
| GET | `/teams/{id}/schedule/swapShiftsChangeRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleSwapShiftChangeRequest, Get-MgBetaTeamScheduleSwapShiftChangeRequest |
| GET | `/teams/{id}/schedule/timeCards` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleTimeCard, Get-MgTeamScheduleTimeCard |
| GET | `/teams/{id}/schedule/timeCards/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleTimeCard, Get-MgTeamScheduleTimeCard |
| GET | `/teams/{id}/schedule/timeOffReasons` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| GET | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| GET | `/teams/{id}/schedule/timeOffRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| GET | `/teams/{id}/schedule/timeOffRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| GET | `/teams/{id}/schedule/timesOff` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| GET | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| GET | `/users/{id}/joinedTeams/getOpenShifts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/joinedTeams/getShifts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/joinedTeams/getTimesOff` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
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
- [dayNote](https://learn.microsoft.com/graph/api/resources/daynote?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShift](https://learn.microsoft.com/graph/api/resources/openshift?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [schedule](https://learn.microsoft.com/graph/api/resources/schedule?view=graph-rest-1.0)
- [schedulingGroup](https://learn.microsoft.com/graph/api/resources/schedulinggroup?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [shiftsRoleDefinition](https://learn.microsoft.com/graph/api/resources/shiftsroledefinition?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeCard](https://learn.microsoft.com/graph/api/resources/timecard?view=graph-rest-1.0)
- [timeOff](https://learn.microsoft.com/graph/api/resources/timeoff?view=graph-rest-1.0)
- [timeOffReason](https://learn.microsoft.com/graph/api/resources/timeoffreason?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
