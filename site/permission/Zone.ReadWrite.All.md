# Zone.ReadWrite.All

> 

Source: https://graphpermissions.merill.net/permission/Zone.ReadWrite.All.html
Data checked: 2026-12-07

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
| GET | `/security/zones` | beta | Application, Delegated |  | Zone.Read.All (Application) | Get-MgBetaSecurityZone |
| POST | `/security/zones` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityZone |
| GET | `/security/zones/{id}` | beta | Application, Delegated |  | Zone.Read.All (Application) | Get-MgBetaSecurityZone |
| PATCH | `/security/zones/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityZone |
| DELETE | `/security/zones/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityZone |
| GET | `/security/zones/{id}/environments` | beta | Application, Delegated |  | Zone.Read.All (Application) | Get-MgBetaSecurityZoneEnvironment |
| POST | `/security/zones/{id}/environments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityZoneEnvironment |
| GET | `/security/zones/{id}/environments/{id}` | beta | Application, Delegated |  | Zone.Read.All (Application) | Get-MgBetaSecurityZoneEnvironment |
| DELETE | `/security/zones/{id}/environments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityZoneEnvironment |

## Data it exposes

- [environment](https://learn.microsoft.com/graph/api/resources/security-environment?view=graph-rest-1.0)
- [zone](https://learn.microsoft.com/graph/api/resources/security-zone?view=graph-rest-1.0)
