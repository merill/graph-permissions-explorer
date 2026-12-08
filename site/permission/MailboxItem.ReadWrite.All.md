# MailboxItem.ReadWrite.All

> Allows the app to read, write, and delete all users' mailbox items, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxItem.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all users' mailbox items
- Description: Allows the app to read, write, and delete all users' mailbox items, without a signed-in user.
- ID: 1583d471-fede-4e7c-b062-57e9d60cfb49
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/items` | v1.0, beta | Application |  | MailboxItem.Read.All (Application) |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/items/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/admin/exchange/mailboxes/{id}/folders/{id}/items/{id}?disposalType={id}` | v1.0, beta | Application | Application |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/items/delta` | v1.0, beta | Application |  | MailboxItem.Read.All (Application) |  |

## Data it exposes

- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
