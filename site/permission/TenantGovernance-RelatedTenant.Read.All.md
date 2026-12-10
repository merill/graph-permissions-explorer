# TenantGovernance-RelatedTenant.Read.All

> Allows the application to list and read related tenants information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-RelatedTenant.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read related tenants
- Description: Allows the application to list and read related tenants information without a signed-in user.
- ID: 7ced9a83-8e7c-46df-b3e0-6b45a6ecedcd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read related tenants
- Description: Allows the application to list and read related tenants information on behalf of the signed-in user.
- ID: 9caaca93-f090-4b9a-b4bb-17de251354d4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/relatedTenants` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceRelatedTenant, Get-MgBetaDirectoryTenantGovernanceRelatedTenant |
| GET | `/directory/tenantGovernance/relatedTenants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceRelatedTenant, Get-MgBetaDirectoryTenantGovernanceRelatedTenant |
| GET | `/directory/tenantGovernance/relatedTenants/refreshStatus` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryTenantGovernanceRelatedTenantStatus, Update-MgBetaDirectoryTenantGovernanceRelatedTenantStatus |

## Data it exposes

- [relatedTenant](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-relatedtenant?view=graph-rest-1.0)
- [relatedTenantsRefreshStatus](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-relatedtenantsrefreshstatus?view=graph-rest-1.0)
