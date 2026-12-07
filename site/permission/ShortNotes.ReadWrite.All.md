# ShortNotes.ReadWrite.All

> Allows the app to read, create, edit, and delete all the short notes without a signed-in user.

Source: https://graphpermissions.merill.net/permission/ShortNotes.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read, create, edit, and delete all users' short notes
- Description: Allows the app to read, create, edit, and delete all the short notes without a signed-in user.
- ID: 842c284c-763d-4a97-838d-79787d129bab
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (81)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0 | Application |  | MailboxFolder.ReadWrite.All (Application) |  |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  |  | Remove-MgBetaAdministrativeUnitExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/drive/items/{id}/children` | beta | Application |  |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Application |  |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application |  |  |  |
| POST | `/groups/{id}/conversations` | v1.0 | Application |  |  | New-MgGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0 | Application |  |  | Invoke-MgReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0 | Application |  |  | Invoke-MgReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Application |  |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| POST | `/groups/{id}/threads` | v1.0 | Application |  |  | New-MgGroupThread |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application |  |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0 | Application |  |  | Invoke-MgReplyGroupThread |
| DELETE | `/me/calendar/events/{id}/attachments/{id}` | v1.0, beta | Application |  |  |  |
| POST | `/me/calendars` | v1.0 | Application |  | Calendars.ReadWrite (Application) | New-MgUserCalendar |
| POST | `/me/contactFolders` | v1.0 | Application |  | Contacts.ReadWrite (Application) | New-MgUserContactFolder |
| POST | `/me/contacts` | v1.0 | Application |  | Contacts.ReadWrite (Application) | New-MgUserContact |
| POST | `/me/events` | v1.0 | Application |  | Calendars.ReadWrite (Application) | New-MgUserEvent |
| DELETE | `/me/events/{id}/attachments/{id}` | v1.0, beta | Application |  |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| DELETE | `/me/extensions/{id}` | v1.0 | Application |  |  | Remove-MgUserExtension |
| POST | `/me/mailFolders` | v1.0 | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0 | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolderMessage |
| POST | `/me/messages` | v1.0 | Application |  | Mail.ReadWrite (Application) | New-MgUserMessage |
| POST | `/me/notes` | v1.0 | Application |  |  |  |
| POST | `/me/todo/lists` | v1.0 | Application |  |  | New-MgUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application |  |  | Remove-MgUserTodoListExtension |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Application |  |  | New-MgUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application |  |  | Remove-MgUserTodoListTaskExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application |  |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application |  |  |  |
| DELETE | `/users/{id}/calendar/events/{id}/attachments/{id}` | v1.0, beta | Application |  |  |  |
| POST | `/users/{id}/calendars` | v1.0 | Application |  | Calendars.ReadWrite (Application) | New-MgUserCalendar |
| POST | `/users/{id}/contactFolders` | v1.0 | Application |  | Contacts.ReadWrite (Application) | New-MgUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/events` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Application |  |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/mailFolders` | v1.0 | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes` | v1.0 | Application |  | ShortNotes.Read.All (Application) |  |
| POST | `/users/{id}/notes` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}` | v1.0 | Application |  | ShortNotes.Read.All (Application) |  |
| PATCH | `/users/{id}/notes/{id}` | v1.0 | Application | Application |  |  |
| DELETE | `/users/{id}/notes/{id}` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}/attachments` | v1.0 | Application |  | ShortNotes.Read.All (Application) |  |
| POST | `/users/{id}/notes/{id}/attachments` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}/attachments/{id}` | v1.0 | Application |  | ShortNotes.Read.All (Application) |  |
| DELETE | `/users/{id}/notes/{id}/attachments/{id}` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}/attachments/{id}/$value` | v1.0 | Application |  | ShortNotes.Read.All (Application) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  |  |  |
| GET | `/users/{id}/notes/delta` | v1.0 | Application |  | ShortNotes.Read.All (Application) |  |
| POST | `/users/{id}/tasks/lists` | beta | Application |  |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Application |  |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  |  |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Application |  |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application |  |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |

## Data it exposes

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
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
