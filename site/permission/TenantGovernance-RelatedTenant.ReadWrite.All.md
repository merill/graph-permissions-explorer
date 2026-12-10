# TenantGovernance-RelatedTenant.ReadWrite.All

> Allows the application to list, read, and refresh related tenants information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-RelatedTenant.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write related tenants
- Description: Allows the application to list, read, and refresh related tenants information on behalf of the signed-in user.
- ID: e61db2de-de55-461e-942d-52a028ed1076
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/relatedTenants` | v1.0, beta | Delegated |  | TenantGovernance-RelatedTenant.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceRelatedTenant, Get-MgBetaDirectoryTenantGovernanceRelatedTenant |
| GET | `/directory/tenantGovernance/relatedTenants/{id}` | v1.0, beta | Delegated |  | TenantGovernance-RelatedTenant.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceRelatedTenant, Get-MgBetaDirectoryTenantGovernanceRelatedTenant |
| POST | `/directory/tenantGovernance/relatedTenants/refresh` | v1.0, beta | Delegated | Delegated |  | Update-MgDirectoryTenantGovernanceRelatedTenant, Update-MgBetaDirectoryTenantGovernanceRelatedTenant |
| GET | `/directory/tenantGovernance/relatedTenants/refreshStatus` | v1.0, beta | Delegated |  | TenantGovernance-RelatedTenant.Read.All (Delegated) | Update-MgDirectoryTenantGovernanceRelatedTenantStatus, Update-MgBetaDirectoryTenantGovernanceRelatedTenantStatus |

## Data it exposes

- [relatedTenant](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-relatedtenant?view=graph-rest-1.0)
- [relatedTenantsRefreshStatus](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-relatedtenantsrefreshstatus?view=graph-rest-1.0)
