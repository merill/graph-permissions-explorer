# Mail-Advanced.ReadWrite.All

> Allows the app to create, read, update, and delete all email, including contents of non-draft emails in user mailboxes, without a signed-in user. Does not include permission to send mail.

Source: https://graphpermissions.merill.net/permission/Mail-Advanced.ReadWrite.All.html
Data checked: 2026-12-29

## Permission types

### Application

- Display name: Read and write mail in all mailboxes, including modifying existing non-draft mails
- Description: Allows the app to create, read, update, and delete all email, including contents of non-draft emails in user mailboxes, without a signed-in user. Does not include permission to send mail.
- ID: e118f1da-5c1c-46cf-bff6-8858d786f46f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/mailFolders/{id}/importMime` | beta | Application | Application |  |  |
| POST | `/users/{id}/mailFolders/{id}/importMime` | beta | Application | Application |  |  |

## Data it exposes

- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
