# TenantGovernance-PolicyTemplate.ReadWrite.All

> Allows the application to list, read, create, update, and delete Tenant Governance policy templates on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-PolicyTemplate.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read and write Tenant Governance policy templates
- Description: Allows the application to list, read, create, update, and delete Tenant Governance policy templates on behalf of the signed-in user.
- ID: 7cd0bd21-45fe-4c8e-a549-3c95bd27d185
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governancePolicyTemplates` | v1.0, beta | Delegated |  | TenantGovernance-PolicyTemplate.Read.All (Delegated) | Get-MgDirectoryTenantGovernancePolicyTemplate, Get-MgBetaDirectoryTenantGovernancePolicyTemplate |
| POST | `/directory/tenantGovernance/governancePolicyTemplates` | v1.0, beta | Delegated | Delegated |  | New-MgDirectoryTenantGovernancePolicyTemplate, New-MgBetaDirectoryTenantGovernancePolicyTemplate |
| GET | `/directory/tenantGovernance/governancePolicyTemplates/{id}` | v1.0, beta | Delegated |  | TenantGovernance-PolicyTemplate.Read.All (Delegated) | Get-MgDirectoryTenantGovernancePolicyTemplate, Get-MgBetaDirectoryTenantGovernancePolicyTemplate |
| PATCH | `/directory/tenantGovernance/governancePolicyTemplates/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDirectoryTenantGovernancePolicyTemplate, Update-MgBetaDirectoryTenantGovernancePolicyTemplate |
| DELETE | `/directory/tenantGovernance/governancePolicyTemplates/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDirectoryTenantGovernancePolicyTemplate, Remove-MgBetaDirectoryTenantGovernancePolicyTemplate |
| GET | `/directory/tenantGovernance/governancePolicyTemplates/default` | v1.0, beta | Delegated |  | TenantGovernance-PolicyTemplate.Read.All (Delegated) |  |
| PATCH | `/directory/tenantGovernance/governancePolicyTemplates/default` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [delegatedAdministrationRoleAssignment](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-delegatedadministrationroleassignment?view=graph-rest-1.0)
- [multiTenantApplicationsToProvision](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-multitenantapplicationstoprovision?view=graph-rest-1.0)
- [tenantGovernancePolicyTemplate](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-tenantgovernancepolicytemplate?view=graph-rest-1.0)
