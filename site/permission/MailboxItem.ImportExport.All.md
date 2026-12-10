# MailboxItem.ImportExport.All

> Allows the app to export and import all the users' mailbox items, without signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxItem.ImportExport.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Export and import all the users' mailbox items
- Description: Allows the app to export and import all the users' mailbox items, without signed-in user.
- ID: 76577085-e73d-4f1d-b26a-85fb33892327
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/createImportSession` | v1.0, beta | Application | Application |  |  |
| POST | `/admin/exchange/mailboxes/{id}/exportItems` | v1.0, beta | Application |  | MailboxItem.Export.All (Application) |  |

## Data it exposes

- [exportItemResponse](https://learn.microsoft.com/graph/api/resources/exportitemresponse?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailboxItemImportSession](https://learn.microsoft.com/graph/api/resources/mailboxitemimportsession?view=graph-rest-1.0)
