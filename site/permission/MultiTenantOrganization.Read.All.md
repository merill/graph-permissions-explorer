# MultiTenantOrganization.Read.All

> Allows the app to read multi-tenant organization details and tenants on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/MultiTenantOrganization.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all multi-tenant organization details and tenants
- Description: Allows the app to read all multi-tenant organization details and tenants, without a signed-in user.
- ID: 4f994bc0-31bb-44bb-b480-7a7c1be8c02e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read multi-tenant organization details and tenants
- Description: Allows the app to read multi-tenant organization details and tenants on behalf of the signed-in user.
- ID: 526aa72a-5878-49fe-bf4e-357973af9b06
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/crossTenantAccessPolicy/templates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyTemplate, Get-MgBetaPolicyCrossTenantAccessPolicyTemplate |
| GET | `/tenantRelationships/multiTenantOrganization` | v1.0, beta | Application, Delegated | Application | MultiTenantOrganization.ReadBasic.All (Delegated) | Get-MgTenantRelationshipMultiTenantOrganization, Get-MgBetaTenantRelationshipMultiTenantOrganization |
| GET | `/tenantRelationships/multiTenantOrganization/joinRequest` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipMultiTenantOrganizationJoinRequest, Get-MgBetaTenantRelationshipMultiTenantOrganizationJoinRequest |
| GET | `/tenantRelationships/multiTenantOrganization/tenants` | v1.0, beta | Application, Delegated | Application | MultiTenantOrganization.ReadBasic.All (Delegated) | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| GET | `/tenantRelationships/multiTenantOrganization/tenants/{id}` | v1.0, beta | Application, Delegated |  | MultiTenantOrganization.ReadWrite.All (Application) | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |

## Data it exposes

- [multiTenantOrganization](https://learn.microsoft.com/graph/api/resources/multitenantorganization?view=graph-rest-1.0)
- [multiTenantOrganizationJoinRequestRecord](https://learn.microsoft.com/graph/api/resources/multitenantorganizationjoinrequestrecord?view=graph-rest-1.0)
- [multiTenantOrganizationMember](https://learn.microsoft.com/graph/api/resources/multitenantorganizationmember?view=graph-rest-1.0)
