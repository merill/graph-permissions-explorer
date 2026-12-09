# MailboxConfigItem.Read

> Allows the app to read user's UserConfiguration objects, on behalf of the the signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxConfigItem.Read.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all users' UserConfiguration objects
- Description: Allows the app to read all users' UserConfiguration objects.
- ID: 27d9d776-f4d2-426d-80ad-5f22f2b01b0a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read user's UserConfiguration objects
- Description: Allows the app to read user's UserConfiguration objects, on behalf of the the signed-in user.
- ID: dce2e6fc-0f4b-40da-94e2-14b4477f3d92
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMailFolderUserConfiguration |
| GET | `/users/{id}/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMailFolderUserConfiguration |

## Data it exposes

- [userConfiguration](https://learn.microsoft.com/graph/api/resources/userconfiguration?view=graph-rest-1.0)
