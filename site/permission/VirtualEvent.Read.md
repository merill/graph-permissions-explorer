# VirtualEvent.Read

> Allows the app to read virtual events created by you

Source: https://graphpermissions.merill.net/permission/VirtualEvent.Read.html
Data checked: 2026-12-25

## Permission types


### Delegated

- Display name: Read your virtual events
- Description: Allows the app to read virtual events created by you
- ID: 6b616635-ae58-433a-a918-8c45e4f304dc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (24)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/virtualEvents/townhalls/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventTownhall, Get-MgBetaVirtualEventTownhall |
| GET | `/solutions/virtualEvents/townhalls/{id}/presenters` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventTownhallPresenter, Get-MgBetaVirtualEventTownhallPresenter |
| GET | `/solutions/virtualEvents/townhalls/{id}/presenters/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventTownhallPresenter, Get-MgBetaVirtualEventTownhallPresenter |
| GET | `/solutions/virtualEvents/townhalls/{id}/presenters/{id}/sessions` | beta | Delegated | Delegated |  | Get-MgBetaVirtualEventTownhallPresenterSession |
| GET | `/solutions/virtualEvents/townhalls/{id}/registrationConfiguration` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventTownhallRegistrationConfiguration, Get-MgBetaVirtualEventTownhallRegistrationConfiguration |
| GET | `/solutions/virtualEvents/townhalls/{id}/sessions` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventTownhallSession, Get-MgBetaVirtualEventTownhallSession |
| GET | `/solutions/virtualEvents/townhalls/{id}/sessions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventTownhallSession, Get-MgBetaVirtualEventTownhallSession |
| GET | `/solutions/virtualEvents/townhalls/{id}/sessions/{id}/presenters` | beta | Delegated | Delegated |  | Get-MgBetaVirtualEventTownhallSessionPresenter |
| GET | `/solutions/virtualEvents/townhalls/getByUserRole(role='{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventTownhallByUserRole, Get-MgBetaVirtualEventTownhallByUserRole |
| GET | `/solutions/virtualEvents/webinars/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaVirtualEventWebinar, Get-MgVirtualEventWebinar |
| GET | `/solutions/virtualEvents/webinars/{id}/presenters` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarPresenter, Get-MgBetaVirtualEventWebinarPresenter |
| GET | `/solutions/virtualEvents/webinars/{id}/presenters/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarPresenter, Get-MgBetaVirtualEventWebinarPresenter |
| GET | `/solutions/virtualEvents/webinars/{id}/registrationConfiguration` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarRegistrationConfiguration, Get-MgBetaVirtualEventWebinarRegistrationConfiguration |
| GET | `/solutions/virtualEvents/webinars/{id}/registrationConfiguration/questions` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarRegistrationConfigurationQuestion, Get-MgBetaVirtualEventWebinarRegistrationConfigurationQuestion |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarRegistration, Get-MgBetaVirtualEventWebinarRegistration |
| GET | `/solutions/virtualEvents/webinars/{id}/sessions` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarSession, Get-MgBetaVirtualEventWebinarSession |
| GET | `/solutions/virtualEvents/webinars/{id}/sessions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarSession, Get-MgBetaVirtualEventWebinarSession |
| GET | `/solutions/virtualEvents/webinars/getByUserIdAndRole(userId='{id}',role='{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarByUserIdAndRole, Get-MgBetaVirtualEventWebinarByUserIdAndRole |
| GET | `/solutions/virtualEvents/webinars/getByUserRole(role='{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgVirtualEventWebinarByUserRole, Get-MgBetaVirtualEventWebinarByUserRole |
| POST | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgSubscription, Remove-MgBetaSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |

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
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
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
- [virtualEventPresenter](https://learn.microsoft.com/graph/api/resources/virtualeventpresenter?view=graph-rest-1.0)
- [virtualEventRegistration](https://learn.microsoft.com/graph/api/resources/virtualeventregistration?view=graph-rest-1.0)
- [virtualEventRegistrationCustomQuestion](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationcustomquestion?view=graph-rest-1.0)
- [virtualEventRegistrationPredefinedQuestion](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationpredefinedquestion?view=graph-rest-1.0)
- [virtualEventSession](https://learn.microsoft.com/graph/api/resources/virtualeventsession?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventTownhallRegistrationConfiguration](https://learn.microsoft.com/graph/api/resources/virtualeventtownhallregistrationconfiguration?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
- [virtualEventWebinarRegistrationConfiguration](https://learn.microsoft.com/graph/api/resources/virtualeventwebinarregistrationconfiguration?view=graph-rest-1.0)
