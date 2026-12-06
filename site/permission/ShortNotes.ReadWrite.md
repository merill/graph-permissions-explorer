# ShortNotes.ReadWrite

> Allows the app to read, create, edit, and delete short notes of a signed-in user.

Source: https://graphpermissions.merill.net/permission/ShortNotes.ReadWrite.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-06

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read, create, edit, and delete short notes of the signed-in user
- Description: Allows the app to read, create, edit, and delete short notes of a signed-in user.
- ID: 328438b7-4c01-4c07-a840-e625a749bb89
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (105)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application, Delegated | Delegated | MailboxFolder.ReadWrite.All (Application) |  |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/drive/items/{id}/children` | beta | Delegated | Delegated |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| POST | `/groups/{id}/threads` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgGroupThread, New-MgBetaGroupThread |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| DELETE | `/me/calendar/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/calendars` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/me/contactFolders` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/me/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| POST | `/me/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/me/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| DELETE | `/me/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserExtension |
| POST | `/me/mailFolders` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/me/notes` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| POST | `/me/notes` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| GET | `/me/notes/{id}` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| PATCH | `/me/notes/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/notes/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/notes/{id}/attachments` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| POST | `/me/notes/{id}/attachments` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/notes/{id}/attachments/{id}` | v1.0 | Delegated |  | ShortNotes.Read (Delegated) |  |
| DELETE | `/me/notes/{id}/attachments/{id}` | v1.0 | Delegated | Delegated |  |  |
| GET | `/me/notes/{id}/attachments/{id}/$value` | v1.0 | Delegated |  | ShortNotes.Read (Delegated) |  |
| GET | `/me/notes/delta` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| POST | `/me/outlook/taskFolders` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTask |
| POST | `/me/todo/lists` | v1.0 | Delegated | Delegated |  | New-MgUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListExtension |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Delegated | Delegated |  | New-MgUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated | Tasks.ReadWrite.All (Application) | New-MgBetaUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/calendar/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/calendars` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| POST | `/users/{id}/notes` | v1.0, beta | Application, Delegated | Delegated | ShortNotes.ReadWrite.All (Application) |  |
| GET | `/users/{id}/notes/{id}` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| PATCH | `/users/{id}/notes/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/notes/{id}/attachments` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| POST | `/users/{id}/notes/{id}/attachments` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/notes/{id}/attachments/{id}` | v1.0 | Delegated |  | ShortNotes.Read (Delegated) |  |
| DELETE | `/users/{id}/notes/{id}/attachments/{id}` | v1.0 | Delegated | Delegated |  |  |
| GET | `/users/{id}/notes/{id}/attachments/{id}/$value` | v1.0 | Delegated |  | ShortNotes.Read (Delegated) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/notes/delta` | v1.0, beta | Delegated |  | ShortNotes.Read (Delegated) |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/tasks` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTask |
| POST | `/users/{id}/tasks/lists` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated | Tasks.ReadWrite.All (Application) | New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated | Tasks.ReadWrite.All (Application) | New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |

## Data it exposes

- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
