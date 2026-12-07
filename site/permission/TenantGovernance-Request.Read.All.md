# TenantGovernance-Request.Read.All

> Allows the application to list and read all Tenant Governance requests on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Request.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Tenant Governance requests
- Description: Allows the application to list and read all Tenant Governance requests without a signed-in user.
- ID: 294294d5-2b81-4cf1-837c-28fc22bc3290
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Tenant Governance requests
- Description: Allows the application to list and read all Tenant Governance requests on behalf of the signed-in user.
- ID: a924b9f1-7af0-4982-aecf-b6e0e10b2830
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governanceRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceRequest, Get-MgBetaDirectoryTenantGovernanceRequest |
| GET | `/directory/tenantGovernance/governanceRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceRequest, Get-MgBetaDirectoryTenantGovernanceRequest |

## Data it exposes

- [governanceRequest](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-governancerequest?view=graph-rest-1.0)
