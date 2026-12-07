# Group-CloudLicensing.Read

> 

Source: https://graphpermissions.merill.net/permission/Group-CloudLicensing.Read.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Delegated |  | CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | beta | Delegated |  | Group-UsageRight.Read.All (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Delegated |  | User-UsageRight.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Delegated |  | User-CloudLicensing.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Delegated |  | User-UsageRight.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | beta | Delegated |  | User-CloudLicensing.Read (Delegated) |  |

## Data it exposes

- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
