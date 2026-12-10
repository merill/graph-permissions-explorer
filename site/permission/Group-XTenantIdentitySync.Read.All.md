# Group-XTenantIdentitySync.Read.All

> Allows the app to read all Cross-Tenant Identity Synchronization properties on Groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Group-XTenantIdentitySync.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all Group Cross-Tenant Identity Synchronization properties
- Description: Allows the app to read all Cross-Tenant Identity Synchronization properties on Groups, without a signed-in user.
- ID: 35b96aac-d839-4362-abd4-7381f2b27ccd
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read all Group Cross-Tenant Identity Synchronization properties
- Description: Allows the app to read all Cross-Tenant Identity Synchronization properties on Groups, on behalf of the signed-in user.
- ID: f7c0661b-4247-48ac-a371-05ff047614c6
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Delegated) | Get-MgGroup, Get-MgBetaGroup |

## Data it exposes

- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
