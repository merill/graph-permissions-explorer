# Group-CloudLicensing.AssignLicenses

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/Group-CloudLicensing.AssignLicenses.html
Data checked: 2026-12-23

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Delegated |  | User.ReadWrite.All (Delegated) |  |
| PATCH | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/admin/cloudLicensing/assignments` | beta | Delegated |  | User.ReadWrite.All (Delegated) |  |
| PATCH | `/admin/cloudLicensing/assignments/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/admin/cloudLicensing/assignments/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/cloudLicensing/assignments/reprocessAssignments` | beta | Delegated |  | User.ReadWrite (Delegated) |  |

## Data it exposes

- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
