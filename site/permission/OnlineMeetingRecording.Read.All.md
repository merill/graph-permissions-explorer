# OnlineMeetingRecording.Read.All

> Allows the app to read all recordings of online meetings, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OnlineMeetingRecording.Read.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2027-01-02

## Permission types

### Application

- Display name: Read all recordings of online meetings.
- Description: Allows the app to read all recordings of all online meetings, without a signed-in user.
- ID: a4a08342-c95d-476b-b943-97e100569c8d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all recordings of online meetings.
- Description: Allows the app to read all recordings of online meetings, on behalf of the signed-in user.
- ID: 190c2bb6-1fdd-4fec-9aa2-7d571b5e1fe3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/cloud-communication-online-meeting-application-access-policy) to allow apps to access online meetings on behalf of a user.

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/onlineMeetings/{id}/recordings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingRecording, Get-MgBetaUserOnlineMeetingRecording |
| GET | `/me/onlineMeetings/{id}/recordings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingRecording |
| GET | `/me/onlinemeetings/{id}/recordings/{id}/content` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeetingRecordingContent, Get-MgBetaUserOnlineMeetingRecordingContent |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/users/{id}/onlineMeetings/{id}/recordings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingRecording, Get-MgBetaUserOnlineMeetingRecording |
| GET | `/users/{id}/onlineMeetings/{id}/recordings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingRecording |
| GET | `/users/{id}/onlinemeetings/{id}/recordings/{id}/content` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingRecordingContent, Get-MgBetaUserOnlineMeetingRecordingContent |
| GET | `/users/{id}/onlinemeetings/getAllRecordings` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/onlineMeetings/getAllRecordings(meetingOrganizerUserId='{id}',startDateTime={id},endDateTime={id})` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/onlineMeetings/getAllRecordings(meetingOrganizerUserId='{id}',startDateTime={id})/delta` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [adhocCall](https://learn.microsoft.com/graph/api/resources/adhoccall?view=graph-rest-1.0)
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
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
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
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
