# OrgSettings-AppsAndServices.Read.All

> Allows the app to read organization-wide apps and services settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-AppsAndServices.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read organization-wide apps and services settings
- Description: Allows the app to read organization-wide apps and services settings, without a signed-in user.
- ID: 56c84fa9-ea1f-4a15-90f2-90ef41ece2c9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organization-wide apps and services settings
- Description: Allows the app to read organization-wide apps and services settings on behalf of the signed-in user.
- ID: 1e9b7a7e-4d64-44ff-acf5-2e9651c1519f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/appsAndServices` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminAppsAndServices](https://learn.microsoft.com/graph/api/resources/adminappsandservices?view=graph-rest-1.0)
