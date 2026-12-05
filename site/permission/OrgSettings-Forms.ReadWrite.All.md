# OrgSettings-Forms.ReadWrite.All

> Allows the app to read and write organization-wide Microsoft Forms settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-Forms.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write organization-wide Microsoft Forms settings
- Description: Allows the app to read and write organization-wide Microsoft Forms settings, without a signed-in user.
- ID: 2cb92fee-97a3-4034-8702-24a6f5d0d1e9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write organization-wide Microsoft Forms settings
- Description: Allows the app to read and write organization-wide Microsoft Forms settings on behalf of the signed-in user.
- ID: 346c19ff-3fb2-4e81-87a0-bac9e33990c1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/forms` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/admin/forms` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminForms](https://learn.microsoft.com/graph/api/resources/adminforms?view=graph-rest-1.0)
- [formsSettings](https://learn.microsoft.com/graph/api/resources/formssettings?view=graph-rest-1.0)
