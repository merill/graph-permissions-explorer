# MailboxFolder.ReadWrite.All

> Allows the app to read and write all the users' mailbox folders, without signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxFolder.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all the users' mailbox folders
- Description: Allows the app to read and write all the users' mailbox folders, without signed-in user.
- ID: fef87b92-8391-4589-9da7-eb93dab7dc8a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application | Application |  |  |
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Application | Application |  |  |
| PATCH | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders` | v1.0, beta | Application |  | MailboxFolder.Read.All (Application) |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Application |  | MailboxFolder.Read.All (Application) |  |
| PATCH | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/delta` | v1.0, beta | Application |  | MailboxFolder.Read.All (Application) |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/delta` | v1.0, beta | Application |  | MailboxFolder.Read.All (Application) |  |
| POST | `/admin/exchange/mailboxes/{id}/folders/inbox/childFolders` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
