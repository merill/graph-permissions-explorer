# MailboxItem.ReadWrite

> Allows the app to read, write, and delete the user's mailbox items, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxItem.ReadWrite.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write your mailbox items
- Description: Allows the app to read, write, and delete the user's mailbox items, on behalf of the signed-in user.
- ID: ec1ade38-5268-4bc8-87fa-b230e42f7a88
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/items` | v1.0, beta | Delegated |  | MailboxItem.Read (Delegated) |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/admin/exchange/mailboxes/{id}/folders/{id}/items/{id}?disposalType={id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/admin/exchange/mailboxes/{id}/folders/{id}/items/delta` | v1.0, beta | Delegated |  | MailboxItem.Read (Delegated) |  |

## Data it exposes

- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
