# OrgSettings-Forms.Read.All

> Allows the app to read organization-wide Microsoft Forms settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-Forms.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read organization-wide Microsoft Forms settings
- Description: Allows the app to read organization-wide Microsoft Forms settings, without a signed-in user.
- ID: 434d7c66-07c6-4b1f-ab21-417cf2cdaaca
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organization-wide Microsoft Forms settings
- Description: Allows the app to read organization-wide Microsoft Forms settings on behalf of the signed-in user.
- ID: 210051a0-1ffc-435c-ae76-02d226d05752
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/forms` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminForms](https://learn.microsoft.com/graph/api/resources/adminforms?view=graph-rest-1.0)
