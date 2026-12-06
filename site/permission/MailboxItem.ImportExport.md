# MailboxItem.ImportExport

> Allows the app to export and import the user's mailbox items, on behalf of the the signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxItem.ImportExport.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Export and import a user's mailbox items
- Description: Allows the app to export and import the user's mailbox items, on behalf of the the signed-in user.
- ID: df96e8a0-f4e1-4ecf-8d83-a429f822cbd6
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/createImportSession` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/admin/exchange/mailboxes/{id}/exportItems` | v1.0, beta | Delegated |  | MailboxItem.Export (Delegated) |  |

## Data it exposes

- [exportItemResponse](https://learn.microsoft.com/graph/api/resources/exportitemresponse?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailboxItemImportSession](https://learn.microsoft.com/graph/api/resources/mailboxitemimportsession?view=graph-rest-1.0)
