# ShortNotes.Read.All

> Allows the app to read all the short notes without a signed-in user.

Source: https://graphpermissions.merill.net/permission/ShortNotes.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all users' short notes
- Description: Allows the app to read all the short notes without a signed-in user.
- ID: 0c7d31ec-31ca-4f58-b6ec-9950b6b0de69
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  |  | Get-MgBetaAdministrativeUnitExtension |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| GET | `/sites/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}/attachments` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}/attachments/{id}` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}/attachments/{id}/$value` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  |  |  |
| GET | `/users/{id}/notes/delta` | v1.0 | Application | Application |  |  |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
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
