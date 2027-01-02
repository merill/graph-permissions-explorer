# Mail.ReadBasic

> Allows the app to read email in the signed-in user's mailbox except body, previewBody, attachments and any extended properties.

Source: https://graphpermissions.merill.net/permission/Mail.ReadBasic.html
Data checked: 2027-01-02

## Permission types

### Application

- Display name: Read basic mail in all mailboxes
- Description: Allows the app to read basic mail properties in all mailboxes without a signed-in user. Includes all properties except body, previewBody, attachments and any extended properties.
- ID: 6be147d2-ea4f-4b5a-a3fa-3eab6f3c140a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read user basic mail
- Description: Allows the app to read email in the signed-in user's mailbox except body, previewBody, attachments and any extended properties.
- ID: a4b8392a-d8d1-4954-a029-8e668a39a170
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (25)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/mailFolders` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}/childFolders` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| GET | `/me/mailFolders/{id}/messages` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| GET | `/me/mailFolders/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| GET | `/me/messages` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/users/{id}/mailFolders` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}/childFolders` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| GET | `/users/{id}/mailFolders/{id}/messages` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/users/{id}/mailFolders/{id}/messages/{id}` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/users/{id}/mailFolders/{id}/messages/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| GET | `/users/{id}/mailFolders/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| GET | `/users/{id}/messages` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMessage, Get-MgBetaUserMessage |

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
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [mailSearchFolder](https://learn.microsoft.com/graph/api/resources/mailsearchfolder?view=graph-rest-1.0)
- [mention](https://learn.microsoft.com/graph/api/resources/mention?view=graph-rest-1.0)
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
