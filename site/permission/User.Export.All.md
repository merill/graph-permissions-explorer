# User.Export.All

> Allows the app to export data (e.g. customer content or system-generated logs), associated with any user in your company, when the app is used by a privileged user (e.g. a Company Administrator).

Source: https://graphpermissions.merill.net/permission/User.Export.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Export user's data
- Description: Allows the app to export data (e.g. customer content or system-generated logs), associated with any user in your company, when the app is used by a privileged user (e.g. a Company Administrator).
- ID: 405a51b5-8d8d-430b-9842-8be4b0e9f324
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Export user's data
- Description: Allows the app to export data (e.g. customer content or system-generated logs), associated with any user in your company, when the app is used by a privileged user (e.g. a Company Administrator).
- ID: 405a51b5-8d8d-430b-9842-8be4b0e9f324
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/dataPolicyOperations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDataPolicyOperation, Get-MgBetaDataPolicyOperation |
| POST | `/users/{id}/exportPersonalData` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgUserPersonalData, Export-MgBetaUserPersonalData |

## Data it exposes

- [dataPolicyOperation](https://learn.microsoft.com/graph/api/resources/datapolicyoperation?view=graph-rest-1.0)
