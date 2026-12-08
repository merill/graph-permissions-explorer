# Device-CloudLicensing.Read.All

> 

Source: https://graphpermissions.merill.net/permission/Device-CloudLicensing.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated | Application | Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated | Application | Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated | Application | Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights` | v1.0, beta | Application, Delegated |  | Device.Read.All (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  | Device.Read.All (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated | Application | Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers` | beta | Application, Delegated | Application | Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Application, Delegated | Application | Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Application, Delegated | Application | Device-CloudLicensing.Read (Delegated) |  |

## Data it exposes

- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
