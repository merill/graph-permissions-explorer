# Device-CloudLicensing.Read

> 

Source: https://graphpermissions.merill.net/permission/Device-CloudLicensing.Read.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devices/{id}/cloudLicensing/usageRights` | v1.0, beta | Delegated |  |  |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers` | beta | Delegated | Delegated |  |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
