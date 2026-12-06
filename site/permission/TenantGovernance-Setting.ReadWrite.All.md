# TenantGovernance-Setting.ReadWrite.All

> Allows the application to read Tenant Governance settings and update them on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Setting.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read and write Tenant Governance settings
- Description: Allows the application to read Tenant Governance settings and update them on behalf of the signed-in user.
- ID: 135f3533-12fc-4608-97ac-5c5cea64baf0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/settings` | v1.0, beta | Delegated |  | TenantGovernance-Setting.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceSetting, Get-MgBetaDirectoryTenantGovernanceSetting |
| PATCH | `/directory/tenantGovernance/settings` | v1.0, beta | Delegated | Delegated |  | Update-MgDirectoryTenantGovernanceSetting, Update-MgBetaDirectoryTenantGovernanceSetting |
| POST | `/directory/tenantGovernance/settings/enableRelatedTenants` | v1.0, beta | Delegated | Delegated |  | Enable-MgDirectoryTenantGovernanceSettingRelatedTenant, Enable-MgBetaDirectoryTenantGovernanceSettingRelatedTenant |

## Data it exposes

- [tenantGovernanceSetting](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-tenantgovernancesetting?view=graph-rest-1.0)
