# MailboxConfigItem.ReadWrite

> Allows the app to create, read, update and delete user's UserConfiguration objects, on behalf of the the signed-in user.

Source: https://graphpermissions.merill.net/permission/MailboxConfigItem.ReadWrite.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all users' UserConfiguration objects
- Description: Allows the app to create, read, update and delete all users' UserConfiguration objects.
- ID: aa6d92d4-b25a-4640-aefe-3e3231e5e736
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write user's UserConfiguration objects
- Description: Allows the app to create, read, update and delete user's UserConfiguration objects, on behalf of the the signed-in user.
- ID: 7d461784-7715-4b09-9f90-91a6d8722652
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/mailFolders/{id}/userConfigurations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMailFolderUserConfiguration |
| PATCH | `/me/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/mailFolders/{id}/userConfigurations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated |  | MailboxConfigItem.Read (Application) | Get-MgBetaUserMailFolderUserConfiguration |
| PATCH | `/users/{id}/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/mailFolders/{id}/userConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [structuredDataEntry](https://learn.microsoft.com/graph/api/resources/structureddataentry?view=graph-rest-1.0)
- [userConfiguration](https://learn.microsoft.com/graph/api/resources/userconfiguration?view=graph-rest-1.0)
