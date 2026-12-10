# MailboxFolder.ReadWrite

> Allows the app to read and write the user's mailbox folders, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxFolder.ReadWrite.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write a user's mailbox folders
- Description: Allows the app to read and write the user's mailbox folders, on behalf of the signed-in user.
- ID: 077fde41-7e0b-4c5b-bcd1-e9d743a30c80
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/admin/exchange/mailboxes/{id}/folders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders` | v1.0, beta | Delegated |  | MailboxFolder.Read (Delegated) |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Delegated |  | MailboxFolder.Read (Delegated) |  |
| PATCH | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/childFolders/delta` | v1.0, beta | Delegated |  | MailboxFolder.Read (Delegated) |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/delta` | v1.0, beta | Delegated |  | MailboxFolder.Read (Delegated) |  |
| POST | `/admin/exchange/mailboxes/{id}/folders/inbox/childFolders` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
