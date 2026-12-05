# MailboxFolder.Read.All

> Allows the app to read all the users' mailbox folders, without signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxFolder.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all the users' mailbox folders
- Description: Allows the app to read all the users' mailbox folders, without signed-in user.
- ID: 99280d24-a782-4793-93cc-0888549957f6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (53)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application | Application |  |  |
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application |  | MailboxFolder.ReadWrite.All (Application) |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/delta` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/delta` | v1.0, beta | Application | Application |  |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Application |  |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application |  |  | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Application |  |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Application |  |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| POST | `/groups/{id}/threads` | v1.0, beta | Application |  |  | New-MgGroupThread, New-MgBetaGroupThread |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application |  |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Application |  |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| POST | `/me/calendars` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/me/contactFolders` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/me/contacts` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| POST | `/me/events` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| POST | `/me/mailFolders` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| POST | `/me/notes` | v1.0, beta | Application |  | ShortNotes.ReadWrite.All (Application) |  |
| POST | `/me/outlook/taskFolders` | beta | Application |  |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Application |  |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Application |  |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application |  |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Application |  |  | New-MgBetaUserOutlookTask |
| POST | `/me/todo/lists` | v1.0 | Application |  |  | New-MgUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  |  | New-MgBetaUserTodoList |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Application |  |  | New-MgUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  |  | New-MgBetaUserTodoListTask |
| POST | `/users/{id}/calendars` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| POST | `/users/{id}/events` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| POST | `/users/{id}/notes` | v1.0, beta | Application |  | ShortNotes.ReadWrite.All (Application) |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Application |  |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Application |  |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Application |  |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application |  |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/tasks` | beta | Application |  |  | New-MgBetaUserOutlookTask |
| POST | `/users/{id}/todo/lists` | v1.0 | Application |  |  | New-MgUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  |  | New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0 | Application |  |  | New-MgUserTodoListTask |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  |  | New-MgBetaUserTodoListTask |

## Data it exposes

- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
