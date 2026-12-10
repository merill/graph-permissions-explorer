# MultiTenantOrganization.ReadWrite.All

> Allows the app to read and write multi-tenant organization details and tenants on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/MultiTenantOrganization.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all multi-tenant organization details and tenants
- Description: Allows the app to read and write all multi-tenant organization details and tenants, without a signed-in user.
- ID: 920def01-ca61-4d2d-b3df-105b46046a70
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write multi-tenant organization details and tenants
- Description: Allows the app to read and write multi-tenant organization details and tenants on behalf of the signed-in user.
- ID: 77af1528-84f3-4023-8d90-d219cd433108
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/crossTenantAccessPolicy/templates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyTemplate, Get-MgBetaPolicyCrossTenantAccessPolicyTemplate |
| PATCH | `/policies/crossTenantAccessPolicy/templates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicyTemplate, Update-MgBetaPolicyCrossTenantAccessPolicyTemplate |
| GET | `/tenantRelationships/multiTenantOrganization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipMultiTenantOrganization, Get-MgBetaTenantRelationshipMultiTenantOrganization |
| POST | `/tenantRelationships/multiTenantOrganization` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/tenantRelationships/multiTenantOrganization` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/tenantRelationships/multiTenantOrganization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgTenantRelationshipMultiTenantOrganization, Update-MgBetaTenantRelationshipMultiTenantOrganization |
| DELETE | `/tenantRelationships/multiTenantOrganization` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/multiTenantOrganization/joinRequest` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipMultiTenantOrganizationJoinRequest, Get-MgBetaTenantRelationshipMultiTenantOrganizationJoinRequest |
| PATCH | `/tenantRelationships/multiTenantOrganization/joinRequest` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgTenantRelationshipMultiTenantOrganizationJoinRequest, Update-MgBetaTenantRelationshipMultiTenantOrganizationJoinRequest |
| GET | `/tenantRelationships/multiTenantOrganization/tenants` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| POST | `/tenantRelationships/multiTenantOrganization/tenants` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTenantRelationshipMultiTenantOrganizationTenant, New-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| GET | `/tenantRelationships/multiTenantOrganization/tenants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| PATCH | `/tenantRelationships/multiTenantOrganization/tenants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgTenantRelationshipMultiTenantOrganizationTenant, Update-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| DELETE | `/tenantRelationships/multiTenantOrganization/tenants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTenantRelationshipMultiTenantOrganizationTenant, Remove-MgBetaTenantRelationshipMultiTenantOrganizationTenant |

## Data it exposes

- [multiTenantOrganization](https://learn.microsoft.com/graph/api/resources/multitenantorganization?view=graph-rest-1.0)
- [multiTenantOrganizationJoinRequestRecord](https://learn.microsoft.com/graph/api/resources/multitenantorganizationjoinrequestrecord?view=graph-rest-1.0)
- [multiTenantOrganizationMember](https://learn.microsoft.com/graph/api/resources/multitenantorganizationmember?view=graph-rest-1.0)
