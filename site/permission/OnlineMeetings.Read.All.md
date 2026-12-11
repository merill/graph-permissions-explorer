# OnlineMeetings.Read.All

> Allows the app to read online meeting details in your organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/OnlineMeetings.Read.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read online meeting details
- Description: Allows the app to read online meeting details in your organization, without a signed-in user.
- ID: c1684f21-1984-47fa-9d61-2dc8c296bb70
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (20)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/app/onlinemeetings` | beta | Application | Application |  |  |
| GET | `/communications/onlinemeetings` | v1.0, beta | Application | Application |  | Get-MgCommunicationOnlineMeeting, Get-MgBetaCommunicationOnlineMeeting |
| GET | `/me/onlineMeetings?$filter=joinMeetingIdSettings/joinMeetingId%20eq%20'{id}'` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings?$filter=JoinWebUrl%20eq%20'{id}'` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings/{id}` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/subscriptions` | beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgBetaSubscription |
| POST | `/subscriptions` | beta | Application |  | ChatMember.Read.Chat (Application) | New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | beta | Application |  | ChatMember.Read.Chat (Application) | Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | beta | Application |  | ChatMember.Read.Chat (Application) | Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/users/{id}/communications/meetingTemplates` | beta | Application | Application |  |  |
| GET | `/users/{id}/onlinemeetings` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/users/{id}/onlinemeetings/{id}` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/users/{id}/onlinemeetings/{id}/alternativerecording` | beta | Application |  | OnlineMeetingArtifact.Read.All (Application) | Get-MgBetaUserOnlineMeetingAlternativeRecording |
| GET | `/users/{id}/onlinemeetings/{id}/recording` | beta | Application |  | OnlineMeetingArtifact.Read.All (Application) | Get-MgBetaUserOnlineMeetingRecording |
| GET | `/users/{id}/onlinemeetings/{id}/registration` | beta | Application | Application |  | Get-MgBetaUserOnlineMeetingRegistration |
| POST | `/users/{id}/onlineMeetings/{id}/registration/registrants` | beta | Application | Application |  | New-MgBetaUserOnlineMeetingRegistrationRegistrant |
| DELETE | `/users/{id}/onlineMeetings/{id}/registration/registrants/{id}` | beta | Application | Application |  | Remove-MgBetaUserOnlineMeetingRegistrationRegistrant |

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
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [meetingregistrant](https://learn.microsoft.com/graph/api/resources/meetingregistrant?view=graph-rest-1.0)
- [meetingregistration](https://learn.microsoft.com/graph/api/resources/meetingregistration?view=graph-rest-1.0)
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
