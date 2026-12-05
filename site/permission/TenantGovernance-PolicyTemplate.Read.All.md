# TenantGovernance-PolicyTemplate.Read.All

> Allows the application to list and read all Tenant Governance policy templates on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-PolicyTemplate.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read Tenant Governance policy templates
- Description: Allows the application to list and read all Tenant Governance policy templates without a signed-in user.
- ID: eb9465d8-e7c0-4301-8e51-927f34ee3134
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Tenant Governance policy templates
- Description: Allows the application to list and read all Tenant Governance policy templates on behalf of the signed-in user.
- ID: ad222a15-813d-46b8-8f8d-1976a69a74f3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governancePolicyTemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernancePolicyTemplate, Get-MgBetaDirectoryTenantGovernancePolicyTemplate |
| GET | `/directory/tenantGovernance/governancePolicyTemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernancePolicyTemplate, Get-MgBetaDirectoryTenantGovernancePolicyTemplate |
| GET | `/directory/tenantGovernance/governancePolicyTemplates/default` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [tenantGovernancePolicyTemplate](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-tenantgovernancepolicytemplate?view=graph-rest-1.0)
