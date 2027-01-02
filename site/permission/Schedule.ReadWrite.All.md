# Schedule.ReadWrite.All

> Allows the app to manage schedule, schedule groups, shifts and associated entities in the Teams or Shifts application on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Schedule.ReadWrite.All.html
Data checked: 2027-01-02

## Permission types

### Application

- Display name: Read and write all schedule items
- Description: Allows the app to manage all schedules, schedule groups, shifts and associated entities in the Teams or Shifts application without a signed-in user.
- ID: b7760610-0545-4e8a-9ec3-cce9e63db01c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write user schedule items
- Description: Allows the app to manage schedule, schedule groups, shifts and associated entities in the Teams or Shifts application on behalf of the signed-in user.
- ID: 63f27281-c9d9-4f29-94dd-6942f7f1feb0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (106)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/joinedTeams/getOpenShifts` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |
| GET | `/me/joinedTeams/getShifts` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |
| GET | `/me/joinedTeams/getTimesOff` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/team/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |
| PATCH | `/team/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamSchedule, Get-MgBetaTeamSchedule |
| PUT | `/teams/{id}/schedule` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgTeamSchedule, Set-MgBetaTeamSchedule |
| GET | `/teams/{id}/schedule/dayNotes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleDayNote, Get-MgBetaTeamScheduleDayNote |
| POST | `/teams/{id}/schedule/dayNotes` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleDayNote, New-MgBetaTeamScheduleDayNote |
| GET | `/teams/{id}/schedule/dayNotes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleDayNote, Get-MgBetaTeamScheduleDayNote |
| PUT | `/teams/{id}/schedule/dayNotes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/schedule/dayNotes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamScheduleDayNote, Remove-MgBetaTeamScheduleDayNote |
| POST | `/teams/{id}/schedule/daynotes/bulkDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/daynotes/bulkUpsert` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule/offerShiftRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOfferShiftRequest, Get-MgBetaTeamScheduleOfferShiftRequest |
| POST | `/teams/{id}/schedule/offerShiftRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleOfferShiftRequest, New-MgBetaTeamScheduleOfferShiftRequest |
| GET | `/teams/{id}/schedule/offerShiftRequests/{id}` | v1.0, beta | Application, Delegated |  | Schedule.Read.All (Application) | Get-MgTeamScheduleOfferShiftRequest, Get-MgBetaTeamScheduleOfferShiftRequest |
| POST | `/teams/{id}/schedule/offerShiftRequests/{id}/approve` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/offerShiftRequests/{id}/approveForUser` | beta | Application | Application |  |  |
| POST | `/teams/{id}/schedule/offerShiftRequests/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/offerShiftRequests/{id}/declineForUser` | beta | Application | Application |  |  |
| GET | `/teams/{id}/schedule/openShiftChangeRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| POST | `/teams/{id}/schedule/openShiftChangeRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleOpenShiftChangeRequest, New-MgBetaTeamScheduleOpenShiftChangeRequest |
| GET | `/teams/{id}/schedule/openShiftChangeRequests/{id}` | v1.0, beta | Application, Delegated |  | Schedule.Read.All (Application) | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| POST | `/teams/{id}/schedule/openShiftChangeRequests/{id}/approve` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/openshiftchangerequests/{id}/approveForUser` | v1.0, beta | Application | Application |  |  |
| POST | `/teams/{id}/schedule/openShiftChangeRequests/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/openshiftchangerequests/{id}/declineForUser` | v1.0, beta | Application | Application |  |  |
| GET | `/teams/{id}/schedule/openShifts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| POST | `/teams/{id}/schedule/openShifts` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleOpenShift, New-MgBetaTeamScheduleOpenShift |
| GET | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| PUT | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamScheduleOpenShift, Remove-MgBetaTeamScheduleOpenShift |
| POST | `/teams/{id}/schedule/openShifts/{id}/stageForDeletion` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/openshifts/bulkDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/openshifts/bulkUpsert` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule/schedulingGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| POST | `/teams/{id}/schedule/schedulingGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleSchedulingGroup, New-MgBetaTeamScheduleSchedulingGroup |
| GET | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| PUT | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamScheduleSchedulingGroup, Remove-MgBetaTeamScheduleSchedulingGroup |
| POST | `/teams/{id}/schedule/schedulinggroups/bulkDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/schedulinggroups/bulkUpsert` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/share` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgShareTeamSchedule, Invoke-MgBetaShareTeamSchedule |
| GET | `/teams/{id}/schedule/shifts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| POST | `/teams/{id}/schedule/shifts` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleShift, New-MgBetaTeamScheduleShift |
| GET | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| PUT | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamScheduleShift, Remove-MgBetaTeamScheduleShift |
| POST | `/teams/{id}/schedule/shifts/bulkDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/shifts/bulkUpsert` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule/shiftsRoleDefinitions` | beta | Application, Delegated |  | Schedule.Read.All (Application) | Get-MgBetaTeamScheduleShiftRoleDefinition |
| PATCH | `/teams/{id}/schedule/shiftsRoleDefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated |  | Schedule.Read.All (Application) | Get-MgBetaTeamScheduleShiftRoleDefinition |
| PATCH | `/teams/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaTeamScheduleShiftRoleDefinition |
| GET | `/teams/{id}/schedule/swapShiftsChangeRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleSwapShiftChangeRequest, Get-MgBetaTeamScheduleSwapShiftChangeRequest |
| POST | `/teams/{id}/schedule/swapShiftsChangeRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleSwapShiftChangeRequest, New-MgBetaTeamScheduleSwapShiftChangeRequest |
| POST | `/teams/{id}/schedule/swapShiftsChangeRequests/{id}/approve` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/swapshiftschangerequests/{id}/approveForUser` | v1.0, beta | Application | Application |  |  |
| POST | `/teams/{id}/schedule/swapShiftsChangeRequests/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/swapshiftschangerequests/{id}/declineForUser` | v1.0, beta | Application | Application |  |  |
| GET | `/teams/{id}/schedule/timeCards` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleTimeCard, Get-MgTeamScheduleTimeCard |
| POST | `/teams/{id}/schedule/timeCards` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaTeamScheduleTimeCard, New-MgTeamScheduleTimeCard |
| GET | `/teams/{id}/schedule/timeCards/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleTimeCard, Get-MgTeamScheduleTimeCard |
| PUT | `/teams/{id}/schedule/timeCards/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/schedule/timeCards/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaTeamScheduleTimeCard, Remove-MgTeamScheduleTimeCard |
| POST | `/teams/{id}/schedule/timeCards/{id}/clockOut` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaClockTeamScheduleTimeCardOut, Invoke-MgClockTeamScheduleTimeCardOut |
| POST | `/teams/{id}/schedule/timeCards/{id}/confirm` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgBetaTeamScheduleTimeCard, Confirm-MgTeamScheduleTimeCard |
| POST | `/teams/{id}/schedule/timeCards/{id}/confirmForUser` | beta | Application | Application |  | Confirm-MgBetaTeamScheduleTimeCardForUser |
| POST | `/teams/{id}/schedule/timeCards/{id}/endBreak` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgBetaTeamScheduleTimeCardBreak, Stop-MgTeamScheduleTimeCardBreak |
| POST | `/teams/{id}/schedule/timeCards/{id}/startBreak` | v1.0, beta | Application, Delegated | Application, Delegated |  | Start-MgBetaTeamScheduleTimeCardBreak, Start-MgTeamScheduleTimeCardBreak |
| POST | `/teams/{id}/schedule/timecards/bulkDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/timecards/bulkUpsert` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/timeCards/clockIn` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgClockTeamScheduleTimeCardIn, Invoke-MgBetaClockTeamScheduleTimeCardIn |
| GET | `/teams/{id}/schedule/timeOffReasons` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| POST | `/teams/{id}/schedule/timeOffReasons` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleTimeOffReason, New-MgBetaTeamScheduleTimeOffReason |
| GET | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| PUT | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamScheduleTimeOffReason, Remove-MgBetaTeamScheduleTimeOffReason |
| POST | `/teams/{id}/schedule/timeoffreasons/bulkDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/timeoffreasons/bulkUpsert` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule/timeOffRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| POST | `/teams/{id}/schedule/timeOffRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleTimeOffRequest, New-MgBetaTeamScheduleTimeOffRequest |
| GET | `/teams/{id}/schedule/timeOffRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| DELETE | `/teams/{id}/schedule/timeOffRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamScheduleTimeOffRequest, Remove-MgBetaTeamScheduleTimeOffRequest |
| POST | `/teams/{id}/schedule/timeOffRequests/{id}/approve` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/timeoffrequests/{id}/approveForUser` | v1.0, beta | Application | Application |  |  |
| POST | `/teams/{id}/schedule/timeOffRequests/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/timeoffrequests/{id}/declineForUser` | v1.0, beta | Application | Application |  |  |
| GET | `/teams/{id}/schedule/timesOff` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| POST | `/teams/{id}/schedule/timesOff` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamScheduleTimeOff, New-MgBetaTeamScheduleTimeOff |
| GET | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| PUT | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamScheduleTimeOff, Remove-MgBetaTeamScheduleTimeOff |
| POST | `/teams/{id}/schedule/timesoff/bulkDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teams/{id}/schedule/timesoff/bulkUpsert` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/joinedTeams/getOpenShifts` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |
| GET | `/users/{id}/joinedTeams/getShifts` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |
| GET | `/users/{id}/joinedTeams/getTimesOff` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |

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
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShift](https://learn.microsoft.com/graph/api/resources/openshift?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [openShiftItem](https://learn.microsoft.com/graph/api/resources/openshiftitem?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [schedule](https://learn.microsoft.com/graph/api/resources/schedule?view=graph-rest-1.0)
- [scheduleChangeRequest](https://learn.microsoft.com/graph/api/resources/schedulechangerequest?view=graph-rest-1.0)
- [schedulingGroup](https://learn.microsoft.com/graph/api/resources/schedulinggroup?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [shiftItem](https://learn.microsoft.com/graph/api/resources/shiftitem?view=graph-rest-1.0)
- [shiftsRoleDefinition](https://learn.microsoft.com/graph/api/resources/shiftsroledefinition?view=graph-rest-1.0)
- [shiftsRolePermission](https://learn.microsoft.com/graph/api/resources/shiftsrolepermission?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeCard](https://learn.microsoft.com/graph/api/resources/timecard?view=graph-rest-1.0)
- [timeOff](https://learn.microsoft.com/graph/api/resources/timeoff?view=graph-rest-1.0)
- [timeOffItem](https://learn.microsoft.com/graph/api/resources/timeoffitem?view=graph-rest-1.0)
- [timeOffReason](https://learn.microsoft.com/graph/api/resources/timeoffreason?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
