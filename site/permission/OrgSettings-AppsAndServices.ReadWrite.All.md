# OrgSettings-AppsAndServices.ReadWrite.All

> Allows the app to read and write organization-wide apps and services settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-AppsAndServices.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write organization-wide apps and services settings
- Description: Allows the app to read and write organization-wide apps and services settings, without a signed-in user.
- ID: 4a8e4191-c1c8-45f8-b801-f9a1a5ee6ad3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write organization-wide apps and services settings
- Description: Allows the app to read and write organization-wide apps and services settings on behalf of the signed-in user.
- ID: c167b0e7-47c0-48e8-9eee-9892f58018fa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/appsAndServices` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/admin/appsAndServices` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminAppsAndServices](https://learn.microsoft.com/graph/api/resources/adminappsandservices?view=graph-rest-1.0)
- [appsAndServicesSettings](https://learn.microsoft.com/graph/api/resources/appsandservicessettings?view=graph-rest-1.0)
