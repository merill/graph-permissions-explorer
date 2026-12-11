# ManagedTenant.ReadWrite.All

> 

Source: https://graphpermissions.merill.net/permission/ManagedTenant.ReadWrite.All.html
Data checked: 2026-12-11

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
| GET | `/tenantRelationships/managedTenants/auditEvents` | beta | Delegated |  | ManagedTenant.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantAuditEvent |

## Data it exposes

- [auditEvent](https://learn.microsoft.com/graph/api/resources/managedtenants-auditevent?view=graph-rest-1.0)
