# SecurityEvents.ReadWrite.All

> Allows the app to read your organization’s security events on behalf of the signed-in user. Also allows the app to update editable properties in security events on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityEvents.ReadWrite.All.html
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read and update your organization’s security events
- Description: Allows the app to read your organization’s security events without a signed-in user. Also allows the app to update editable properties in security events.
- ID: d903a879-88e0-4c09-b0c9-82f6a1333f84
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update your organization’s security events
- Description: Allows the app to read your organization’s security events on behalf of the signed-in user. Also allows the app to update editable properties in security events on behalf of the signed-in user.
- ID: 6aedf524-7e1c-45a7-bd76-ded8cab8d0fc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/alerts` | v1.0, beta | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'` | v1.0, beta | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'&{id}eq'{id}'` | beta | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'&$top=5` | v1.0, beta | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'and{id}eq'{id}'` | v1.0 | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecurityAlert |
| GET | `/security/alerts?$top=1` | v1.0, beta | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| PATCH | `/security/alerts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityAlert, Update-MgBetaSecurityAlert |
| POST | `/security/alerts/updateAlerts` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityAlertMultiple |
| GET | `/security/secureScoreControlProfiles` | v1.0, beta | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScoreControlProfile, Get-MgBetaSecuritySecureScoreControlProfile |
| GET | `/security/secureScoreControlProfiles?$filter={id}eq'{id}'` | v1.0 | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScoreControlProfile |
| GET | `/security/secureScoreControlProfiles?$top=1` | v1.0 | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScoreControlProfile |
| GET | `/security/secureScoreControlProfiles/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScoreControlProfile |
| PATCH | `/security/secureScoreControlProfiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecuritySecureScoreControlProfile, Update-MgBetaSecuritySecureScoreControlProfile |
| GET | `/security/secureScores` | v1.0, beta | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScore, Get-MgBetaSecuritySecureScore |
| GET | `/security/secureScores?$filter={id}eq'{id}'` | v1.0 | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScore |
| GET | `/security/secureScores?$top=1` | v1.0 | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScore |
| GET | `/security/secureScores?$top=1&$skip=7` | v1.0 | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScore |
| GET | `/security/secureScores/{id}` | v1.0 | Application, Delegated |  | SecurityEvents.Read.All (Application) | Get-MgSecuritySecureScore |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |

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
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [secureScore](https://learn.microsoft.com/graph/api/resources/securescore?view=graph-rest-1.0)
- [secureScoreControlProfile](https://learn.microsoft.com/graph/api/resources/securescorecontrolprofile?view=graph-rest-1.0)
- [secureScoreControlProfile](https://learn.microsoft.com/graph/api/resources/securescorecontrolprofiles?view=graph-rest-1.0)
- [security-error-codes](https://learn.microsoft.com/graph/api/resources/security-error-codes?view=graph-rest-1.0)
- [securityvendorinformation](https://learn.microsoft.com/graph/api/resources/securityvendorinformation?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
