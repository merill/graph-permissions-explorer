# Group-CloudLicensing.AssignLicenses.Organization

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/Group-CloudLicensing.AssignLicenses.Organization.html
Data checked: 2026-12-19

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
| POST | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  | User.ReadWrite.All (Application) |  |
| PATCH | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated | Application | AgentIdUser.ReadWrite.All (Delegated) |  |
| DELETE | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated | Application | AgentIdUser.ReadWrite.All (Delegated) |  |
| POST | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  | User.ReadWrite.All (Application) |  |
| PATCH | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated | Application | AgentIdUser.ReadWrite.All (Delegated) |  |
| DELETE | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated | Application | AgentIdUser.ReadWrite.All (Delegated) |  |
| POST | `/groups/{id}/cloudLicensing/assignments` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| POST | `/users/{id}/cloudLicensing/assignments/reprocessAssignments` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application), User.ReadWrite (Delegated) |  |

## Data it exposes

- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
