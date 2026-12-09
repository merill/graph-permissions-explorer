# Mail.Read.Shared

> Allows the app to read mail a user can access, including their own and shared mail.

Source: https://graphpermissions.merill.net/permission/Mail.Read.Shared.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read user and shared mail
- Description: Allows the app to read mail a user can access, including their own and shared mail.
- ID: 7b9103a5-4610-446b-9670-80643382c1fa
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## Notes

*Mail.Read.Shared* is only valid for work or school accounts.

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/getMailTips` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMailTip, Get-MgBetaUserMailTip |
| POST | `/users/{id}/getMailTips` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMailTip, Get-MgBetaUserMailTip |

## Data it exposes

- [mailTips](https://learn.microsoft.com/graph/api/resources/mailtips?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
