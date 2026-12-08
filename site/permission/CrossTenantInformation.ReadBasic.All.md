# CrossTenantInformation.ReadBasic.All

> Allows the application to obtain basic tenant information about another target tenant within the Azure AD ecosystem on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantInformation.ReadBasic.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read cross-tenant basic information
- Description: Allows the application to obtain basic tenant information about another target tenant within the Azure AD ecosystem without a signed-in user.
- ID: cac88765-0581-4025-9725-5ebc13f729ee
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read cross-tenant basic information
- Description: Allows the application to obtain basic tenant information about another target tenant within the Azure AD ecosystem on behalf of the signed-in user.
- ID: 81594d25-e88e-49cf-ac8c-fecbff49f994
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/tenantRelationships/findTenantInformationByDomainName(domainName='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Find-MgTenantRelationshipTenantInformationByDomainName, Find-MgBetaTenantRelationshipTenantInformationByDomainName |
| GET | `/tenantRelationships/findTenantInformationByTenantId(tenantId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Find-MgTenantRelationshipTenantInformationByTenantId, Find-MgBetaTenantRelationshipTenantInformationByTenantId |

## Data it exposes

- [crossTenantAccessPolicyConfigurationPartner](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyconfigurationpartner?view=graph-rest-1.0)
