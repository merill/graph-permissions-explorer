# TenantGovernance-Setting.Read.All

> Allows the application to read Tenant Governance settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Setting.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read Tenant Governance settings
- Description: Allows the application to read Tenant Governance settings without a signed-in user.
- ID: e2d1cac5-0317-4ae3-aca9-59737eb75317
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Tenant Governance settings
- Description: Allows the application to read Tenant Governance settings on behalf of the signed-in user.
- ID: 4ad3e05f-2467-49d9-baa2-8e4de7bcee9b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceSetting, Get-MgBetaDirectoryTenantGovernanceSetting |

## Data it exposes

- [tenantGovernanceSetting](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-tenantgovernancesetting?view=graph-rest-1.0)
