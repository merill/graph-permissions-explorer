# Mail-Advanced.ReadWrite

> Allows the app to create, read, update, and delete email, including contents of non-draft emails in user mailboxes, on behalf of the signed-in user. Does not include permission to send mail.

Source: https://graphpermissions.merill.net/permission/Mail-Advanced.ReadWrite.html
Data checked: 2026-12-29

## Permission types


### Delegated

- Display name: Read and write the user's mail, including modifying existing non-draft mails
- Description: Allows the app to create, read, update, and delete email, including contents of non-draft emails in user mailboxes, on behalf of the signed-in user. Does not include permission to send mail.
- ID: f3af82f6-18e0-4a41-8dc8-a03c11854a8d
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/mailFolders/{id}/importMime` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/mailFolders/{id}/importMime` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
