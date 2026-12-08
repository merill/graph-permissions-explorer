# MailboxFolder.Read

> Allows the app to read the user's mailbox folders, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxFolder.Read.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read a user's mailbox folders
- Description: Allows the app to read the user's mailbox folders, on behalf of the signed-in user.
- ID: 52dc2051-4958-4636-8f2a-281d39c6981c
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (53)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/delta` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Delegated | Delegated |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| POST | `/groups/{id}/threads` | v1.0, beta | Delegated | Delegated |  | New-MgGroupThread, New-MgBetaGroupThread |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| POST | `/me/calendars` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/me/contactFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/me/contacts` | v1.0, beta | Delegated | Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| POST | `/me/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| POST | `/me/mailFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| POST | `/me/notes` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/outlook/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| POST | `/me/todo/lists` | v1.0 | Delegated | Delegated |  | New-MgUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoList |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Delegated | Delegated |  | New-MgUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| POST | `/users/{id}/calendars` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Delegated | Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| POST | `/users/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| POST | `/users/{id}/notes` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| POST | `/users/{id}/todo/lists` | v1.0 | Delegated | Delegated |  | New-MgUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0 | Delegated | Delegated |  | New-MgUserTodoListTask |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoListTask |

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
