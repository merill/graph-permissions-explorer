# User-CloudLicensing.Read.All

> 

Source: https://graphpermissions.merill.net/permission/User-CloudLicensing.Read.All.html
Data checked: 2026-12-06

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

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated | Application | CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated | Application | CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/waitingMembers` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated | Application | CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Application, Delegated | Application | CloudLicensing.Read (Delegated) |  |
| GET | `/admin/cloudLicensing/assignments/{id}/assignedTo` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignmentErrors` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignmentErrors/{id}` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights` | beta | Application, Delegated |  | User-UsageRight.Read.All (Application), User-UsageRight.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User-UsageRight.Read.All (Application), User-UsageRight.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated | Application | User-CloudLicensing.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | User-UsageRight.Read.All (Application), User-UsageRight.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User-UsageRight.Read.All (Application), User-UsageRight.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated | Application | User-CloudLicensing.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | CloudLicensing.Read.All (Application), CloudLicensing.Read (Delegated) |  |

## Data it exposes

- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [assignmentError](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignmenterror?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
