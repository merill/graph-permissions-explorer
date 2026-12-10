# Device.ProvisionForVDI

> 

Source: https://graphpermissions.merill.net/permission/Device.ProvisionForVDI.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/devices/provision` | v1.0, beta | Delegated | Delegated |  | Invoke-MgProvisionDevice, Invoke-MgBetaProvisionDevice |

## Data it exposes

- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [provisionResponse](https://learn.microsoft.com/graph/api/resources/provisionresponse?view=graph-rest-1.0)
