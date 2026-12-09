# TenantGovernance-Relationship.Read.All

> Allows the application to list and read all Tenant Governance relationships on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Relationship.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read Tenant Governance relationships
- Description: Allows the application to list and read all Tenant Governance relationships without a signed-in user.
- ID: 41c250d0-8793-44e1-a130-5fdbd5bccd0a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Tenant Governance relationships
- Description: Allows the application to list and read all Tenant Governance relationships on behalf of the signed-in user.
- ID: 0b1c2458-4845-477b-a704-3cce8b06bf28
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governanceRelationships` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceRelationship, Get-MgBetaDirectoryTenantGovernanceRelationship |
| GET | `/directory/tenantGovernance/governanceRelationships/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceRelationship, Get-MgBetaDirectoryTenantGovernanceRelationship |

## Data it exposes

- [governanceRelationship](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-governancerelationship?view=graph-rest-1.0)
