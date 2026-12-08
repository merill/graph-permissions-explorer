# Group-CloudLicensing.AssignLicenses.Organization

> 

Source: https://graphpermissions.merill.net/permission/Group-CloudLicensing.AssignLicenses.Organization.html
Data checked: 2026-12-08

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

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  | CloudLicensing.AssignLicenses.Organization (Application), CloudLicensing.AssignLicenses (Delegated) |  |
| PATCH | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated | Application | CloudLicensing.AssignLicenses (Delegated) |  |
| DELETE | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated | Application | CloudLicensing.AssignLicenses (Delegated) |  |
| POST | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  | CloudLicensing.AssignLicenses.Organization (Application), CloudLicensing.AssignLicenses (Delegated) |  |
| PATCH | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated | Application | CloudLicensing.AssignLicenses (Delegated) |  |
| DELETE | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated | Application | CloudLicensing.AssignLicenses (Delegated) |  |
| POST | `/groups/{id}/cloudLicensing/assignments` | beta | Application, Delegated |  | CloudLicensing.AssignLicenses.Organization (Application) |  |
| POST | `/users/{id}/cloudLicensing/assignments/reprocessAssignments` | beta | Application, Delegated |  | CloudLicensing.AssignLicenses.Organization (Application), CloudLicensing.AssignLicenses (Delegated) |  |

## Data it exposes

- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
