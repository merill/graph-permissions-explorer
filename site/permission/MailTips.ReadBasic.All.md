# MailTips.ReadBasic.All

> Allows the app to read mail tips for all users in the organization without a signed-in user. Mail tips include automatic replies, mailbox status, custom tips, and delivery information.

Source: https://graphpermissions.merill.net/permission/MailTips.ReadBasic.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read mail tips for all users
- Description: Allows the app to read mail tips for all users in the organization without a signed-in user. Mail tips include automatic replies, mailbox status, custom tips, and delivery information.
- ID: a2c9652d-4d7f-4e4e-9d75-ac32fdc6f413
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/users/{id}/getmailtips` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMailTip, Get-MgBetaUserMailTip |
