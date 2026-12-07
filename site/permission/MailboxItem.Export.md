# MailboxItem.Export

> Allows the app to export the user's mailbox items, on behalf of the the signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxItem.Export.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Export a user's mailbox items
- Description: Allows the app to export the user's mailbox items, on behalf of the the signed-in user.
- ID: 58d3e7fa-3ce9-4a0c-9baa-0971f64709d9
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/exportItems` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [exportItemResponse](https://learn.microsoft.com/graph/api/resources/exportitemresponse?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
