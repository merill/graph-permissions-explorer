# CloudLicensing-UsageRights.ReadWrite

> 

Source: https://graphpermissions.merill.net/permission/CloudLicensing-UsageRights.ReadWrite.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devices/{id}/cloudLicensing/usageRights` | beta | Delegated |  | CloudLicensing-UsageRights.Read (Delegated) |  |

## Data it exposes

- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
