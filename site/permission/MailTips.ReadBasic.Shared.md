# MailTips.ReadBasic.Shared

> Allows the app to read mail tips on behalf of the signed-in user for mailboxes they have access to. Mail tips include automatic replies, mailbox status, custom tips, and delivery information.

Source: https://graphpermissions.merill.net/permission/MailTips.ReadBasic.Shared.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read mail tips for mailboxes you can access
- Description: Allows the app to read mail tips on behalf of the signed-in user for mailboxes they have access to. Mail tips include automatic replies, mailbox status, custom tips, and delivery information.
- ID: 4776cae1-54bd-4dfd-823c-e5861ed49a98
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/getMailTips` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMailTip, Get-MgBetaUserMailTip |
| POST | `/users/{id}/getMailTips` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Get-MgUserMailTip, Get-MgBetaUserMailTip |

## Data it exposes

- [mailTips](https://learn.microsoft.com/graph/api/resources/mailtips?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
