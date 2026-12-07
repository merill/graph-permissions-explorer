# Contacts.ReadWrite

> Allows the app to create, read, update, and delete user contacts.

Source: https://graphpermissions.merill.net/permission/Contacts.ReadWrite.html
Last changed: 2026-12-05 (15 APIs added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write contacts in all mailboxes
- Description: Allows the app to create, read, update, and delete all contacts in all mailboxes without a signed-in user.
- ID: 6918b873-d17a-4dc1-b314-35f528134491
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Have full access to user contacts 
- Description: Allows the app to create, read, update, and delete user contacts.
- ID: d56682ec-c09e-4743-aaf4-1a3aac4caa21
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to specific mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *Contacts.ReadWrite* application permission.

## APIs (173)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application, Delegated | Delegated | MailboxFolder.ReadWrite.All (Application) |  |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/drive/items/{id}/children` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| POST | `/groups/{id}/threads` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupThread, New-MgBetaGroupThread |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| POST | `/me/calendars` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| GET | `/me/contactFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| POST | `/me/contactFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| GET | `/me/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| PATCH | `/me/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContactFolder, Update-MgBetaUserContactFolder |
| DELETE | `/me/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolder, Remove-MgBetaUserContactFolder |
| GET | `/me/contactFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderChildFolder, Get-MgBetaUserContactFolderChildFolder |
| POST | `/me/contactFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContactFolderChildFolder, New-MgBetaUserContactFolderChildFolder |
| GET | `/me/contactfolders/{id}/childfolders/{id}/.../contacts` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) |  |
| GET | `/me/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/me/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/contactfolders/{id}/childfolders/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderChildFolderPermanent, Remove-MgBetaUserContactFolderChildFolderPermanent |
| GET | `/me/contactFolders/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| POST | `/me/contactFolders/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContactFolderContact, New-MgBetaUserContactFolderContact |
| GET | `/me/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| PATCH | `/me/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContactFolderContact, Update-MgBetaUserContactFolderContact |
| DELETE | `/me/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderContact, Remove-MgBetaUserContactFolderContact |
| POST | `/me/contactfolders/{id}/contacts/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderContactPermanent, Remove-MgBetaUserContactFolderContactPermanent |
| PUT | `/me/contactfolders/{id}/contacts/{id}/photo` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/contactfolders/{id}/contacts/{id}/photo` | v1.0, beta | Delegated | Delegated |  | Update-MgUserContactFolderContactPhoto, Update-MgBetaUserContactFolderContactPhoto |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/contactFolders/{id}/contacts/delta` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactDelta, Get-MgBetaUserContactFolderContactDelta |
| POST | `/me/contactfolders/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderPermanent, Remove-MgBetaUserContactFolderPermanent |
| GET | `/me/contactFolders/delta` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderDelta, Get-MgBetaUserContactFolderDelta |
| GET | `/me/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| POST | `/me/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| GET | `/me/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| PATCH | `/me/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContact, Update-MgBetaUserContact |
| DELETE | `/me/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContact, Remove-MgBetaUserContact |
| POST | `/me/contacts/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactPermanent, Remove-MgBetaUserContactPermanent |
| PUT | `/me/contacts/{id}/photo` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/contacts/{id}/photo` | v1.0, beta | Delegated | Delegated |  | Update-MgUserContactPhoto, Update-MgBetaUserContactPhoto |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/distributionLists` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/distributionLists` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/me/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/distributionLists/{id}/addMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/distributionLists/{id}/deleteMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/me/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserExtension |
| POST | `/me/mailFolders` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| POST | `/me/notes` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/me/outlook/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| POST | `/me/todo/lists` | v1.0 | Application, Delegated | Delegated |  | New-MgUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserTodoListExtension |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Application, Delegated | Delegated |  | New-MgUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| POST | `/users/{id}/calendars` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| GET | `/users/{id}/contactFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| GET | `/users/{id}/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolder, Get-MgBetaUserContactFolder |
| PATCH | `/users/{id}/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContactFolder, Update-MgBetaUserContactFolder |
| DELETE | `/users/{id}/contactFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolder, Remove-MgBetaUserContactFolder |
| GET | `/users/{id}/contactFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderChildFolder, Get-MgBetaUserContactFolderChildFolder |
| POST | `/users/{id}/contactFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContactFolderChildFolder, New-MgBetaUserContactFolderChildFolder |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/.../contacts` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) |  |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/contactfolders/{id}/childfolders/{id}/.../contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/contacts` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderChildFolderContact, Get-MgBetaUserContactFolderChildFolderContact |
| GET | `/users/{id}/contactfolders/{id}/childfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderChildFolderContact, Get-MgBetaUserContactFolderChildFolderContact |
| PATCH | `/users/{id}/contactfolders/{id}/childfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContactFolderChildFolderContact, Update-MgBetaUserContactFolderChildFolderContact |
| DELETE | `/users/{id}/contactfolders/{id}/childfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderChildFolderContact, Remove-MgBetaUserContactFolderChildFolderContact |
| POST | `/users/{id}/contactFolders/{id}/childFolders/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderChildFolderPermanent, Remove-MgBetaUserContactFolderChildFolderPermanent |
| GET | `/users/{id}/contactFolders/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| POST | `/users/{id}/contactFolders/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContactFolderContact, New-MgBetaUserContactFolderContact |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContact, Get-MgBetaUserContactFolderContact |
| PATCH | `/users/{id}/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContactFolderContact, Update-MgBetaUserContactFolderContact |
| DELETE | `/users/{id}/contactfolders/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderContact, Remove-MgBetaUserContactFolderContact |
| POST | `/users/{id}/contactFolders/{id}/contacts/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderContactPermanent, Remove-MgBetaUserContactFolderContactPermanent |
| PUT | `/users/{id}/contactfolders/{id}/contacts/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/contactfolders/{id}/contacts/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContactFolderContactPhoto, Update-MgBetaUserContactFolderContactPhoto |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contactFolders/{id}/contacts/delta` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactDelta, Get-MgBetaUserContactFolderContactDelta |
| POST | `/users/{id}/contactFolders/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactFolderPermanent, Remove-MgBetaUserContactFolderPermanent |
| GET | `/users/{id}/contactFolders/delta` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderDelta, Get-MgBetaUserContactFolderDelta |
| GET | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| POST | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| GET | `/users/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContact, Get-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContact, Update-MgBetaUserContact |
| DELETE | `/users/{id}/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContact, Remove-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/contacts/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserContactPermanent, Remove-MgBetaUserContactPermanent |
| PUT | `/users/{id}/contacts/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/contacts/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserContactPhoto, Update-MgBetaUserContactPhoto |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/distributionLists` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/distributionLists` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/distributionLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/distributionLists/{id}/addMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/distributionLists/{id}/deleteMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Application, Delegated | Delegated | ShortNotes.ReadWrite.All (Application) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| POST | `/users/{id}/tasks/lists` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Application, Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application, Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |

## Data it exposes

- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [distributionList](https://learn.microsoft.com/graph/api/resources/distributionlist?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [emailAddress](https://learn.microsoft.com/graph/api/resources/emailaddress?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [member](https://learn.microsoft.com/graph/api/resources/member?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [phone](https://learn.microsoft.com/graph/api/resources/phone?view=graph-rest-1.0)
- [physicalAddress](https://learn.microsoft.com/graph/api/resources/physicaladdress?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [typedEmailAddress](https://learn.microsoft.com/graph/api/resources/typedemailaddress?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [website](https://learn.microsoft.com/graph/api/resources/website?view=graph-rest-1.0)
