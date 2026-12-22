# User-CloudLicensing.Read

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/User-CloudLicensing.Read.html
Data checked: 2026-12-22

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/waitingMembers` | beta | Delegated |  | User.Read.All (Delegated) |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Delegated | Delegated |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/assignedTo` | beta | Delegated |  | User.Read.All (Delegated) |  |
| GET | `/me/cloudLicensing/assignmentErrors/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Delegated | Delegated |  |  |
| GET | `/me/cloudLicensing/waitingMembers` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers` | beta | Delegated |  | User.Read (Delegated) |  |

## Data it exposes

- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [assignmentError](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignmenterror?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
