# Contacts.Read

> Allows the app to read user contacts.  

Source: https://graphpermissions.merill.net/permission/Contacts.Read.html
Last changed: 2026-12-05 (5 APIs added)
Data checked: 2027-01-02

## Permission types

### Application

- Display name: Read contacts in all mailboxes
- Description: Allows the app to read all contacts in all mailboxes without a signed-in user.
- ID: 089fe4d0-434a-44c5-8827-41ba8a0b17f5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read user contacts 
- Description: Allows the app to read user contacts.  
- ID: ff74d97f-43af-4b68-9f2a-b77ee6968c5d
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to *specific* mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *Contacts.Read* application permission.

## APIs (70)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/me/contactFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| GET | `/me/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| GET | `/me/contactFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderChildFolder, Get-MgBetaUserContactFolderChildFolder |
| GET | `/me/contactfolders/{id}/childfolders/{id}/.../contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/contactFolders/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| GET | `/me/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo` | v1.0, beta | Delegated | Delegated |  | Get-MgUserContactFolderContactPhoto, Get-MgBetaUserContactFolderContactPhoto |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/me/contactFolders/{id}/contacts/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContactDelta, Get-MgBetaUserContactFolderContactDelta |
| GET | `/me/contactFolders/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderDelta, Get-MgBetaUserContactFolderDelta |
| GET | `/me/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| GET | `/me/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| GET | `/me/contacts/{id}/photo` | v1.0, beta | Delegated | Delegated |  | Get-MgUserContactPhoto, Get-MgBetaUserContactPhoto |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/me/distributionLists` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| GET | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/users/{id}/contactFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| GET | `/users/{id}/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| GET | `/users/{id}/contactFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderChildFolder, Get-MgBetaUserContactFolderChildFolder |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/.../contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderChildFolderContact, Get-MgBetaUserContactFolderChildFolderContact |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderChildFolderContact, Get-MgBetaUserContactFolderChildFolderContact |
| GET | `/users/{id}/contactFolders/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContactPhoto, Get-MgBetaUserContactFolderContactPhoto |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/users/{id}/contactFolders/{id}/contacts/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContactDelta, Get-MgBetaUserContactFolderContactDelta |
| GET | `/users/{id}/contactFolders/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderDelta, Get-MgBetaUserContactFolderDelta |
| GET | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| GET | `/users/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/contacts/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactPhoto, Get-MgBetaUserContactPhoto |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/users/{id}/distributionLists` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| GET | `/users/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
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
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [distributionList](https://learn.microsoft.com/graph/api/resources/distributionlist?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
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
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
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
