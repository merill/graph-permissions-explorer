# MultiTenantOrganization.ReadBasic.All

> Allows the app to read multi-tenant organization basic details and active tenants on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/MultiTenantOrganization.ReadBasic.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read multi-tenant organization basic details and active tenants
- Description: Allows the app to read multi-tenant organization basic details and active tenants, without a signed-in user.
- ID: f9c2b2a7-3895-4b2e-80f6-c924b456e50b
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read multi-tenant organization basic details and active tenants
- Description: Allows the app to read multi-tenant organization basic details and active tenants on behalf of the signed-in user.
- ID: 225db56b-15b2-4daa-acb3-0eec2bbe4849
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/tenantRelationships/multiTenantOrganization` | v1.0, beta | Delegated | Delegated |  | Get-MgTenantRelationshipMultiTenantOrganization, Get-MgBetaTenantRelationshipMultiTenantOrganization |
| GET | `/tenantRelationships/multiTenantOrganization/tenants` | v1.0, beta | Delegated | Delegated |  | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| GET | `/tenantRelationships/multiTenantOrganization/tenants/{id}` | v1.0, beta | Delegated |  |  | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |

## Data it exposes

- [multiTenantOrganization](https://learn.microsoft.com/graph/api/resources/multitenantorganization?view=graph-rest-1.0)
- [multiTenantOrganizationMember](https://learn.microsoft.com/graph/api/resources/multitenantorganizationmember?view=graph-rest-1.0)
