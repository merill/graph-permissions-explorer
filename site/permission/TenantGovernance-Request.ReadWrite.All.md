# TenantGovernance-Request.ReadWrite.All

> Allows the application to list, read, create, and update Tenant Governance requests on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Request.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read and write Tenant Governance requests
- Description: Allows the application to list, read, create, and update Tenant Governance requests on behalf of the signed-in user.
- ID: 3c7a434e-4e5d-413f-be82-b77ea4ba5a4d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governanceRequests` | v1.0, beta | Delegated |  | TenantGovernance-Request.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceRequest, Get-MgBetaDirectoryTenantGovernanceRequest |
| POST | `/directory/tenantGovernance/governanceRequests` | v1.0, beta | Delegated | Delegated |  | New-MgDirectoryTenantGovernanceRequest, New-MgBetaDirectoryTenantGovernanceRequest |
| GET | `/directory/tenantGovernance/governanceRequests/{id}` | v1.0, beta | Delegated |  | TenantGovernance-Request.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceRequest, Get-MgBetaDirectoryTenantGovernanceRequest |
| PATCH | `/directory/tenantGovernance/governanceRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDirectoryTenantGovernanceRequest, Update-MgBetaDirectoryTenantGovernanceRequest |

## Data it exposes

- [enums-tenantgovernanceservices](https://learn.microsoft.com/graph/api/resources/enums-tenantgovernanceservices?view=graph-rest-1.0)
- [governanceRequest](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-governancerequest?view=graph-rest-1.0)
