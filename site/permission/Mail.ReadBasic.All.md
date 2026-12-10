# Mail.ReadBasic.All

> Allows the app to read basic mail properties in all mailboxes without a signed-in user. Includes all properties except body, previewBody, attachments and any extended properties.

Source: https://graphpermissions.merill.net/permission/Mail.ReadBasic.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read basic mail in all mailboxes
- Description: Allows the app to read basic mail properties in all mailboxes without a signed-in user. Includes all properties except body, previewBody, attachments and any extended properties.
- ID: 693c5e45-0940-467d-9b8a-1022fb9d42ef
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/mailFolders` | v1.0, beta | Application | Application |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}` | v1.0, beta | Application | Application |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}/childFolders` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| GET | `/me/mailFolders/{id}/messages` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/delta` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| GET | `/me/mailFolders/delta` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| GET | `/me/messages` | v1.0, beta | Application | Application |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/mailFolders` | v1.0, beta | Application | Application |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}` | v1.0, beta | Application | Application |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}/childFolders` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| GET | `/users/{id}/mailFolders/{id}/messages` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/users/{id}/mailFolders/{id}/messages/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/users/{id}/mailFolders/{id}/messages/delta` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| GET | `/users/{id}/mailFolders/delta` | v1.0, beta | Application | Application |  | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| GET | `/users/{id}/messages` | v1.0, beta | Application | Application |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |

## Data it exposes

- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [mailSearchFolder](https://learn.microsoft.com/graph/api/resources/mailsearchfolder?view=graph-rest-1.0)
- [mention](https://learn.microsoft.com/graph/api/resources/mention?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
