# Zone.Read.All

> 

Source: https://graphpermissions.merill.net/permission/Zone.Read.All.html
Data checked: 2026-12-11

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

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/zones` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityZone |
| GET | `/security/zones/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityZone |
| GET | `/security/zones/{id}/environments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityZoneEnvironment |
| GET | `/security/zones/{id}/environments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityZoneEnvironment |

## Data it exposes

- [environment](https://learn.microsoft.com/graph/api/resources/security-environment?view=graph-rest-1.0)
- [zone](https://learn.microsoft.com/graph/api/resources/security-zone?view=graph-rest-1.0)
