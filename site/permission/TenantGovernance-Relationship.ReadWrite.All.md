# TenantGovernance-Relationship.ReadWrite.All

> Allows the application to list, read, and update Tenant Governance relationships on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Relationship.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read and write Tenant Governance relationships
- Description: Allows the application to list, read, and update Tenant Governance relationships on behalf of the signed-in user.
- ID: 3fbcd6a3-a9a5-4d69-8a78-acc7d7195180
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governanceRelationships` | v1.0, beta | Delegated |  | TenantGovernance-Relationship.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceRelationship, Get-MgBetaDirectoryTenantGovernanceRelationship |
| GET | `/directory/tenantGovernance/governanceRelationships/{id}` | v1.0, beta | Delegated |  | TenantGovernance-Relationship.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceRelationship, Get-MgBetaDirectoryTenantGovernanceRelationship |
| PATCH | `/directory/tenantGovernance/governanceRelationships/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDirectoryTenantGovernanceRelationship, Update-MgBetaDirectoryTenantGovernanceRelationship |

## Data it exposes

- [governanceRelationship](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-governancerelationship?view=graph-rest-1.0)
