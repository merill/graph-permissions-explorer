# Mail.Read

> Allows the app to read the signed-in user's mailbox.

Source: https://graphpermissions.merill.net/permission/Mail.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2027-01-02

## Permission types

### Application

- Display name: Read mail in all mailboxes
- Description: Allows the app to read mail in all mailboxes without a signed-in user.
- ID: 810c84a8-4a9e-49e6-bf7d-12d183f40d01
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read user mail 
- Description: Allows the app to read the signed-in user's mailbox.
- ID: 570282fd-fa5c-430d-a7fd-fc8dc98a9dca
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to *specific* mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *Mail.Read* application permission.

*Mail.Read* is valid valid for both Microsoft accounts and work or school accounts.

## APIs (68)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/me/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/me/events/{id}/attachments/{id}/$value` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/me/getMailTips` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailTip, Get-MgBetaUserMailTip |
| GET | `/me/inferenceClassification/overrides` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserInferenceClassificationOverride, Get-MgBetaUserInferenceClassificationOverride |
| GET | `/me/mailFolders` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}/childFolders` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| GET | `/me/mailfolders/{id}/childfolders/{id}/.../messages/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}` | v1.0, beta | Application, Delegated |  | Contacts.Read (Delegated) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailfolders/{id}/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderMessageAttachment, Get-MgBetaUserMailFolderMessageAttachment |
| GET | `/me/mailFolders/{id}/messages/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| GET | `/me/mailFolders/{id}/operations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMailFolderOperation |
| GET | `/me/mailFolders/{id}/operations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMailFolderOperation |
| GET | `/me/mailFolders/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| GET | `/me/messages` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}` | v1.0, beta | Application, Delegated |  | Contacts.Read (Delegated) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMessageAttachment, Get-MgBetaUserMessageAttachment |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| POST | `/search/query` | v1.0, beta | Delegated | Delegated |  | Invoke-MgQuerySearch, Invoke-MgBetaQuerySearch |
| GET | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/users/{id}/events/{id}/attachments/{id}/$value` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| POST | `/users/{id}/getMailTips` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailTip, Get-MgBetaUserMailTip |
| GET | `/users/{id}/inferenceClassification/overrides` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserInferenceClassificationOverride, Get-MgBetaUserInferenceClassificationOverride |
| GET | `/users/{id}/mailFolders` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}/childFolders` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| GET | `/users/{id}/mailfolders/{id}/childfolders/{id}/.../messages/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailfolders/{id}/childfolders/{id}/messages/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderChildFolderMessageAttachment, Get-MgBetaUserMailFolderChildFolderMessageAttachment |
| GET | `/users/{id}/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/users/{id}/mailFolders/{id}/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/users/{id}/mailfolders/{id}/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderMessageAttachment, Get-MgBetaUserMailFolderMessageAttachment |
| GET | `/users/{id}/mailFolders/{id}/messages/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| GET | `/users/{id}/mailFolders/{id}/operations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMailFolderOperation |
| GET | `/users/{id}/mailFolders/{id}/operations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMailFolderOperation |
| GET | `/users/{id}/mailFolders/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| GET | `/users/{id}/messages` | v1.0, beta | Application, Delegated |  | Mail.ReadWrite (Application), Mail.ReadBasic (Delegated) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}` | v1.0, beta | Application, Delegated |  | Contacts.Read (Delegated) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMessageAttachment, Get-MgBetaUserMessageAttachment |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [eventMessage](https://learn.microsoft.com/graph/api/resources/eventmessage?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [inferenceClassificationOverride](https://learn.microsoft.com/graph/api/resources/inferenceclassificationoverride?view=graph-rest-1.0)
- [itemAttachment](https://learn.microsoft.com/graph/api/resources/itemattachment?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [mailFolderOperation](https://learn.microsoft.com/graph/api/resources/mailfolderoperation?view=graph-rest-1.0)
- [mailSearchFolder](https://learn.microsoft.com/graph/api/resources/mailsearchfolder?view=graph-rest-1.0)
- [mailTips](https://learn.microsoft.com/graph/api/resources/mailtips?view=graph-rest-1.0)
- [manage-focused-inbox](https://learn.microsoft.com/graph/api/resources/manage-focused-inbox?view=graph-rest-1.0)
- [mention](https://learn.microsoft.com/graph/api/resources/mention?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [referenceAttachment](https://learn.microsoft.com/graph/api/resources/referenceattachment?view=graph-rest-1.0)
- [search-api-overview](https://learn.microsoft.com/graph/api/resources/search-api-overview?view=graph-rest-1.0)
- [searchHit](https://learn.microsoft.com/graph/api/resources/searchhit?view=graph-rest-1.0)
- [searchRequest](https://learn.microsoft.com/graph/api/resources/searchrequest?view=graph-rest-1.0)
- [searchResponse](https://learn.microsoft.com/graph/api/resources/searchresponse?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
