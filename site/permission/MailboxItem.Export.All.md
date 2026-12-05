# MailboxItem.Export.All

> Allows the app to export all the users' mailbox items, without signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxItem.Export.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Export all the users' mailbox items
- Description: Allows the app to export all the users' mailbox items, without signed-in user.
- ID: 937550e9-33a3-494b-88ae-d9cd394b1fbb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/exportItems` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [exportItemResponse](https://learn.microsoft.com/graph/api/resources/exportitemresponse?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
