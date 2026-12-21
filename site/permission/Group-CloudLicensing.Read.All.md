# Group-CloudLicensing.Read.All

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/Group-CloudLicensing.Read.All.html
Data checked: 2026-12-21

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated | Application | User.Read.All (Delegated) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated | Application | User.Read.All (Delegated) |  |
| GET | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated | Application | User.Read.All (Delegated) |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Application, Delegated | Application | User.Read.All (Delegated) |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |

## Data it exposes

- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
